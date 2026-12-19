# Google Cloud Compute Troubleshooting

Google Cloud Compute troubleshooting is the process of diagnosing and resolving problems affecting virtual machines, managed instance groups, machine images, disks, startup scripts, and other compute resources.

Google Cloud provides several tools for investigating compute-related failures, including:

* Google Cloud Console.
* Google Cloud CLI.
* Compute Engine API.
* Cloud Logging.
* Cloud Monitoring.
* Serial console.
* VM guest operating system tools.
* Cloud Support diagnostics.

Effective troubleshooting requires examining both the Google Cloud infrastructure layer and the guest operating system or application layer.

# 🗁 Learning Objectives

By the end of this document, you should be able to:

* Understand common Compute Engine problems.
* Troubleshoot VM creation and startup failures.
* Diagnose SSH connection problems.
* Investigate boot disk and operating system issues.
* Troubleshoot network connectivity.
* Diagnose startup script failures.
* Investigate CPU, memory, and disk performance.
* Troubleshoot managed instance groups.
* Understand VM lifecycle states.
* Use Google Cloud CLI for diagnostics.
* Analyze logs and monitoring metrics.
* Apply systematic troubleshooting practices.

# 🗁 Compute Troubleshooting Architecture

A Compute Engine virtual machine depends on several infrastructure and operating system components.

```mermaid
flowchart TD
    A["Compute Engine VM"] --> B["VM Lifecycle"]
    A --> C["Machine Configuration"]
    A --> D["Boot Disk"]
    A --> E["Network Configuration"]
    A --> F["IAM and Access"]
    A --> G["Guest Operating System"]
    B --> H["Provisioning and Startup"]
    C --> I["CPU and Memory"]
    D --> J["Boot and Disk Operations"]
    E --> K["Firewall and Routing"]
    F --> L["SSH and Permissions"]
    G --> M["System and Application Logs"]
    H --> N["Troubleshooting"]
    I --> N
    J --> N
    K --> N
    L --> N
    M --> N
```

A VM problem can originate from the Google Cloud control plane, infrastructure configuration, networking, IAM, or the guest operating system.

# 🗁 Initial Troubleshooting Checklist

Before investigating a specific failure, collect the following information:

* Project ID.
* VM instance name.
* Zone.
* Machine type.
* VM lifecycle status.
* Operating system image.
* Boot disk configuration.
* Network and subnet.
* External or internal IP address.
* Firewall rules.
* Service account.
* Recent configuration changes.
* Relevant error messages.
* Logs and monitoring data.

Identify whether the problem affects:

1. VM creation.
2. VM startup.
3. Network connectivity.
4. SSH access.
5. Disk operations.
6. Guest operating system.
7. Application availability.
8. VM performance.
9. VM deletion or lifecycle operations.

# 🗁 Inspecting VM Information

List all VM instances:

```bash
gcloud compute instances list
```

List instances in a specific zone:

```bash
gcloud compute instances list \
  --zones=us-central1-a
```

Describe a VM:

```bash
gcloud compute instances describe INSTANCE_NAME \
  --zone=ZONE
```

Display selected instance information:

```bash
gcloud compute instances describe INSTANCE_NAME \
  --zone=ZONE \
  --format="yaml(name,status,machineType,networkInterfaces,disks)"
```

Inspect the VM lifecycle status:

```bash
gcloud compute instances describe INSTANCE_NAME \
  --zone=ZONE \
  --format="get(status)"
```

The instance description provides information about its configuration and current state.

# 🗁 VM Lifecycle States

Understanding VM lifecycle states helps determine whether a problem is related to provisioning, startup, execution, or shutdown.

| State | Meaning |
|---|---|
| PROVISIONING | Resources are being allocated |
| STAGING | Resources are being prepared |
| RUNNING | VM is running |
| STOPPING | VM is shutting down |
| SUSPENDING | VM is entering suspended state |
| SUSPENDED | VM is suspended |
| REPAIRING | Google Cloud is repairing the instance |
| TERMINATED | VM is stopped or terminated |

Some lifecycle states are transitional and may not remain visible for long.

A VM in `TERMINATED` state is not necessarily deleted. It can usually be started again if its configuration and resources permit.

# 🗁 VM Creation Failures

VM creation can fail because of:

* Insufficient quota.
* Unavailable machine type.
* Zone capacity limitations.
* Invalid boot disk configuration.
* Missing IAM permissions.
* Disabled Compute Engine API.
* Invalid network configuration.
* Unsupported machine configuration.
* Organization policy restrictions.

Inspect the project configuration:

```bash
gcloud config get-value project
```

Check whether the Compute Engine API is enabled:

```bash
gcloud services list \
  --enabled \
  --filter="name:compute.googleapis.com"
```

Enable it if necessary:

```bash
gcloud services enable compute.googleapis.com
```

Check available quota:

```bash
gcloud compute project-info describe \
  --format="yaml(quotas)"
```

Inspect available zones:

```bash
gcloud compute zones list
```

Inspect machine types in a zone:

```bash
gcloud compute machine-types list \
  --zones=us-central1-a
```

**Troubleshooting approach**

1. Verify the project ID.
2. Confirm that the Compute Engine API is enabled.
3. Check project and regional quotas.
4. Confirm machine type availability.
5. Verify the selected zone.
6. Inspect IAM permissions.
7. Review the creation operation and its error details.

# 🗁 Insufficient Quota

Google Cloud enforces resource quotas to control resource consumption.

Examples include:

* CPU allocation.
* GPU allocation.
* Persistent disk capacity.
* Static external IP addresses.
* Regional resource limits.

A VM creation request can fail if the project exceeds an applicable quota.

Inspect quota information:

```bash
gcloud compute project-info describe
```

For detailed quota information, use the Quotas page in Google Cloud Console.

Possible solutions:

* Delete unused resources.
* Reduce requested resource quantities.
* Select a different supported machine type.
* Use another region when appropriate.
* Request a quota increase.

Quota limits and physical resource availability are different. A project can have sufficient quota while a particular zone lacks available capacity.

# 🗁 Zone Capacity Problems

A zone may temporarily lack capacity for a requested machine type or resource configuration.

Symptoms can include:

* Instance creation failures.
* Capacity-related error messages.
* Failure to allocate GPUs.
* Temporary inability to provision certain machine families.

Possible solutions:

* Retry the operation later.
* Select another zone.
* Select another compatible machine type.
* Use a regional managed instance group when appropriate.

Do not assume that changing the machine type will preserve the same performance or cost characteristics.

# 🗁 VM Startup Failures

A VM can be successfully created but fail to boot correctly.

Common causes include:

* Corrupted boot disk.
* Incorrect boot image.
* Invalid bootloader configuration.
* Operating system kernel problems.
* Filesystem errors.
* Startup script failures.
* Unsupported guest operating system configuration.
* Incorrect disk attachment or boot order.

Inspect the VM:

```bash
gcloud compute instances describe INSTANCE_NAME \
  --zone=ZONE
```

Inspect the serial port output:

```bash
gcloud compute instances get-serial-port-output INSTANCE_NAME \
  --zone=ZONE
```

The serial output may reveal:

* Kernel errors.
* Bootloader failures.
* Filesystem problems.
* Operating system startup failures.
* Service initialization errors.

If the VM cannot boot, consider using a recovery workflow with a snapshot or a separate recovery VM.

# 🗁 Serial Console Troubleshooting

The serial console provides low-level access to a VM's serial port.

It is useful when:

* SSH is unavailable.
* The operating system fails during boot.
* Network configuration is broken.
* System startup services fail.
* Boot diagnostics are required.

Retrieve serial output:

```bash
gcloud compute instances get-serial-port-output INSTANCE_NAME \
  --zone=ZONE
```

Connect to the serial console:

```bash
gcloud compute connect-to-serial-port INSTANCE_NAME \
  --zone=ZONE
```

Serial console access may require enabling the relevant project or instance metadata settings and having the necessary IAM permissions.

Serial console authentication and guest operating system login configuration are separate from ordinary SSH access.

# 🗁 SSH Connection Problems

SSH connection failures are among the most common Compute Engine troubleshooting scenarios.

Possible causes include:

* VM is not running.
* Incorrect instance name or zone.
* Missing external IP address.
* Firewall blocking TCP port 22.
* Incorrect SSH key configuration.
* OS Login misconfiguration.
* Missing IAM permissions.
* Guest operating system SSH service is stopped.
* Network routing problems.
* Incorrect username.

Connect using Google Cloud CLI:

```bash
gcloud compute ssh INSTANCE_NAME \
  --zone=ZONE
```

Use an explicit user:

```bash
gcloud compute ssh USERNAME@INSTANCE_NAME \
  --zone=ZONE
```

Run SSH with additional diagnostic output:

```bash
gcloud compute ssh INSTANCE_NAME \
  --zone=ZONE \
  -- -vvv
```

The verbose output helps identify whether the failure occurs during network connection, authentication, or session establishment.

# 🗁 SSH Firewall Troubleshooting

SSH commonly uses TCP port 22.

Inspect firewall rules:

```bash
gcloud compute firewall-rules list
```

Inspect a specific rule:

```bash
gcloud compute firewall-rules describe RULE_NAME
```

A firewall rule must permit the appropriate traffic to the VM.

Example rule allowing SSH from a trusted IP range:

```bash
gcloud compute firewall-rules create allow-ssh-admin \
  --network=NETWORK_NAME \
  --direction=INGRESS \
  --action=ALLOW \
  --rules=tcp:22 \
  --source-ranges=203.0.113.10/32 \
  --target-tags=ssh-admin
```

Apply the corresponding network tag to the VM:

```bash
gcloud compute instances add-tags INSTANCE_NAME \
  --zone=ZONE \
  --tags=ssh-admin
```

Use a trusted administrative source range rather than opening SSH to every internet address.

# 🗁 OS Login Problems

OS Login provides IAM-based SSH access management for supported Linux VMs.

Common causes of OS Login failures include:

* OS Login is not enabled as expected.
* Missing OS Login IAM permissions.
* Organization or project policy restrictions.
* Incorrect account configuration.
* Conflicting SSH metadata configuration.

Inspect project metadata:

```bash
gcloud compute project-info describe \
  --format="yaml(commonInstanceMetadata)"
```

Inspect instance metadata:

```bash
gcloud compute instances describe INSTANCE_NAME \
  --zone=ZONE \
  --format="yaml(metadata)"
```

Enable OS Login at the project level:

```bash
gcloud compute project-info add-metadata \
  --metadata=enable-oslogin=TRUE
```

Common IAM roles include:

* `roles/compute.osLogin`
* `roles/compute.osAdminLogin`

The administrative role provides elevated operating system access and should be assigned only when necessary.

# 🗁 External IP Connectivity Problems

A VM without an external IP address cannot normally be reached directly from the public internet.

Inspect network interfaces:

```bash
gcloud compute instances describe INSTANCE_NAME \
  --zone=ZONE \
  --format="yaml(networkInterfaces)"
```

Check whether the VM has an external IP address.

If the VM is intentionally private, use an appropriate access architecture such as:

* Identity-Aware Proxy TCP forwarding.
* Cloud VPN.
* Cloud Interconnect.
* A controlled bastion host.

Do not assign public IP addresses merely to bypass an access configuration problem.

# 🗁 IAP SSH Troubleshooting

Identity-Aware Proxy (IAP) TCP forwarding allows authorized users to access VM services without requiring a public IP address.

Example:

```bash
gcloud compute ssh INSTANCE_NAME \
  --zone=ZONE \
  --tunnel-through-iap
```

For IAP SSH access, verify:

* The user has the appropriate IAP tunnel permission.
* The user has the necessary VM login permissions.
* The firewall permits traffic from the IAP TCP forwarding range.
* The VM has a functioning SSH service.
* The project and instance are configured correctly.

A typical firewall source range for IAP TCP forwarding is:

```text
35.235.240.0/20
```

Example firewall rule:

```bash
gcloud compute firewall-rules create allow-iap-ssh \
  --network=NETWORK_NAME \
  --direction=INGRESS \
  --action=ALLOW \
  --rules=tcp:22 \
  --source-ranges=35.235.240.0/20 \
  --target-tags=iap-ssh
```

Apply the target tag:

```bash
gcloud compute instances add-tags INSTANCE_NAME \
  --zone=ZONE \
  --tags=iap-ssh
```

# 🗁 Boot Disk Problems

Boot disk failures can prevent a VM from starting or cause operating system instability.

Possible causes include:

* Insufficient disk capacity.
* Filesystem corruption.
* Disk attachment errors.
* Incorrect boot disk configuration.
* Operating system corruption.
* Disk performance limitations.

Inspect attached disks:

```bash
gcloud compute instances describe INSTANCE_NAME \
  --zone=ZONE \
  --format="yaml(disks)"
```

List persistent disks:

```bash
gcloud compute disks list
```

Inspect a specific disk:

```bash
gcloud compute disks describe DISK_NAME \
  --zone=ZONE
```

Inside a Linux VM, inspect disk usage:

```bash
df -h
```

Inspect block devices:

```bash
lsblk
```

Inspect filesystem usage:

```bash
sudo du -sh /var/log
```

Possible solutions:

* Remove unnecessary files.
* Expand the disk when supported.
* Investigate large log files.
* Repair filesystem problems using an appropriate recovery workflow.
* Restore from a snapshot or backup when necessary.

Expanding a persistent disk does not automatically guarantee that the guest operating system filesystem has also been expanded.

# 🗁 Disk Performance Problems

A VM can experience slow application performance because of disk throughput or IOPS limitations.

Symptoms include:

* Slow database operations.
* High disk latency.
* Application timeouts.
* Slow file operations.
* Increased I/O wait.

Inspect Linux disk statistics:

```bash
iostat -xz 5
```

Inspect disk activity:

```bash
sudo iotop
```

Inspect disk information:

```bash
lsblk -o NAME,SIZE,TYPE,MOUNTPOINT
```

Possible solutions:

* Select an appropriate persistent disk type.
* Increase disk capacity when performance scales with size.
* Distribute workloads across suitable disks.
* Reduce unnecessary disk operations.
* Optimize database queries and storage patterns.
* Monitor disk latency and throughput.

The available disk performance depends on the disk type, size, VM configuration, and applicable service limits.

# 🗁 Startup Script Failures

Startup scripts automate initialization tasks when a VM boots.

A startup script may fail because of:

* Invalid shell syntax.
* Missing packages.
* Incorrect permissions.
* Network connectivity problems.
* Repository availability.
* Package manager failures.
* Incorrect metadata configuration.

Inspect startup script metadata:

```bash
gcloud compute instances describe INSTANCE_NAME \
  --zone=ZONE \
  --format="yaml(metadata.items)"
```

On supported Linux VMs, inspect the startup script service:

```bash
sudo systemctl status google-startup-scripts.service
```

Inspect startup script logs:

```bash
sudo journalctl -u google-startup-scripts.service
```

Inspect system logs:

```bash
sudo journalctl -xe
```

Example startup script:

```bash
#!/bin/bash

set -euo pipefail

apt-get update
apt-get install -y nginx

systemctl enable nginx
systemctl start nginx
```

The `set -euo pipefail` directive helps scripts fail when commands fail, unset variables are referenced, or pipeline commands return errors.

# 🗁 Metadata Server Problems

Compute Engine provides a metadata server that exposes instance and project metadata to workloads running inside a VM.

Metadata can contain:

* Instance information.
* Project information.
* Startup scripts.
* Custom metadata.
* Service account identity information.
* Access tokens for attached service accounts.

The metadata server is available at:

```text
http://metadata.google.internal/computeMetadata/v1/
```

Example request:

```bash
curl \
  -H "Metadata-Flavor: Google" \
  "http://metadata.google.internal/computeMetadata/v1/instance/"
```

Inspect the instance name:

```bash
curl \
  -H "Metadata-Flavor: Google" \
  "http://metadata.google.internal/computeMetadata/v1/instance/name"
```

If metadata requests fail, investigate:

* Whether the command is running inside the VM.
* DNS resolution for `metadata.google.internal`.
* Guest operating system networking.
* Local firewall rules.
* Metadata request headers.

Do not expose metadata-server credentials or access tokens in application logs.

# 🗁 Network Connectivity Troubleshooting

A VM can be running while its network connectivity is unavailable.

Common causes include:

* Firewall rules.
* Incorrect subnet configuration.
* Missing routes.
* Incorrect network tags.
* Network interface problems.
* DNS failures.
* Incorrect IP configuration.
* Guest operating system firewall rules.

Inspect network interfaces:

```bash
gcloud compute instances describe INSTANCE_NAME \
  --zone=ZONE \
  --format="yaml(networkInterfaces)"
```

Inspect VPC networks:

```bash
gcloud compute networks list
```

Inspect subnets:

```bash
gcloud compute networks subnets list
```

Inspect routes:

```bash
gcloud compute routes list
```

Inspect firewall rules:

```bash
gcloud compute firewall-rules list
```

Inside Linux, inspect IP addresses:

```bash
ip addr
```

Inspect routes:

```bash
ip route
```

Test connectivity:

```bash
ping -c 4 8.8.8.8
```

Test DNS resolution:

```bash
getent hosts google.com
```

Test an application endpoint:

```bash
curl -I https://example.com
```

# 🗁 VPC Firewall Troubleshooting

Google Cloud VPC firewall rules control traffic entering and leaving VM network interfaces.

Inspect firewall rules:

```bash
gcloud compute firewall-rules list \
  --format="table(name,network,direction,priority,disabled)"
```

Describe a rule:

```bash
gcloud compute firewall-rules describe RULE_NAME
```

Verify:

* Network association.
* Direction.
* Priority.
* Action.
* Protocol and ports.
* Source or destination ranges.
* Target tags or service accounts.
* Rule disabled status.

Firewall rules can be affected by hierarchical firewall policies and other applicable network security controls.

A successful firewall rule match does not guarantee application connectivity. Routing, guest operating system firewall rules, and service availability must also be checked.

# 🗁 Cloud NAT Troubleshooting

Cloud NAT provides outbound NAT for supported private resources.

When a VM cannot access the internet, investigate:

* Cloud NAT configuration.
* Cloud Router configuration.
* Subnet coverage.
* NAT IP allocation.
* Port allocation.
* Firewall rules.
* DNS resolution.
* Destination availability.

List Cloud Routers:

```bash
gcloud compute routers list
```

Inspect a router:

```bash
gcloud compute routers describe ROUTER_NAME \
  --region=REGION
```

Inspect NAT configuration:

```bash
gcloud compute routers nats describe NAT_NAME \
  --router=ROUTER_NAME \
  --region=REGION
```

Cloud NAT does not provide general unsolicited inbound connectivity to private VMs.

# 🗁 DNS Troubleshooting

DNS problems can prevent applications from reaching services by hostname.

Test DNS resolution:

```bash
nslookup example.com
```

Or:

```bash
dig example.com
```

Inspect resolver configuration:

```bash
cat /etc/resolv.conf
```

Test the destination using an IP address when appropriate:

```bash
curl -I https://93.184.216.34
```

A successful IP connection with a failed hostname lookup may indicate a DNS problem, although TLS hostname validation and virtual hosting must also be considered.

Investigate:

* Cloud DNS configuration.
* Private DNS zones.
* DNS forwarding.
* Guest operating system resolver settings.
* Network reachability to the configured resolver.

# 🗁 CPU Performance Problems

High CPU utilization can cause slow application responses and request timeouts.

Possible causes include:

* Inefficient application code.
* CPU-intensive background jobs.
* High request volume.
* Infinite loops.
* Excessive context switching.
* Incorrect machine sizing.

Inspect CPU usage:

```bash
top
```

Alternative:

```bash
htop
```

Inspect CPU information:

```bash
lscpu
```

Inspect load averages:

```bash
uptime
```

Review Cloud Monitoring metrics such as CPU utilization and instance-level performance indicators.

Possible solutions:

* Optimize application code.
* Identify CPU-intensive processes.
* Reduce unnecessary background work.
* Introduce horizontal scaling.
* Increase machine capacity when justified.
* Review workload scheduling.

CPU utilization should be analyzed alongside request volume, latency, and application-level metrics.

# 🗁 Memory Problems

Memory pressure can cause slow applications, process termination, and system instability.

Common symptoms include:

* Out-of-memory errors.
* Process crashes.
* Heavy swapping.
* Slow response times.
* Failed application startup.

Inspect memory:

```bash
free -h
```

Inspect processes:

```bash
ps aux --sort=-%mem | head
```

Inspect kernel messages:

```bash
sudo dmesg | grep -i -E "out of memory|killed process"
```

Inspect memory usage over time:

```bash
vmstat 5
```

Possible solutions:

* Identify memory leaks.
* Reduce application memory consumption.
* Tune application concurrency.
* Increase VM memory capacity.
* Add memory limits where appropriate.
* Introduce horizontal scaling.

# 🗁 VM Performance Monitoring

Cloud Monitoring provides infrastructure metrics for Compute Engine instances.

Useful indicators include:

| Metric | Purpose |
|---|---|
| CPU utilization | Measures CPU usage |
| Disk read operations | Measures read activity |
| Disk write operations | Measures write activity |
| Disk throughput | Measures data transfer |
| Network received bytes | Measures incoming network traffic |
| Network sent bytes | Measures outgoing network traffic |
| Memory utilization | Available through supported guest metrics and agents |
| Disk utilization | Available through supported guest metrics and agents |

Install the Ops Agent when additional guest operating system metrics and logs are required.

On supported Debian or Ubuntu systems, the installation process can be performed using the official Google Cloud Ops Agent instructions.

[Ops Agent Installation](https://cloud.google.com/stackdriver/docs/solutions/agents/ops-agent/installation)

# 🗁 Managed Instance Group Troubleshooting

Managed instance groups (MIGs) manage multiple VM instances using instance templates.

Common problems include:

* Failed instance creation.
* Unhealthy instances.
* Autohealing loops.
* Incorrect instance templates.
* Failed rolling updates.
* Insufficient quota.
* Health-check configuration problems.

List managed instance groups:

```bash
gcloud compute instance-groups managed list
```

Inspect a managed instance group:

```bash
gcloud compute instance-groups managed describe MIG_NAME \
  --zone=ZONE
```

For a regional managed instance group:

```bash
gcloud compute instance-groups managed describe MIG_NAME \
  --region=REGION
```

List instances in a zonal group:

```bash
gcloud compute instance-groups managed list-instances MIG_NAME \
  --zone=ZONE
```

Inspect the group configuration and verify:

* Instance template.
* Target size.
* Autoscaling configuration.
* Health-check configuration.
* Autohealing policy.
* Update policy.
* Regional or zonal deployment settings.

# 🗁 Health Check Problems

Health checks determine whether an instance or application is responding as expected.

A VM can be running while its application is unhealthy.

Common causes include:

* Incorrect health-check port.
* Application not listening.
* Incorrect request path.
* Firewall blocking health-check traffic.
* Application startup delay.
* Incorrect protocol configuration.

For supported Google Cloud load balancer health checks, verify the applicable health-check firewall requirements and source ranges.

For many Google Cloud health-check systems, documented probe ranges include:

```text
35.191.0.0/16
130.211.0.0/22
```

The required ranges and firewall behavior depend on the load balancer and health-check architecture.

Test an application locally:

```bash
curl -I http://localhost:8080/health
```

Inspect listening ports:

```bash
sudo ss -tulnp
```

Inspect application logs:

```bash
sudo journalctl -u APPLICATION_SERVICE
```

# 🗁 Instance Template Problems

Instance templates define the configuration used to create VM instances in a managed instance group.

A faulty template can repeatedly create unhealthy or incorrectly configured instances.

Inspect templates:

```bash
gcloud compute instance-templates list
```

Describe a template:

```bash
gcloud compute instance-templates describe TEMPLATE_NAME
```

Review:

* Machine type.
* Boot disk image.
* Network configuration.
* Service account.
* Startup scripts.
* Metadata.
* Network tags.
* Access scopes.

When correcting a template, create a new template and update the managed instance group according to the intended rollout strategy.

# 🗁 VM Stop and Start Problems

A VM may fail to start or stop because of:

* Insufficient capacity.
* Resource configuration problems.
* API errors.
* IAM restrictions.
* Guest operating system shutdown problems.
* Pending infrastructure operations.

Start a VM:

```bash
gcloud compute instances start INSTANCE_NAME \
  --zone=ZONE
```

Stop a VM:

```bash
gcloud compute instances stop INSTANCE_NAME \
  --zone=ZONE
```

Reset a VM:

```bash
gcloud compute instances reset INSTANCE_NAME \
  --zone=ZONE
```

A reset performs a hard reset and can interrupt workloads. It should not be used as a substitute for graceful shutdown.

Inspect instance operations and error details when lifecycle commands fail.

# 🗁 Disk Attachment Problems

Persistent disks can be attached to VM instances.

Attachment failures can result from:

* Disk already attached in an incompatible mode.
* Zonal location mismatch.
* Unsupported disk and VM configuration.
* Missing permissions.
* Device attachment limits.
* Disk configuration errors.

Inspect disks:

```bash
gcloud compute disks list
```

Inspect a disk:

```bash
gcloud compute disks describe DISK_NAME \
  --zone=ZONE
```

Inspect VM attachments:

```bash
gcloud compute instances describe INSTANCE_NAME \
  --zone=ZONE \
  --format="yaml(disks)"
```

Verify that the disk's location and attachment configuration are compatible with the VM.

# 🗁 VM Deletion Problems

VM deletion may fail because of:

* Insufficient permissions.
* Resource dependencies.
* API errors.
* Managed instance group ownership.
* Disk deletion configuration.
* In-progress operations.

Delete an individual VM:

```bash
gcloud compute instances delete INSTANCE_NAME \
  --zone=ZONE
```

Before deleting, inspect attached disks and determine whether they should be preserved.

A VM deletion does not necessarily delete every attached persistent disk. Disk auto-delete settings determine what happens to disks associated with the instance.

# 🗁 Cloud Logging for Compute Troubleshooting

Cloud Logging can help investigate VM and application failures.

Open:

<https://console.cloud.google.com/logs>

Find Compute Engine instance logs:

```text
resource.type = "gce_instance"
```

Find error-level VM logs:

```text
resource.type = "gce_instance"
severity >= ERROR
```

Find logs for a specific instance:

```text
resource.type = "gce_instance"
resource.labels.instance_id = "INSTANCE_ID"
```

Find application messages:

```text
resource.type = "gce_instance"
textPayload:"connection failed"
```

For guest operating system logs, verify that the relevant logging agent or integration is installed and configured.

# 🗁 Compute Engine API and Operation Errors

Google Cloud operations can fail even when a command is syntactically valid.

An operation error may identify:

* Permission failures.
* Quota violations.
* Invalid configuration.
* Resource conflicts.
* Capacity limitations.
* Unsupported parameters.

Inspect the command output first.

For operations that expose an operation resource, inspect the corresponding operation using the appropriate Compute Engine operations command.

Example:

```bash
gcloud compute operations list \
  --filter="status=RUNNING"
```

For zonal operations:

```bash
gcloud compute operations list \
  --filter="zone:us-central1-a"
```

For more detailed investigation, inspect the operation's error information through the Compute Engine API or Console.

# 🗁 Systematic Troubleshooting Workflow

A repeatable troubleshooting process reduces investigation time.

```mermaid
flowchart TD
    A["Problem Detected"] --> B["Collect Error and VM Details"]
    B --> C["Check VM Lifecycle State"]
    C --> D{"Is VM Running?"}
    D -->|No| E["Inspect Provisioning and Boot Logs"]
    D -->|Yes| F["Check Network and Access"]
    E --> G["Inspect Disk and OS"]
    F --> H{"Can Application Be Reached?"}
    H -->|No| I["Inspect Firewall, Routes and DNS"]
    H -->|Yes| J["Inspect Application Logs"]
    G --> K["Identify Infrastructure or OS Failure"]
    I --> K
    J --> L["Check CPU, Memory and Disk"]
    K --> M["Apply Corrective Action"]
    L --> M
    M --> N["Verify Recovery"]
    N --> O["Document Root Cause"]
```

# 🗁 Practical Lab: Troubleshoot a Compute Engine VM

**Requirements**

* Google Cloud project.
* Google Cloud CLI.
* Compute Engine API enabled.
* Appropriate Compute Engine permissions.
* A Linux VM instance.

**Step 1: Set the project**

```bash
gcloud config set project PROJECT_ID
```

**Step 2: Create a test VM**

```bash
gcloud compute instances create troubleshooting-vm \
  --zone=us-central1-a \
  --machine-type=e2-micro \
  --image-family=debian-12 \
  --image-project=debian-cloud \
  --boot-disk-size=10GB
```

**Step 3: Inspect the VM**

```bash
gcloud compute instances describe troubleshooting-vm \
  --zone=us-central1-a
```

**Step 4: Connect using SSH**

```bash
gcloud compute ssh troubleshooting-vm \
  --zone=us-central1-a
```

**Step 5: Inspect system resources**

Inside the VM:

```bash
uptime
free -h
df -h
lsblk
```

**Step 6: Inspect network configuration**

```bash
ip addr
ip route
```

**Step 7: Inspect system logs**

```bash
sudo journalctl -p err -b
```

**Step 8: Inspect serial output**

Exit the SSH session and run:

```bash
gcloud compute instances get-serial-port-output troubleshooting-vm \
  --zone=us-central1-a
```

**Step 9: Inspect Cloud Logging**

Search for:

```text
resource.type = "gce_instance"
```

Use the VM instance ID to narrow the results.

**Step 10: Test SSH troubleshooting**

Inspect the VM's network tags and firewall configuration.

Confirm that SSH access is allowed from the appropriate source.

**Step 11: Stop the VM**

```bash
gcloud compute instances stop troubleshooting-vm \
  --zone=us-central1-a
```

**Step 12: Start the VM**

```bash
gcloud compute instances start troubleshooting-vm \
  --zone=us-central1-a
```

**Step 13: Verify recovery**

```bash
gcloud compute instances describe troubleshooting-vm \
  --zone=us-central1-a \
  --format="get(status)"
```

**Step 14: Clean up**

```bash
gcloud compute instances delete troubleshooting-vm \
  --zone=us-central1-a
```

Confirm the deletion when prompted.

# 🗁 Compute Troubleshooting Best Practices

* Collect VM configuration and error information before changing resources.
* Check VM lifecycle state first.
* Verify quotas and zone capacity during provisioning failures.
* Use serial console output for boot-related problems.
* Prefer OS Login and IAM-based access management.
* Use IAP for controlled SSH access to private VMs.
* Restrict SSH firewall rules to trusted sources.
* Monitor CPU, memory, disk, and network utilization.
* Use Cloud Logging for centralized diagnostics.
* Preserve application stack traces.
* Validate startup scripts before deployment.
* Use snapshots and backups before risky disk recovery operations.
* Inspect managed instance group health checks.
* Avoid resetting production VMs without understanding the impact.
* Document root causes and corrective actions.
* Use infrastructure as code to maintain consistent VM configurations.

# 🗁 Knowledge Check

1. What are the common causes of Compute Engine VM creation failures?
2. How can you inspect VM lifecycle status?
3. What is the difference between `TERMINATED` and a deleted VM?
4. How do you troubleshoot insufficient quota?
5. Why can a VM fail to boot after successful creation?
6. What is the purpose of serial console access?
7. How can you investigate SSH connection failures?
8. What is OS Login?
9. What is the purpose of IAP TCP forwarding?
10. Why should SSH access be restricted to trusted source ranges?
11. How do you inspect persistent disk attachments?
12. How can startup script failures be investigated?
13. What is the Compute Engine metadata server?
14. How do you troubleshoot DNS resolution problems?
15. What is the role of VPC firewall rules?
16. How does Cloud NAT support private VM connectivity?
17. What tools can help investigate high CPU utilization?
18. How can memory exhaustion be detected?
19. What is the purpose of a managed instance group health check?
20. How do you investigate a failed VM operation?
21. Why might a running VM still be unreachable?
22. What is the difference between a VM infrastructure problem and an application problem?
23. Why should disk snapshots be considered before recovery operations?
24. How can Cloud Logging support compute troubleshooting?

# 🗁 Official Documentation

* [Compute Engine Documentation](https://cloud.google.com/compute/docs)
* [Troubleshooting VM Instances](https://cloud.google.com/compute/docs/troubleshooting)
* [VM Instance Lifecycle](https://cloud.google.com/compute/docs/instances/instance-life-cycle)
* [Connect to Linux VMs](https://cloud.google.com/compute/docs/connect/standard-ssh)
* [OS Login](https://cloud.google.com/compute/docs/oslogin)
* [IAP TCP Forwarding](https://cloud.google.com/iap/docs/using-tcp-forwarding)
* [Serial Console](https://cloud.google.com/compute/docs/troubleshooting/troubleshooting-using-serial-console)
* [Startup Scripts](https://cloud.google.com/compute/docs/instances/startup-scripts)
* [Compute Engine Disks](https://cloud.google.com/compute/docs/disks)
* [Managed Instance Groups](https://cloud.google.com/compute/docs/instance-groups)
* [Cloud Monitoring](https://cloud.google.com/monitoring/docs)
* [Cloud Logging](https://cloud.google.com/logging/docs)
* [Ops Agent](https://cloud.google.com/stackdriver/docs/solutions/agents/ops-agent)

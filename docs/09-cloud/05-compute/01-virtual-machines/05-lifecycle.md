# Virtual Machine Lifecycle

The virtual machine lifecycle describes the stages a VM passes through from creation and initial provisioning to operation, maintenance, suspension, termination, and deletion.

Understanding the VM lifecycle is essential for managing cloud infrastructure efficiently. It helps administrators control compute resources, maintain availability, perform maintenance, troubleshoot failures, and optimize infrastructure costs.

Cloud providers expose lifecycle operations through management consoles, command-line interfaces, APIs, and automation tools.

Although lifecycle terminology differs between providers, the fundamental operations are similar.

# 🗁 Learning Objectives

By the end of this document, you should be able to:

* Understand the virtual machine lifecycle.
* Identify common VM states.
* Explain VM provisioning and initialization.
* Start, stop, restart, suspend, and delete VMs.
* Understand VM maintenance operations.
* Manage VM configuration changes.
* Understand snapshots and machine images.
* Automate VM lifecycle operations.
* Troubleshoot common lifecycle problems.
* Apply lifecycle management best practices.

# 🗁 What Is the VM Lifecycle?

The VM lifecycle represents the sequence of operations and state transitions that occur throughout a virtual machine's existence.

A typical lifecycle includes:

1. VM creation.
2. Resource provisioning.
3. Operating system initialization.
4. Running workloads.
5. Monitoring and maintenance.
6. Stopping or suspending.
7. Restarting or resuming.
8. Termination or deletion.

```mermaid
flowchart TD
    A["VM Creation"] --> B["Provisioning"]
    B --> C["Operating System Initialization"]
    C --> D["Running"]
    D --> E["Monitoring and Maintenance"]
    E --> F{"Lifecycle Operation"}
    F -->|Continue| D
    F -->|Stop| G["Stopped"]
    F -->|Suspend| H["Suspended"]
    G -->|Start| D
    H -->|Resume| D
    G -->|Delete| I["Deleted"]
    D -->|Terminate| J["Terminated"]
    J -->|Delete| I
```

The exact state names and available transitions depend on the cloud provider and virtualization platform.

# 🗁 VM Lifecycle States

A VM can move through several states during its lifetime.

| State | Description |
|---|---|
| Creating | A request to create the VM has been submitted |
| Provisioning | Compute and related resources are being allocated |
| Starting | The VM is transitioning into an active state |
| Running | The VM is operating and executing workloads |
| Stopping | The VM is transitioning to a stopped state |
| Stopped | The VM is powered off but its configuration may remain |
| Suspending | The VM is saving its execution state |
| Suspended | The VM is paused with its state preserved |
| Restarting | The VM is being restarted |
| Terminating | The VM is being shut down or removed |
| Deleted | The VM resource no longer exists |

Not every provider exposes all these states, and some providers use different terminology.

For example:

* AWS EC2 commonly uses `pending`, `running`, `stopping`, `stopped`, `shutting-down`, and `terminated`.
* Azure Virtual Machines exposes provisioning states and power states separately.
* Google Compute Engine exposes states such as `PROVISIONING`, `STAGING`, `RUNNING`, `STOPPING`, `SUSPENDING`, `SUSPENDED`, and `TERMINATED`.

# 🗁 VM Provisioning

Provisioning is the process of creating and preparing a VM for use.

It generally involves:

* Selecting a cloud region and availability zone.
* Selecting an instance type or machine type.
* Choosing an operating system image.
* Allocating CPU and memory.
* Creating or attaching storage.
* Configuring network interfaces.
* Assigning security policies.
* Configuring authentication.
* Applying startup configuration.

```mermaid
flowchart TD
    A["Provisioning Request"] --> B["Validate Configuration"]
    B --> C["Allocate Compute Resources"]
    C --> D["Create or Attach Disks"]
    D --> E["Configure Networking"]
    E --> F["Apply Security Configuration"]
    F --> G["Boot Operating System"]
    G --> H["VM Ready"]
```

Provisioning may fail because of:

* Insufficient regional capacity.
* Invalid machine configuration.
* Resource quota limits.
* Missing permissions.
* Unsupported image or machine type.
* Network configuration errors.
* Billing or subscription restrictions.

# 🗁 VM Initialization

After provisioning, the VM starts its operating system and prepares its environment.

Initialization tasks may include:

* Operating system boot.
* Filesystem mounting.
* Network configuration.
* Service initialization.
* User account setup.
* Security configuration.
* Application installation.
* Monitoring agent installation.

Cloud providers support startup scripts and initialization mechanisms to automate these operations.

For example, a Linux startup script might install and start Nginx.

```bash
#!/bin/bash

apt-get update

apt-get install -y nginx

systemctl enable nginx

systemctl start nginx
```

Startup scripts should be designed to be repeatable where possible. Repeated execution should not create duplicate resources or leave the system in an inconsistent state.

# 🗁 Starting a VM

Starting a VM changes it from a stopped state to a running state.

Typical reasons include:

* Restoring an application after scheduled maintenance.
* Restarting a development environment.
* Recovering from a planned shutdown.
* Activating an application server during business hours.

**AWS EC2**

```bash
aws ec2 start-instances \
  --instance-ids i-0123456789abcdef0
```

**Azure CLI**

```bash
az vm start \
  --resource-group my-resource-group \
  --name my-vm
```

**Google Cloud CLI**

```bash
gcloud compute instances start my-vm \
  --zone=us-central1-a
```

A start operation may take time while the cloud provider allocates resources and boots the operating system.

# 🗁 Stopping a VM

Stopping a VM powers it off while retaining its VM configuration and, depending on the provider and operation, its attached persistent storage.

Common reasons include:

* Scheduled maintenance.
* Development environment shutdown.
* Temporary workload inactivity.
* Cost optimization.
* Troubleshooting.

**AWS EC2**

```bash
aws ec2 stop-instances \
  --instance-ids i-0123456789abcdef0
```

**Azure CLI**

```bash
az vm deallocate \
  --resource-group my-resource-group \
  --name my-vm
```

**Google Cloud CLI**

```bash
gcloud compute instances stop my-vm \
  --zone=us-central1-a
```

Important differences exist between providers.

For example, stopping an EC2 instance through the AWS stop operation normally stops instance compute billing, but EBS storage charges continue. Azure deallocation releases the VM's compute allocation, while managed disk charges continue. Google Compute Engine also retains persistent disk resources after stopping a VM.

Other resources, such as reserved IP addresses, snapshots, licenses, and attached services, may continue generating charges.

# 🗁 Graceful Shutdown

A graceful shutdown allows the operating system and applications to close properly before power is removed.

It helps prevent:

* Filesystem corruption.
* Incomplete database transactions.
* Lost application data.
* Interrupted background jobs.
* Unclean service termination.

On Linux:

```bash
sudo shutdown -h now
```

To schedule a shutdown:

```bash
sudo shutdown -h +10
```

To cancel a scheduled shutdown:

```bash
sudo shutdown -c
```

Cloud management operations may request an operating system shutdown, but forced termination or provider-specific behavior can affect how gracefully the guest operating system stops.

For stateful applications, verify that databases and other critical services have completed their shutdown procedures.

# 🗁 Restarting a VM

Restarting a VM performs a shutdown followed by another boot.

Common reasons include:

* Applying operating system updates.
* Recovering from certain software failures.
* Applying configuration changes.
* Restarting system services that require a reboot.

**AWS EC2**

```bash
aws ec2 reboot-instances \
  --instance-ids i-0123456789abcdef0
```

**Azure CLI**

```bash
az vm restart \
  --resource-group my-resource-group \
  --name my-vm
```

**Google Cloud CLI**

```bash
gcloud compute instances reset my-vm \
  --zone=us-central1-a
```

A reset operation is not necessarily equivalent to a graceful restart. It may behave more like a power cycle.

Whenever possible, use a graceful operating system restart for routine maintenance.

# 🗁 Suspending a VM

Suspending a VM preserves its execution state so that it can resume later.

Depending on the platform, the VM's memory contents and execution state may be saved to storage.

Suspension can be useful for:

* Preserving an interactive environment.
* Pausing certain development workloads.
* Temporarily stopping CPU execution without rebuilding the environment.

Suspension differs from stopping.

| Operation | Behavior |
|---|---|
| Stop | Powers off the VM |
| Suspend | Preserves execution state where supported |
| Restart | Reboots the operating system |
| Reset | Forces a restart or power-cycle-like operation |

Suspension is not supported by every VM family or cloud provider configuration.

Its storage requirements and billing behavior should be checked before using it.

# 🗁 Resuming a VM

Resuming a suspended VM restores its saved execution state.

A resumed VM may continue from its previous state instead of performing a complete operating system boot.

This is different from starting a stopped VM.

The availability of resume operations depends on the virtualization platform and VM configuration.

# 🗁 VM Deallocation and Termination

Deallocation and termination describe the release of compute resources, but their meanings vary by provider.

**Azure deallocation**

Azure deallocation releases the VM's compute allocation. The VM resource and attached managed disks can remain available.

**AWS termination**

Terminating an EC2 instance initiates its removal. The instance eventually enters the `terminated` state.

The behavior of attached storage depends on the instance's block device configuration and deletion settings.

**Google Cloud termination**

Google Compute Engine uses the `TERMINATED` state for stopped instances. The VM resource can remain and be started again unless it is deleted.

Do not assume that the same state name means the same lifecycle behavior across providers.

# 🗁 Deleting a VM

Deleting a VM removes its virtual machine resource.

Before deletion, consider:

* Whether application data must be retained.
* Whether disks should be preserved.
* Whether snapshots are required.
* Whether static IP addresses should be released.
* Whether network interfaces are shared.
* Whether backup policies must be updated.
* Whether monitoring and automation references need cleanup.

A safe deletion process should include:

1. Identify the VM and its dependencies.
2. Confirm the deletion request.
3. Back up important data.
4. Create snapshots if necessary.
5. Review disk deletion settings.
6. Review network resource dependencies.
7. Delete the VM.
8. Verify the final resource state.
9. Confirm that unwanted resources were removed.

```mermaid
flowchart TD
    A["Deletion Request"] --> B["Identify VM Dependencies"]
    B --> C["Review Data Retention"]
    C --> D{"Backup Required?"}
    D -->|Yes| E["Create Backup or Snapshot"]
    D -->|No| F["Review Deletion Settings"]
    E --> F
    F --> G["Delete VM"]
    G --> H["Verify Resource Removal"]
    H --> I["Clean Up Unused Resources"]
```

Deleting a VM does not automatically guarantee that every associated resource has been deleted.

# 🗁 Changing VM Configuration

VM configuration may need to change as workloads grow.

Common changes include:

* Increasing CPU capacity.
* Increasing memory.
* Expanding disk size.
* Attaching additional disks.
* Changing network interfaces.
* Updating metadata.
* Changing security groups or firewall rules.
* Modifying service accounts or managed identities.

Some configuration changes can be applied while a VM is running. Others require the VM to be stopped or deallocated.

For example, changing an instance type may require a stopped VM depending on the provider and operation.

Before making changes:

1. Check provider-specific modification requirements.
2. Review application compatibility.
3. Plan maintenance if downtime is required.
4. Create backups where appropriate.
5. Apply the configuration change.
6. Start or restart the VM if necessary.
7. Validate application functionality.

# 🗁 VM Snapshots

A snapshot captures a point-in-time representation of a disk or supported storage resource.

Snapshots are useful for:

* Recovering from configuration mistakes.
* Creating test environments.
* Preparing for maintenance.
* Preserving important data.
* Building reusable images.

A snapshot is not automatically a complete backup of an application.

For example, a snapshot taken while a database is actively writing may require application-aware consistency procedures.

A reliable backup strategy should consider:

* Application consistency.
* Database transaction state.
* Snapshot retention.
* Recovery time objectives.
* Recovery point objectives.
* Cross-region backup requirements.

# 🗁 VM Images and Cloning

A VM image is a reusable template for creating new virtual machines.

Images commonly include:

* An operating system.
* Installed software.
* Configuration files.
* System settings.
* Optional application components.

Cloning creates another VM from an existing VM or image.

Typical use cases include:

* Reproducing development environments.
* Creating identical application servers.
* Deploying a standard server configuration.
* Preparing disaster recovery environments.

Before cloning, consider:

* Machine identity.
* Hostnames.
* SSH host keys.
* Application secrets.
* Network configuration.
* Domain membership.
* Monitoring agent identity.

Cloned systems should not accidentally share identities or credentials that are expected to be unique.

# 🗁 VM Lifecycle Automation

Manual VM management becomes difficult as infrastructure grows.

Automation tools help perform lifecycle operations consistently.

Common automation options include:

* Cloud provider CLI tools.
* Infrastructure as Code.
* Configuration management.
* SDKs and APIs.
* Scheduled automation.
* Event-driven workflows.

Examples of relevant tools include:

| Tool | Purpose |
|---|---|
| Terraform | Provision and manage infrastructure |
| Ansible | Configure and manage operating systems |
| AWS CLI | Manage AWS resources |
| Azure CLI | Manage Azure resources |
| Google Cloud CLI | Manage Google Cloud resources |
| Cloud provider SDKs | Automate lifecycle operations through code |

# 🗁 Terraform VM Lifecycle Example

Terraform can define a VM and manage its infrastructure lifecycle.

Example using the AWS provider:

```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.0"
    }
  }
}

provider "aws" {
  region = "us-east-1"
}

resource "aws_instance" "web" {
  ami           = "ami-0123456789abcdef0"
  instance_type = "t3.micro"

  tags = {
    Name        = "web-server"
    Environment = "development"
  }
}
```

Initialize the configuration:

```bash
terraform init
```

Review the proposed changes:

```bash
terraform plan
```

Create or update the VM:

```bash
terraform apply
```

Destroy the resources managed by this configuration:

```bash
terraform destroy
```

The example AMI identifier is a placeholder. Replace it with an appropriate image ID for the selected region and architecture.

Terraform manages infrastructure configuration and state. Direct manual changes outside Terraform can create configuration drift.

# 🗁 Scheduled VM Lifecycle Management

Scheduled lifecycle operations can reduce costs for environments that do not need to run continuously.

Examples include:

* Stopping development VMs outside business hours.
* Starting test environments before scheduled testing.
* Shutting down temporary training environments.
* Cleaning up short-lived experimental infrastructure.

A scheduling policy should consider:

* Business operating hours.
* Time zones.
* Workload dependencies.
* Active user sessions.
* Background jobs.
* Backup schedules.
* Maintenance windows.

Do not schedule shutdowns for systems that require continuous availability without an appropriate service design.

# 🗁 Monitoring VM Lifecycle Events

Lifecycle monitoring helps administrators understand what happened to a VM and when it happened.

Useful events include:

* VM creation.
* Start and stop requests.
* Restart operations.
* Configuration changes.
* Disk attachment and detachment.
* Network modifications.
* Deletion requests.
* Failed provisioning operations.

Cloud provider services can record these events.

Examples:

| Provider | Monitoring and Audit Services |
|---|---|
| AWS | CloudTrail, CloudWatch |
| Azure | Activity Log, Azure Monitor |
| Google Cloud | Cloud Audit Logs, Cloud Monitoring |

Lifecycle event logs are useful for:

* Troubleshooting.
* Security investigations.
* Change auditing.
* Cost analysis.
* Operational reporting.

# 🗁 Common VM Lifecycle Problems

| Problem | Possible Cause | Troubleshooting |
|---|---|---|
| VM creation fails | Quota or configuration issue | Inspect operation details and quotas |
| VM does not start | Capacity or image problem | Check zone capacity and boot configuration |
| VM remains in provisioning | Resource allocation failure | Inspect provider operation status |
| VM fails to stop | Guest OS or control-plane issue | Inspect shutdown and operation logs |
| SSH connection fails after start | Firewall or access configuration | Check network rules and credentials |
| VM fails after resizing | Unsupported configuration or guest issue | Review instance type compatibility |
| Disk unavailable after restart | Attachment or mount problem | Inspect disk and filesystem configuration |
| VM unexpectedly terminates | Spot interruption or automation | Review audit events and termination notices |
| Application fails after reboot | Service initialization issue | Inspect system and application logs |
| Deletion leaves resources behind | Independent resource lifecycle | Review disks, IPs, and dependencies |

# 🗁 Linux Lifecycle Troubleshooting Commands

Check system uptime:

```bash
uptime
```

Inspect the previous boot:

```bash
journalctl -b -1
```

Inspect current boot logs:

```bash
journalctl -b
```

Check system shutdown and reboot history:

```bash
last -x
```

Inspect failed system services:

```bash
systemctl --failed
```

Check the status of a service:

```bash
systemctl status nginx
```

Restart a service:

```bash
sudo systemctl restart nginx
```

Check recent kernel messages:

```bash
dmesg -T | tail -50
```

These commands help distinguish VM power-state problems from operating system and application problems.

# 🗁 VM Lifecycle Best Practices

* Define a standard provisioning process.
* Use approved and maintained operating system images.
* Automate repeatable initialization tasks.
* Apply least-privilege access controls.
* Use graceful shutdown for stateful applications.
* Monitor lifecycle events.
* Back up important data before destructive operations.
* Verify disk deletion settings before removing VMs.
* Use infrastructure as code for repeatable environments.
* Document maintenance procedures.
* Schedule non-production workloads where appropriate.
* Monitor resource usage after configuration changes.
* Test recovery procedures regularly.
* Review unused resources and their associated costs.
* Maintain clear ownership and environment labels.

# 🗁 Practical Lab: Manage a VM Lifecycle

This lab demonstrates VM lifecycle management using Google Compute Engine.

**Requirements**

* A Google Cloud project.
* Google Cloud CLI installed and authenticated.
* Compute Engine API enabled.
* Permission to create and manage Compute Engine instances.
* An appropriate project billing configuration.

**Step 1: Set the project**

```bash
gcloud config set project PROJECT_ID
```

**Step 2: Set a default compute region and zone**

```bash
gcloud config set compute/region us-central1

gcloud config set compute/zone us-central1-a
```

**Step 3: Create a VM**

```bash
gcloud compute instances create lifecycle-lab \
  --zone=us-central1-a \
  --machine-type=e2-micro \
  --image-family=debian-12 \
  --image-project=debian-cloud \
  --boot-disk-size=10GB
```

**Step 4: Inspect the VM**

```bash
gcloud compute instances describe lifecycle-lab \
  --zone=us-central1-a
```

**Step 5: Connect to the VM**

```bash
gcloud compute ssh lifecycle-lab \
  --zone=us-central1-a
```

**Step 6: Inspect the operating system**

Inside the VM:

```bash
hostnamectl
```

```bash
uptime
```

```bash
free -h
```

**Step 7: Exit the VM**

```bash
exit
```

**Step 8: Stop the VM**

```bash
gcloud compute instances stop lifecycle-lab \
  --zone=us-central1-a
```

**Step 9: Verify the VM state**

```bash
gcloud compute instances describe lifecycle-lab \
  --zone=us-central1-a \
  --format="get(status)"
```

The expected state is `TERMINATED`.

**Step 10: Start the VM again**

```bash
gcloud compute instances start lifecycle-lab \
  --zone=us-central1-a
```

**Step 11: Restart the VM**

```bash
gcloud compute instances reset lifecycle-lab \
  --zone=us-central1-a
```

A reset forces a restart. Use a graceful guest operating system restart for normal maintenance.

**Step 12: Inspect lifecycle operations**

```bash
gcloud compute operations list \
  --filter="targetLink~lifecycle-lab"
```

**Step 13: Delete the VM**

```bash
gcloud compute instances delete lifecycle-lab \
  --zone=us-central1-a
```

Confirm the deletion when prompted.

**Step 14: Verify deletion**

```bash
gcloud compute instances list \
  --filter="name=lifecycle-lab"
```

The VM should no longer appear in the results.

**Lab Outcome**

You have created a VM, inspected its configuration, connected to it, stopped it, started it, restarted it, inspected lifecycle operations, and deleted it.

# 🗁 Knowledge Check

1. What is the virtual machine lifecycle?
2. What happens during VM provisioning?
3. What is the difference between provisioning and initialization?
4. What does the running state represent?
5. What is the difference between stopping and suspending a VM?
6. What is graceful shutdown?
7. Why should databases be shut down gracefully?
8. What is the difference between restart and reset?
9. What is Azure VM deallocation?
10. What happens when an AWS EC2 instance is terminated?
11. Does stopping a VM automatically remove its persistent disks?
12. What should be checked before deleting a VM?
13. What is a VM snapshot?
14. What is the difference between a VM snapshot and a reusable image?
15. Why should cloned VMs have unique identities?
16. How can Terraform automate VM lifecycle management?
17. What is configuration drift?
18. Why is lifecycle event monitoring important?
19. Which Linux commands help inspect boot and shutdown history?
20. Why should development VMs use scheduled lifecycle management?
21. What is the relationship between VM lifecycle operations and cloud costs?
22. Why should destructive operations include a backup and recovery review?

# 🗁 Official Documentation

* [AWS EC2 Instance Lifecycle](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-instance-lifecycle.html)
* [AWS EC2 Instance State Changes](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-instance-lifecycle.html)
* [Azure Virtual Machines](https://learn.microsoft.com/azure/virtual-machines/)
* [Azure VM States and Billing](https://learn.microsoft.com/azure/virtual-machines/states-billing)
* [Google Cloud Compute Engine Instance Lifecycle](https://cloud.google.com/compute/docs/instances/instance-lifecycle)
* [Google Cloud CLI Compute Instances](https://cloud.google.com/sdk/gcloud/reference/compute/instances)
* [Terraform AWS Provider](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/instance)
* [Linux systemd Documentation](https://www.freedesktop.org/software/systemd/man/latest/)

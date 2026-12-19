# Rehost Migration

Rehost migration is a cloud migration strategy in which an existing application or workload is moved from its current infrastructure to cloud infrastructure with minimal changes to its architecture or application code.

It is commonly called **lift and shift** because the workload is lifted from its original environment and shifted to a cloud platform.

Rehosting is useful when organizations want to move workloads quickly, reduce dependence on on-premises infrastructure, or establish a cloud foundation before performing deeper modernization.

# 🗁 Learning Objectives

By the end of this document, you will be able to:

* Understand the rehost migration strategy.
* Explain lift-and-shift architecture.
* Identify suitable rehost workloads.
* Understand server and virtual machine migration.
* Plan network, storage, and security configuration.
* Understand replication and cutover.
* Identify rehost migration challenges.
* Implement a basic rehost migration workflow.
* Evaluate post-migration optimization opportunities.

# 🗁 What Is Rehost Migration?

Rehost migration moves an existing workload to a cloud environment while preserving most of its original architecture.

For example, an organization operating a web application on an on-premises virtual machine can migrate that virtual machine to a cloud compute instance.

The application may continue using the same:

* Operating system.
* Application runtime.
* Installed software.
* Database engine.
* Application code.
* Directory structure.
* Configuration files.

However, some infrastructure configuration must change to integrate with the cloud environment.

Typical changes include:

* Network configuration.
* IP addressing.
* Storage attachment.
* Firewall rules.
* Identity and access.
* Monitoring agents.
* Backup configuration.
* Cloud-specific drivers or agents.

# 🗁 Rehost Architecture

In a basic rehost migration, workloads move from existing infrastructure to cloud virtual machines.

```mermaid
flowchart LR
    subgraph Source["On-Premises Environment"]
        A[Physical Server]
        B[Virtual Machine]
        C[Application]
        D[Local Storage]
    end

    E[Migration and Replication]

    subgraph Cloud["Cloud Environment"]
        F[Cloud Virtual Machine]
        G[Application]
        H[Cloud Block Storage]
        I[Cloud Network]
    end

    A --> E
    B --> E
    C --> E
    D --> E

    E --> F
    F --> G
    F --> H
    F --> I
```

The goal is to preserve workload behavior while changing the underlying hosting environment.

# 🗁 How Rehost Migration Works

A typical rehost process includes the following activities:

1. Discover existing servers and applications.
2. Assess operating system and hardware compatibility.
3. Measure current resource utilization.
4. Prepare the cloud landing zone.
5. Configure networking and security.
6. Select target virtual machine sizes.
7. Replicate or transfer server disks.
8. Create cloud virtual machines.
9. Configure storage and network interfaces.
10. Start migrated workloads.
11. Validate application functionality.
12. Redirect production traffic.
13. Monitor and optimize the destination environment.

# 🗁 Suitable Workloads

Rehosting is particularly useful for workloads that can operate on cloud virtual machines without substantial architectural changes.

Common examples include:

**Legacy Applications**

Applications that are difficult or expensive to modify may be moved without rewriting their code.

**Virtual Machine Workloads**

Existing virtual machines can often be migrated using image conversion, disk replication, or migration services.

**Development Environments**

Development and testing systems can be moved to cloud infrastructure with relatively limited changes.

**Internal Business Applications**

Applications with stable infrastructure requirements may be suitable for rehosting.

**Applications with Fixed Dependencies**

Some applications depend on specific runtime versions, libraries, or operating system configurations that can be preserved in a cloud virtual machine.

# 🗁 When to Choose Rehost

Rehosting is appropriate when:

* Migration speed is a priority.
* The application is compatible with cloud virtual machines.
* Minimal application code changes are desirable.
* Existing infrastructure is approaching end of life.
* The organization wants to exit a data center.
* Application modernization is planned for a later phase.
* The workload has well-understood infrastructure requirements.

Rehosting may not be suitable when an application requires specialized hardware, unsupported operating systems, or infrastructure capabilities unavailable in the target environment.

# 🗁 Rehost Migration Process

```mermaid
flowchart TD
    A[Discover Existing Workload] --> B[Assess Compatibility]
    B --> C[Measure Resource Utilization]
    C --> D[Prepare Cloud Environment]
    D --> E[Configure Network and Storage]
    E --> F[Select Cloud Instance]
    F --> G[Replicate Server Data]
    G --> H[Create Cloud Virtual Machine]
    H --> I[Start and Configure Workload]
    I --> J[Application Validation]
    J --> K{Validation Successful?}
    K -->|No| L[Troubleshoot or Roll Back]
    L --> G
    K -->|Yes| M[Production Cutover]
    M --> N[Monitor and Optimize]
```

# 🗁 Server Discovery

Before migrating servers, collect information about the existing infrastructure.

Important inventory fields include:

| Field | Description |
|---|---|
| Server Name | Hostname or server identifier |
| Operating System | Windows or Linux distribution |
| OS Version | Installed operating system version |
| CPU | Processor count and architecture |
| Memory | Allocated and used RAM |
| Storage | Disk capacity and utilization |
| Network | IP address, subnet, and interfaces |
| Applications | Installed application workloads |
| Dependencies | Databases and external services |
| Criticality | Business importance |
| Utilization | CPU, memory, disk, and network usage |

Resource utilization is especially important because existing servers may be oversized or underutilized.

# 🗁 Compatibility Assessment

A rehost migration should verify that the workload can operate on the destination platform.

Check:

* Operating system support.
* CPU architecture.
* Boot mode.
* Disk partitioning.
* File system compatibility.
* Virtualization drivers.
* Network interface behavior.
* Application licensing.
* Kernel modules.
* Hardware dependencies.
* Security software compatibility.
* Backup and monitoring agents.

A virtual machine image that can be imported successfully is not necessarily guaranteed to boot or operate correctly.

# 🗁 Cloud Instance Sizing

Cloud instance selection should reflect actual workload requirements.

Important sizing factors include:

* CPU utilization.
* Memory consumption.
* Disk performance.
* Network throughput.
* Peak workload demand.
* Availability requirements.
* Operating system licensing.

Example:

| Existing Server | Current Resources | Possible Cloud Target |
|---|---|---|
| Web Server | 4 CPU, 8 GB RAM | General-purpose instance |
| API Server | 4 CPU, 16 GB RAM | General-purpose instance |
| Database Server | 8 CPU, 32 GB RAM | Memory-optimized instance |
| Batch Server | 8 CPU, 16 GB RAM | Compute-optimized instance |

These are example resource profiles, not universal instance recommendations. Benchmark the workload and verify the selected instance specifications.

# 🗁 Storage Migration

Server storage must be transferred and attached correctly.

Common storage components include:

* Operating system disks.
* Application disks.
* Database disks.
* Temporary disks.
* Log volumes.
* Shared storage.

Cloud block storage can provide persistent disks for migrated virtual machines.

Important considerations include:

* Disk capacity.
* IOPS.
* Throughput.
* Encryption.
* Snapshot support.
* File system compatibility.
* Disk attachment order.
* Boot volume configuration.
* Backup policies.

Database workloads may require additional planning for disk performance and write consistency.

# 🗁 Network Migration

The migrated server must be connected to the appropriate cloud network.

Network planning includes:

* Virtual networks.
* Subnets.
* IP address allocation.
* Routing.
* Security groups.
* Network access control.
* Firewall rules.
* DNS.
* Load balancers.
* VPN or dedicated connectivity.

Avoid assuming that source IP addresses can always be preserved. IP address changes may require updates to DNS records, firewall rules, application configurations, and integrations.

# 🗁 Identity and Security Configuration

Migrated servers must follow the destination cloud's identity and security model.

Important activities include:

* Configure administrative access.
* Create appropriate instance roles or service identities.
* Apply least-privilege permissions.
* Configure SSH or remote desktop access.
* Enable encryption for disks.
* Protect application secrets.
* Apply operating system security updates.
* Configure host firewalls.
* Enable audit logging.
* Integrate security monitoring.

Do not rely solely on the security configuration of the original data center.

# 🗁 Server Migration Methods

Several methods can be used to rehost servers.

**Virtual Machine Image Migration**

Export a virtual machine image from the source platform and import it into the cloud environment.

Typical process:

1. Shut down or prepare the source virtual machine.
2. Export the disk image.
3. Convert the image if required.
4. Upload the image to the cloud.
5. Import the image.
6. Create a cloud instance.
7. Validate boot and application behavior.

**Block-Level Replication**

Replicate disk changes from the source server to the destination environment.

Typical process:

1. Install or configure a replication agent.
2. Perform initial disk synchronization.
3. Continuously replicate changed blocks.
4. Monitor replication health.
5. Prepare final cutover.
6. Stop or restrict source writes.
7. Synchronize remaining changes.
8. Launch the destination instance.

**Backup and Restore**

Create a server backup and restore it into a cloud environment.

This approach can be suitable when downtime is acceptable and the backup format is compatible with the destination.

# 🗁 Replication Architecture

Continuous replication can reduce downtime during rehost migration.

```mermaid
flowchart TD
    A[Source Server] --> B[Replication Agent]
    B --> C[Initial Disk Transfer]
    C --> D[Cloud Staging Storage]
    D --> E[Destination Disk]
    A --> F[Changed Blocks]
    F --> B
    E --> G[Cloud Virtual Machine]
    G --> H[Application Validation]
```

Replication health should be monitored throughout the migration.

Important metrics include:

* Replication lag.
* Transfer throughput.
* Failed blocks.
* Disk synchronization progress.
* Network errors.
* Source disk utilization.

# 🗁 Cutover Planning

Cutover transfers production responsibility from the source server to the cloud instance.

A controlled cutover typically follows these steps:

1. Obtain migration approval.
2. Notify affected stakeholders.
3. Confirm destination readiness.
4. Stop or restrict application writes.
5. Complete final replication.
6. Launch or activate the cloud instance.
7. Validate application and database behavior.
8. Update DNS or load balancer targets.
9. Monitor application traffic.
10. Confirm business acceptance.

The source environment should remain available until the migration has been accepted and rollback is no longer required.

# 🗁 Rollback Planning

Rollback returns production service to the original environment when the destination fails acceptance criteria.

Rollback planning should address:

* Source server availability.
* Destination write activity.
* Database consistency.
* DNS and routing restoration.
* Application configuration.
* Data reconciliation.
* Rollback decision authority.
* Recovery time requirements.

If the cloud instance accepts new writes after cutover, those changes may need to be transferred or reconciled before returning to the source.

# 🗁 Cloud Provider Rehost Services

Major cloud platforms offer services and tools for server migration.

**AWS**

* AWS Application Migration Service.
* Amazon EC2.
* Amazon EBS.
* AWS VM Import/Export.

**Microsoft Azure**

* Azure Migrate.
* Azure Virtual Machines.
* Azure managed disks.
* Azure Site Recovery for supported replication and recovery scenarios.

**Google Cloud**

* Migration Center.
* Migrate to Virtual Machines.
* Compute Engine.
* Persistent Disk.

Tool capabilities, supported source platforms, operating systems, and migration requirements should be verified before implementation.

# 🗁 Infrastructure as Code for Rehosted Servers

Infrastructure as Code can make destination infrastructure repeatable and consistent.

Example Terraform configuration:

```hcl
provider "aws" {
  region = "ap-southeast-1"
}

resource "aws_instance" "migrated_web" {
  ami           = "ami-0123456789abcdef0"
  instance_type = "t3.medium"

  tags = {
    Name        = "migrated-web-server"
    Environment = "production"
    Migration   = "rehost"
  }
}
```

The AMI identifier and instance type are illustrative. Use a valid image ID, approved instance type, network configuration, security groups, IAM roles, and storage settings for the target account and region.

Infrastructure as Code should be reviewed and tested before applying changes to production.

# 🗁 Post-Migration Validation

After the cloud instance starts, validate its behavior.

**Operating System**

* Confirm successful boot.
* Verify system services.
* Check disk mounts.
* Confirm network interfaces.
* Review system logs.

**Application**

* Confirm application startup.
* Test HTTP endpoints.
* Verify authentication.
* Test integrations.
* Validate scheduled jobs.

**Database**

* Verify database connectivity.
* Check record consistency.
* Confirm transaction behavior.
* Review replication status if applicable.

**Infrastructure**

* Verify firewall rules.
* Confirm security group configuration.
* Check storage performance.
* Validate DNS.
* Confirm monitoring and backups.

# 🗁 Performance Optimization

A rehosted workload may not perform identically to its original environment.

Potential causes include:

* Different CPU architecture.
* Different storage performance.
* Network latency.
* Virtualization overhead.
* Different memory characteristics.
* Cloud instance limits.
* Incorrect resource sizing.

Optimization activities include:

* Right-sizing virtual machines.
* Selecting appropriate storage volumes.
* Tuning database storage.
* Reviewing network paths.
* Configuring monitoring.
* Applying autoscaling where suitable.
* Removing unused resources.

Rehosting preserves much of the existing architecture, but it does not guarantee performance equivalence.

# 🗁 Cost Considerations

Rehost migration can reduce data center ownership requirements, but cloud operating costs must be evaluated carefully.

Cost categories include:

* Virtual machine compute.
* Persistent storage.
* Backup storage.
* Network transfer.
* Load balancing.
* Monitoring.
* Licensing.
* Support.
* Disaster recovery.
* Temporary source and destination coexistence.

A common mistake is selecting cloud instance sizes based on the source server's provisioned resources rather than actual utilization.

Use workload measurements and cost estimates to select appropriate resources.

# 🗁 Common Rehost Migration Problems

| Problem | Possible Cause | Resolution |
|---|---|---|
| Virtual machine fails to boot | Unsupported boot configuration or drivers | Validate image compatibility |
| Network unavailable | Incorrect interface or routing configuration | Review network settings |
| Application fails to start | Missing dependencies or services | Compare source and destination configurations |
| Disk not detected | Incorrect disk attachment or driver | Verify storage configuration |
| Slow application performance | Incorrect instance or storage sizing | Benchmark and optimize |
| Database connection failure | Firewall or DNS differences | Validate connectivity |
| Licensing failure | Hardware or environment binding | Review licensing requirements |
| Replication delay | Network or storage bottleneck | Investigate replication throughput |
| Authentication failure | Identity integration changes | Review identity configuration |

# 🗁 Practical Lab: Plan a Virtual Machine Rehost

Scenario:

An organization operates an Ubuntu web server on an on-premises hypervisor. The server hosts a business application and uses a separate database server.

Tasks:

1. Record the web server's operating system and version.
2. Measure CPU and memory utilization.
3. Document storage volumes.
4. Identify application dependencies.
5. Identify database connectivity requirements.
6. Select a compatible cloud virtual machine.
7. Design the destination network.
8. Configure security groups and access policies.
9. Select an image transfer or replication method.
10. Define application validation tests.
11. Prepare cutover and rollback procedures.

Expected outcome:

A rehost migration plan for a real-world virtual machine workload.

# 🗁 Practical Lab: Create a Rehosted Cloud Instance

Scenario:

You need to create a cloud virtual machine that will host a migrated web application.

Tasks:

1. Prepare a cloud account.
2. Create a virtual network and subnet.
3. Select an operating system image.
4. Choose an appropriate instance size.
5. Configure persistent storage.
6. Apply firewall and access policies.
7. Launch the instance.
8. Install required application dependencies.
9. Restore or deploy the application.
10. Validate connectivity and functionality.
11. Configure monitoring.
12. Create a backup.

Expected outcome:

A cloud virtual machine ready to host a rehosted application.

# 🗁 Best Practices

* Inventory and assess workloads before migration.
* Measure actual resource utilization.
* Verify operating system and application compatibility.
* Prepare the cloud landing zone first.
* Design network connectivity carefully.
* Encrypt transferred data and destination disks.
* Use replication when reduced downtime is required.
* Monitor replication lag.
* Test migrated virtual machines before production cutover.
* Define rollback procedures.
* Keep source workloads available during the acceptance period.
* Validate application functionality and data consistency.
* Right-size cloud resources after migration.
* Establish monitoring, backup, and security controls.
* Plan modernization separately when rehosting is only the first migration phase.

# 🗁 Knowledge Check

1. What is rehost migration?
2. Why is rehost commonly called lift and shift?
3. Which workloads are suitable for rehosting?
4. What is the difference between image migration and block-level replication?
5. Why is resource utilization important before selecting cloud instances?
6. What compatibility checks should be performed?
7. Why must network configuration be reviewed after migration?
8. What is the purpose of continuous replication?
9. Why is a final synchronization required before cutover?
10. What should a rehost rollback plan include?
11. Why might a migrated application perform differently in the cloud?
12. Which cloud services can support server rehosting?
13. How does Infrastructure as Code help rehost migration?
14. Why should source systems remain available during migration acceptance?

# 🗁 Summary

Rehost migration moves existing workloads to cloud infrastructure with minimal application and architectural changes.

It is useful for organizations that need to migrate quickly, preserve legacy applications, or leave existing data centers without immediately redesigning their systems.

Successful rehosting requires workload discovery, compatibility assessment, resource sizing, storage and network planning, replication, controlled cutover, rollback preparation, and post-migration validation.

Although rehosting is often a fast path to cloud adoption, migrated workloads should still be monitored and optimized to achieve reliable performance, security, and cost efficiency.

# Vertical Scaling

Vertical scaling is the process of increasing or decreasing the computing capacity of an existing resource.

Instead of adding more servers, vertical scaling makes an individual server or instance more powerful by increasing its CPU, memory, storage capacity, or other supported resources.

It is also known as *scaling up* when capacity increases and *scaling down* when capacity decreases.

Vertical scaling is commonly used for databases, legacy applications, monolithic systems, and workloads that benefit from additional resources on a single machine.

### 🖆 Learning Objectives

By the end of this document, you should be able to:

* Explain vertical scaling and its purpose.
* Understand scale-up and scale-down operations.
* Identify CPU, memory, storage, and network scaling options.
* Compare vertical and horizontal scaling.
* Understand instance resizing.
* Plan capacity upgrades.
* Identify vertical scaling limitations.
* Understand downtime and migration considerations.
* Apply vertical scaling to cloud workloads.
* Select an appropriate scaling strategy.

# 🗁 Vertical Scaling Fundamentals

### 🖆 What Is Vertical Scaling?

Vertical scaling increases the capacity of an existing computing resource.

For example, a virtual machine may initially have:

* 2 virtual CPUs.
* 4 GB RAM.
* 50 GB disk.

After vertical scaling, it may have:

* 8 virtual CPUs.
* 16 GB RAM.
* 200 GB disk.

The application continues to run on the same logical server, but the available resources increase.

### 🖆 Scale Up

Scale up means increasing the resources allocated to an existing instance.

Example:

```text
Before scaling:

Application Server
    CPU: 2 vCPU
    RAM: 4 GB
    Disk: 50 GB

After scaling up:

Application Server
    CPU: 8 vCPU
    RAM: 16 GB
    Disk: 200 GB
```

Common reasons to scale up:

* CPU saturation.
* Memory pressure.
* High disk I/O.
* Insufficient storage capacity.
* Increasing workload complexity.
* Database performance requirements.

### 🖆 Scale Down

Scale down means reducing the resources allocated to an existing instance.

Example:

```text
Before scaling down:

Application Server
    CPU: 8 vCPU
    RAM: 16 GB

After scaling down:

Application Server
    CPU: 4 vCPU
    RAM: 8 GB
```

Common reasons:

* Persistent underutilization.
* Reduced workload demand.
* Cost optimization.
* Application optimization.
* Removal of unnecessary capacity.

### 🖆 Vertical Scaling Workflow

```mermaid
flowchart TD
    START[Monitor Existing Instance]
    ANALYZE[Analyze Resource Utilization]
    BOTTLENECK{Resource Constraint?}
    PLAN[Select Larger or Smaller Configuration]
    BACKUP[Prepare Backup and Recovery]
    CHANGE[Resize Instance]
    VERIFY[Validate Application]
    MONITOR[Monitor New Performance]

    START --> ANALYZE
    ANALYZE --> BOTTLENECK
    BOTTLENECK -->|Yes| PLAN
    BOTTLENECK -->|No| START
    PLAN --> BACKUP
    BACKUP --> CHANGE
    CHANGE --> VERIFY
    VERIFY --> MONITOR
```

# 🗁 Vertical Scaling Resources

### 🖆 CPU Scaling

CPU scaling increases processing capacity by allocating more virtual CPUs or selecting a processor configuration with greater performance.

Useful for:

* CPU-intensive applications.
* Data processing.
* Compilation.
* Complex calculations.
* High-throughput application servers.
* Database query execution.

Example:

| Configuration | vCPU |
|---|---:|
| Small instance | 2 |
| Medium instance | 4 |
| Large instance | 8 |
| Extra-large instance | 16 |

More vCPUs do not automatically produce proportional performance improvements. Application parallelism, processor architecture, memory bandwidth, and software limitations also matter.

### 🖆 Memory Scaling

Memory scaling increases the amount of RAM available to an application.

Useful for:

* In-memory databases.
* Large application heaps.
* Data analytics.
* Caching systems.
* Memory-intensive workloads.
* Applications processing large datasets.

Signs of memory pressure include:

* High memory utilization.
* Frequent garbage collection.
* Swap activity.
* Out-of-memory errors.
* Application instability.

### 🖆 Storage Capacity Scaling

Storage scaling increases the amount of available disk capacity.

Common approaches:

* Increase an existing volume size.
* Attach an additional volume.
* Expand a logical volume.
* Extend a filesystem.
* Move data to a larger storage service.

Storage capacity and storage performance are separate concerns. Increasing capacity does not necessarily increase IOPS or throughput.

### 🖆 Storage Performance Scaling

Storage performance may be improved by increasing:

* Provisioned IOPS.
* Throughput.
* Disk performance tier.
* Storage bandwidth.
* Queue depth limits, where supported.

For example, a database may need higher disk IOPS even when its storage capacity is sufficient.

### 🖆 Network Capacity Scaling

Network performance may depend on:

* Instance network bandwidth.
* Packet processing capacity.
* Network interface limits.
* Load balancer throughput.
* Connection tracking capacity.

Some cloud instance types provide different network performance levels. Selecting a larger instance may increase available network capacity.

# 🗁 Vertical Scaling Architecture

### 🖆 Basic Architecture

Vertical scaling modifies the capacity of an existing resource.

```mermaid
flowchart TD
    USERS[Users]
    APP[Application Server]
    RESOURCES[Allocated Resources]
    CPU[CPU Capacity]
    RAM[Memory Capacity]
    DISK[Storage Capacity]

    USERS --> APP
    APP --> RESOURCES
    RESOURCES --> CPU
    RESOURCES --> RAM
    RESOURCES --> DISK
```

### 🖆 Before and After Scaling

```mermaid
flowchart TD
    subgraph BEFORE["Before Scaling"]
        A1[Application Server]
        A2[2 vCPU]
        A3[4 GB RAM]
        A4[50 GB Disk]
        A1 --> A2
        A1 --> A3
        A1 --> A4
    end

    subgraph AFTER["After Scaling"]
        B1[Application Server]
        B2[8 vCPU]
        B3[16 GB RAM]
        B4[200 GB Disk]
        B1 --> B2
        B1 --> B3
        B1 --> B4
    end
```

### 🖆 Single-Instance Workload

A single-instance application is a common candidate for vertical scaling.

Examples:

* Small business applications.
* Development servers.
* Legacy applications.
* Self-managed databases.
* Applications with limited distributed-system support.

However, a single instance can remain a single point of failure even after its resources are increased.

# 🗁 Vertical vs Horizontal Scaling

### 🖆 Core Differences

| Characteristic | Vertical Scaling | Horizontal Scaling |
|---|---|---|
| Approach | Increase resource capacity | Add more instances |
| Common terminology | Scale up/down | Scale out/in |
| Architecture | Often single larger instance | Multiple coordinated instances |
| Application changes | Often minimal | May require distributed design |
| Capacity limit | Limited by instance type | Limited by platform and architecture |
| Failure isolation | Often limited | Can distribute failure impact |
| Scaling complexity | Usually simpler | Often more complex |
| State management | Local state may be easier | Shared or distributed state is important |
| Typical use | Databases and legacy systems | Web applications and distributed services |

### 🖆 Vertical Scaling Example

A database server starts with 4 vCPUs and 16 GB RAM.

As the workload increases, it is resized to 16 vCPUs and 64 GB RAM.

The database continues running as one primary server.

### 🖆 Horizontal Scaling Example

A web application starts with two application instances.

As demand increases, the platform adds six more instances behind a load balancer.

Each instance processes part of the workload.

### 🖆 Combined Scaling Strategy

Many production systems use both vertical and horizontal scaling.

For example:

* Increase the memory of each application instance.
* Add additional application instances.
* Increase database capacity.
* Add database read replicas.

```mermaid
flowchart TD
    USERS[Users]
    LB[Load Balancer]
    APP1[Application Instance A]
    APP2[Application Instance B]
    APP3[Application Instance C]
    DB[(Larger Database Instance)]
    REPLICA[(Read Replica)]

    USERS --> LB
    LB --> APP1
    LB --> APP2
    LB --> APP3

    APP1 --> DB
    APP2 --> DB
    APP3 --> DB

    DB -. Replication .-> REPLICA
```

# 🗁 Vertical Scaling in Cloud Computing

### 🖆 Cloud Virtual Machine Resizing

Cloud providers offer multiple virtual machine sizes.

An instance can often be resized to a configuration with more CPU, memory, or network capacity.

Typical process:

1. Inspect resource utilization.
2. Identify the bottleneck.
3. Select an appropriate instance type.
4. Review compatibility and service limits.
5. Prepare backup and recovery.
6. Stop or resize the instance if required.
7. Start the updated instance.
8. Verify application health.
9. Monitor the new configuration.

The exact procedure depends on the cloud provider, instance family, operating system, and attached resources.

### 🖆 Instance Families

Cloud providers offer instance families optimized for different workloads.

| Instance Family | Optimization |
|---|---|
| General purpose | Balanced CPU and memory |
| Compute optimized | High CPU capacity |
| Memory optimized | High memory capacity |
| Storage optimized | High storage performance |
| Accelerated computing | GPU or specialized accelerators |

Choose an instance family based on measured workload requirements rather than size alone.

### 🖆 Example AWS Instance Inspection

List EC2 instances:

```bash
aws ec2 describe-instances \
  --query 'Reservations[].Instances[].[InstanceId,InstanceType,State.Name]' \
  --output table
```

Inspect available instance types:

```bash
aws ec2 describe-instance-types \
  --instance-types t3.medium t3.large m7i.large \
  --query 'InstanceTypes[].[InstanceType,VCpuInfo.DefaultVCpus,MemoryInfo.SizeInMiB]' \
  --output table
```

These commands inspect instance information. They do not change running infrastructure.

### 🖆 Example Azure VM Inspection

Inspect virtual machines:

```bash
az vm list \
  --show-details \
  --output table
```

Inspect available VM sizes in a location:

```bash
az vm list-sizes \
  --location eastus \
  --output table
```

### 🖆 Example Google Cloud VM Inspection

List Compute Engine instances:

```bash
gcloud compute instances list
```

Inspect machine types:

```bash
gcloud compute machine-types list \
  --zones=us-central1-a
```

# 🗁 Vertical Scaling for Databases

### 🖆 Why Databases Use Vertical Scaling

Databases often benefit from increased CPU, memory, and storage performance on a single primary node.

Reasons include:

* Large working sets.
* Memory-intensive queries.
* High transaction rates.
* Complex joins.
* High disk I/O.
* Connection processing.
* Buffer cache requirements.

### 🖆 Database CPU Scaling

Additional CPU capacity may improve:

* Query execution.
* Sorting.
* Aggregation.
* Parallel query processing.
* Transaction processing.

However, database performance also depends on indexes, query plans, locks, storage latency, and concurrency.

### 🖆 Database Memory Scaling

Additional memory may improve database performance by allowing more frequently accessed data and indexes to remain cached.

Benefits may include:

* Reduced disk reads.
* Faster repeated queries.
* Improved buffer cache hit rates.
* Better handling of concurrent operations.

### 🖆 Database Storage Scaling

Database storage may need to grow as records, indexes, transaction logs, and temporary files increase.

Storage expansion should consider:

* Capacity.
* IOPS.
* Throughput.
* Latency.
* Backup requirements.
* Replication.
* Growth projections.

### 🖆 Managed Database Resizing

Managed database services often provide configurable instance classes or compute tiers.

Example AWS RDS modification:

```bash
aws rds modify-db-instance \
  --db-instance-identifier production-db \
  --db-instance-class db.m7g.large \
  --apply-immediately
```

The example requests an instance-class change. `--apply-immediately` can cause the modification to take effect outside the normal maintenance window, potentially introducing disruption. Production changes should be scheduled and validated appropriately.

### 🖆 Database Scaling Architecture

```mermaid
flowchart TD
    APP[Application]
    DB[(Database)]
    CPU[More CPU]
    MEMORY[More Memory]
    STORAGE[Higher Storage Capacity]
    IO[Higher IOPS]

    APP --> DB
    DB --> CPU
    DB --> MEMORY
    DB --> STORAGE
    DB --> IO
```

# 🗁 Vertical Scaling and Operating Systems

### 🖆 CPU and Memory Recognition

After resizing a virtual machine, verify that the operating system recognizes the new resources.

Linux commands:

```bash
lscpu
```

```bash
free -h
```

```bash
nproc
```

```bash
cat /proc/meminfo
```

Windows PowerShell:

```powershell
Get-CimInstance Win32_Processor |
    Select-Object Name, NumberOfCores, NumberOfLogicalProcessors
```

```powershell
Get-CimInstance Win32_ComputerSystem |
    Select-Object TotalPhysicalMemory
```

### 🖆 Disk Capacity Verification

Linux:

```bash
lsblk
```

```bash
df -h
```

```bash
sudo fdisk -l
```

Increasing the cloud disk volume may require additional operating-system and filesystem operations before the new capacity becomes usable.

### 🖆 Filesystem Expansion

For an appropriate Linux partition and filesystem, expansion may require:

1. Increasing the underlying cloud volume.
2. Extending the partition if applicable.
3. Resizing the logical volume if using LVM.
4. Expanding the filesystem.
5. Verifying available space.

Example for an ext4 filesystem on a device that has already been expanded:

```bash
sudo resize2fs /dev/nvme1n1p1
```

Example for an XFS filesystem mounted at `/data`:

```bash
sudo xfs_growfs /data
```

Device names and filesystem layouts vary. Verify the actual device and mount configuration before running storage commands.

# 🗁 Vertical Scaling Performance Analysis

### 🖆 Resource Utilization

Monitor the following metrics before resizing:

| Metric | What It Reveals |
|---|---|
| CPU utilization | Processing pressure |
| Memory utilization | Memory pressure |
| Swap usage | Memory shortage or configuration issues |
| Disk IOPS | Storage operation demand |
| Disk latency | Storage response time |
| Network throughput | Network capacity |
| Queue depth | Pending storage or application work |
| Application latency | User-perceived performance |

### 🖆 Identify the Actual Bottleneck

High CPU utilization does not always mean that a larger instance is the correct solution.

For example:

* Poor SQL queries may cause high CPU consumption.
* Memory leaks may cause increasing memory usage.
* Lock contention may reduce database throughput.
* Network latency may dominate request duration.
* Excessive disk I/O may indicate inefficient access patterns.

Investigate the bottleneck before increasing resources.

### 🖆 Capacity Planning

A capacity plan estimates future resource requirements.

Example:

Current workload:

```text
CPU: 4 vCPU
Memory: 16 GB
Average CPU utilization: 80%
Average memory utilization: 75%
```

Expected workload growth: 50%.

A preliminary capacity estimate may suggest a larger instance with more CPU and memory.

However, real capacity planning should use workload tests and performance measurements rather than simply multiplying current resources by a growth percentage.

### 🖆 Performance Testing

Test the workload before and after resizing.

Useful measurements:

* Requests per second.
* Average response time.
* 95th percentile latency.
* 99th percentile latency.
* CPU utilization.
* Memory utilization.
* Database query time.
* Disk latency.

Compare results to determine whether the resize produced meaningful improvement.

# 🗁 Vertical Scaling Limitations

### 🖆 Hardware and Instance Limits

Every instance type has maximum supported resources.

Eventually, the largest available instance may still be insufficient.

### 🖆 Downtime

Some vertical scaling operations require an instance restart or stop/start operation.

This may interrupt application availability.

The actual downtime depends on the provider, resource type, and modification.

### 🖆 Single Point of Failure

A single larger server is still a single failure domain.

If the instance becomes unavailable, the application may become unavailable unless additional recovery mechanisms exist.

### 🖆 Cost Growth

Larger instances can have significantly higher hourly or monthly costs.

A larger instance may also consume more expensive storage or network resources.

### 🖆 Diminishing Returns

Increasing CPU or memory does not always produce proportional performance improvements.

Application architecture, software limitations, lock contention, and dependency bottlenecks may prevent effective use of additional resources.

### 🖆 Scaling Disruption

Applications may require:

* Restarting services.
* Reconnecting database clients.
* Revalidating network settings.
* Rechecking storage mounts.
* Reinitializing caches.
* Performing application health checks.

# 🗁 Downtime and Risk Management

### 🖆 Pre-Scaling Checklist

Before a vertical scaling operation:

* Record current instance configuration.
* Review workload metrics.
* Confirm the target instance type.
* Check provider quotas.
* Verify operating system compatibility.
* Confirm storage compatibility.
* Review network interface limits.
* Take or verify backups.
* Prepare a rollback strategy.
* Inform affected stakeholders.
* Schedule a maintenance window if required.

### 🖆 Scaling Procedure

```mermaid
flowchart TD
    START[Start Scaling Change]
    ASSESS[Assess Resource Requirements]
    BACKUP[Verify Backup]
    APPROVE[Approve Change]
    MAINT[Enter Maintenance Window]
    RESIZE[Resize Instance]
    STARTUP[Start or Restart Workload]
    TEST[Validate Application]
    SUCCESS{Validation Passed?}
    COMPLETE[Complete Change]
    ROLLBACK[Restore Previous Configuration]
    REVIEW[Review Incident or Change]

    START --> ASSESS
    ASSESS --> BACKUP
    BACKUP --> APPROVE
    APPROVE --> MAINT
    MAINT --> RESIZE
    RESIZE --> STARTUP
    STARTUP --> TEST
    TEST --> SUCCESS
    SUCCESS -->|Yes| COMPLETE
    SUCCESS -->|No| ROLLBACK
    ROLLBACK --> REVIEW
```

### 🖆 Rollback Strategy

A rollback strategy should define:

* Previous instance configuration.
* Backup availability.
* Recovery procedure.
* Data consistency requirements.
* Application validation.
* Responsible operators.

Not every resize operation can be reversed immediately. Some platform changes may require additional steps or another maintenance window.

# 🗁 Hybrid Scaling Strategy

### 🖆 Combining Vertical and Horizontal Scaling

Vertical and horizontal scaling are not mutually exclusive.

A practical architecture may use vertical scaling for database capacity and horizontal scaling for application servers.

For example:

| Component | Scaling Strategy |
|---|---|
| Web application | Horizontal |
| API services | Horizontal |
| Database primary | Vertical |
| Database read capacity | Horizontal through replicas |
| Redis node | Vertical or clustered scaling |
| Background workers | Horizontal |

### 🖆 Hybrid Scaling Architecture

```mermaid
flowchart TD
    USERS[Users]
    LB[Load Balancer]
    APP1[Application Instance 1]
    APP2[Application Instance 2]
    APP3[Application Instance 3]
    DB[(Vertically Scaled Primary Database)]
    CACHE[(Shared Cache)]
    REPLICA1[(Read Replica 1)]
    REPLICA2[(Read Replica 2)]

    USERS --> LB
    LB --> APP1
    LB --> APP2
    LB --> APP3

    APP1 --> CACHE
    APP2 --> CACHE
    APP3 --> CACHE

    APP1 --> DB
    APP2 --> DB
    APP3 --> DB

    DB -. Replication .-> REPLICA1
    DB -. Replication .-> REPLICA2
```

### 🖆 Choosing the Right Strategy

Use vertical scaling when:

* The application is difficult to distribute.
* A workload benefits from a larger single node.
* The database requires additional local resources.
* Workload demand is moderate and predictable.
* Simplicity is a priority.

Use horizontal scaling when:

* Demand changes significantly.
* The application supports distributed execution.
* Availability across multiple instances is required.
* Workloads can be divided into independent tasks.
* Capacity needs to grow beyond a single instance.

Use a hybrid strategy when different application components have different scaling requirements.

# 🗁 Practical Labs

### 🖆 Lab: Resize a Linux Virtual Machine

Create a test Linux virtual machine.

Record:

* CPU count.
* Memory.
* Disk capacity.
* Network configuration.
* CPU utilization.
* Memory utilization.

Resize the instance to a larger supported configuration.

Verify the new resources using:

```bash
lscpu
free -h
lsblk
df -h
```

Document any downtime or restart requirements.

### 🖆 Lab: Analyze Database Resource Usage

Use a test database and monitor:

* CPU utilization.
* Memory utilization.
* Query latency.
* Disk IOPS.
* Active connections.

Identify the main bottleneck.

Determine whether vertical scaling, query optimization, or indexing would be the most appropriate improvement.

### 🖆 Lab: Compare Two Instance Types

Select two cloud instance configurations.

Compare:

* vCPU count.
* Memory.
* Network bandwidth.
* Storage performance.
* Pricing.
* Supported workloads.

Create a comparison report and explain which configuration is more suitable for your workload.

### 🖆 Lab: Storage Expansion

Using a test Linux virtual machine:

1. Attach a block storage volume.
2. Create a filesystem.
3. Mount the filesystem.
4. Increase the underlying volume size.
5. Expand the partition or logical volume if required.
6. Expand the filesystem.
7. Verify the new capacity.

Use `lsblk`, `df -h`, and filesystem-specific tools to validate the result.

### 🖆 Lab: Vertical vs Horizontal Scaling Experiment

Create a simple web application.

Run two experiments:

**Experiment A:**

Increase the CPU and memory of a single application instance.

**Experiment B:**

Run multiple smaller application instances behind a load balancer.

Compare:

* Throughput.
* Response time.
* Resource utilization.
* Availability.
* Operational complexity.
* Total cost.

Document the results.

# 🗁 Best Practices

* Measure resource utilization before resizing.
* Identify the actual performance bottleneck.
* Select instance types according to workload requirements.
* Separate storage capacity from storage performance decisions.
* Monitor application behavior after scaling.
* Verify operating system resource recognition.
* Prepare backups and rollback procedures.
* Schedule disruptive changes appropriately.
* Consider provider quotas and instance limits.
* Evaluate cost before upgrading.
* Use horizontal scaling when a single resource reaches practical limits.
* Combine vertical and horizontal scaling when appropriate.
* Avoid treating larger infrastructure as a substitute for application optimization.

# 🗁 Knowledge Check

### 🖆 Questions

1. What is vertical scaling?
2. What is the difference between scale up and scale down?
3. Which resources can be increased through vertical scaling?
4. Why is vertical scaling common for databases?
5. What is the difference between storage capacity and storage performance?
6. How does instance resizing work in cloud environments?
7. Why can vertical scaling require downtime?
8. What is a single point of failure?
9. Why can additional CPU resources fail to improve application performance?
10. What is the difference between vertical and horizontal scaling?
11. How can a workload combine both scaling approaches?
12. What should be checked before resizing a production instance?
13. Why is rollback planning important?
14. How can database memory improvements affect query performance?
15. When should an organization move from vertical to horizontal scaling?

### 🖆 Practical Assignment

Design a scaling strategy for a business application with the following components:

* Web application.
* Backend API.
* Relational database.
* Redis cache.
* Object storage.
* Background workers.

For each component, determine whether vertical scaling, horizontal scaling, or a hybrid strategy is most appropriate.

Provide:

* Resource requirements.
* Instance sizing.
* Scaling strategy.
* Performance metrics.
* Cost considerations.
* Downtime requirements.
* Failure handling.
* Backup and rollback plan.
* Mermaid architecture diagram.

# 🗁 Summary

Vertical scaling increases or decreases the capacity of an existing computing resource by changing its CPU, memory, storage, or other supported capabilities.

It is often straightforward to implement and particularly useful for databases, legacy applications, and workloads that benefit from larger individual instances.

However, vertical scaling is limited by available instance sizes, cost, possible downtime, and single-instance failure risks.

Combining vertical scaling with horizontal scaling allows cloud architects to choose the most suitable capacity strategy for each workload component.

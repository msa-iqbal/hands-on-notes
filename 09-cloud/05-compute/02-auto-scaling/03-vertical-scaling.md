# Vertical Scaling

Vertical scaling is the process of increasing or decreasing the computing resources assigned to an existing server or virtual machine.

Instead of adding more servers, vertical scaling changes the capacity of an individual machine.

For example, a virtual machine running with two virtual CPUs and 4 GB of RAM can be upgraded to eight virtual CPUs and 16 GB of RAM.

Vertical scaling is commonly called **scaling up** when resources are increased and **scaling down** when resources are reduced.

It is useful for workloads that benefit from larger individual machines, such as databases, memory-intensive applications, and legacy software that is difficult to distribute across multiple servers.

# 🗁 Learning Objectives

By the end of this document, you should be able to:

* Explain vertical scaling.
* Understand scale-up and scale-down operations.
* Identify resources that can be increased.
* Differentiate vertical and horizontal scaling.
* Understand VM resizing procedures.
* Identify downtime and compatibility considerations.
* Understand vertical scaling limitations.
* Evaluate workloads suitable for vertical scaling.
* Perform basic VM resizing operations.
* Apply vertical scaling best practices.

# 🗁 What Is Vertical Scaling?

Vertical scaling increases or decreases the resources of an existing computing instance.

Common resources include:

* CPU cores or vCPUs.
* RAM.
* Disk capacity.
* Disk performance.
* Network bandwidth.
* GPU capacity, where supported.

For example, an application server initially uses:

```text
CPU: 2 vCPUs
RAM: 4 GB
Storage: 50 GB
```

After vertical scaling:

```text
CPU: 8 vCPUs
RAM: 16 GB
Storage: 100 GB
```

The application continues running on the same logical VM, but the underlying resource capacity has changed.

```mermaid id="vscale01"
flowchart TD
    A["Existing Virtual Machine"] --> B["2 vCPUs / 4 GB RAM"]
    B --> C["Scale Up"]
    C --> D["8 vCPUs / 16 GB RAM"]
    D --> E["Higher Individual VM Capacity"]
```

The actual physical hardware may change behind the scenes when a cloud provider resizes a VM.

# 🗁 Scale Up

Scale-up operations increase the resources assigned to an existing VM.

Examples include:

* Changing from 2 vCPUs to 8 vCPUs.
* Increasing RAM from 4 GB to 32 GB.
* Upgrading from a general-purpose machine type to a memory-optimized type.
* Increasing disk performance.
* Attaching additional storage.

Scale-up is useful when an application has reached the resource limits of its current instance.

Typical situations include:

* Database workloads requiring more memory.
* Applications with high CPU utilization.
* Large in-memory caches.
* Resource-intensive reporting systems.
* Legacy applications that cannot easily be distributed.

# 🗁 Scale Down

Scale-down operations reduce the resources assigned to an existing VM.

Examples include:

* Reducing CPU capacity from 8 vCPUs to 4 vCPUs.
* Reducing memory from 32 GB to 16 GB.
* Moving to a less expensive machine family.
* Reducing oversized compute capacity after workload optimization.

Scale-down can reduce infrastructure costs when a VM has more resources than its workload requires.

However, reducing resources too aggressively may cause:

* Increased response time.
* CPU saturation.
* Memory pressure.
* Increased disk I/O contention.
* Application instability.

Scale-down decisions should be based on observed workload metrics rather than assumptions.

# 🗁 How Vertical Scaling Works

Vertical scaling generally follows a controlled resource modification process.

1. Monitor the existing VM.
2. Identify the resource bottleneck.
3. Select a larger or smaller machine configuration.
4. Check provider compatibility and restrictions.
5. Plan maintenance if downtime is required.
6. Back up important data.
7. Stop or deallocate the VM if necessary.
8. Apply the new machine configuration.
9. Start the VM.
10. Validate application functionality and performance.

```mermaid id="vscale02"
flowchart TD
    A["Monitor VM"] --> B["Identify Resource Bottleneck"]
    B --> C["Select New Machine Configuration"]
    C --> D["Check Compatibility"]
    D --> E{"Maintenance Required?"}
    E -->|Yes| F["Plan Downtime"]
    E -->|No| G["Apply Configuration"]
    F --> H["Stop or Deallocate VM"]
    H --> G
    G --> I["Start or Resume VM"]
    I --> J["Validate Performance"]
    J --> K["Monitor New Configuration"]
```

The exact procedure depends on the cloud provider, VM family, operating system, and resource being changed.

# 🗁 Vertical Scaling vs Horizontal Scaling

Vertical and horizontal scaling solve capacity problems using different approaches.

| Feature | Vertical Scaling | Horizontal Scaling |
|---|---|---|
| Approach | Increase resources of one instance | Add more instances |
| Common operations | Scale up and scale down | Scale out and scale in |
| Architecture | Usually centralized | Distributed |
| Application complexity | Often simpler | Often higher |
| Maximum capacity | Limited by available machine sizes | Depends on architecture and platform limits |
| Fault tolerance | A single VM can remain a failure point | Multiple instances can provide redundancy |
| Downtime | May be required | Often possible without stopping the entire application |
| Resource management | Modify existing instance | Manage multiple instances |
| Common workloads | Databases and legacy systems | Web applications and distributed services |

Both approaches can be used together.

For example, a web application may run across several application servers, while each database server uses a large memory-optimized machine.

# 🗁 Resources That Can Be Scaled Vertically

Vertical scaling can involve different hardware and cloud resource dimensions.

**CPU Scaling**

Increasing CPU capacity helps workloads that require more processing power.

Examples:

* Data processing.
* Video encoding.
* Scientific computing.
* Complex application logic.
* CPU-intensive database queries.

**Memory Scaling**

Increasing RAM helps workloads that need larger working memory.

Examples:

* In-memory databases.
* Large caches.
* Analytics workloads.
* Memory-intensive applications.
* Large application runtimes.

**Storage Capacity Scaling**

Increasing disk capacity provides more space for data, logs, and application files.

For example:

```text
Before: 50 GB
After: 200 GB
```

Disk capacity expansion and VM resizing are separate operations in many cloud platforms.

**Storage Performance Scaling**

Some cloud platforms allow administrators to increase disk performance through higher provisioned IOPS or throughput limits.

This is particularly important for databases and I/O-intensive applications.

**Network Capacity Scaling**

Changing the VM family or size may increase available network bandwidth or packet-processing capacity.

Actual network performance depends on provider limits, VM configuration, traffic patterns, and attached networking services.

# 🗁 Understanding VM Machine Types

Cloud providers offer different machine families and sizes.

These configurations determine available resources and performance characteristics.

Common machine categories include:

| Machine Category | Typical Workload |
|---|---|
| General-purpose | Web servers and application servers |
| Compute-optimized | CPU-intensive processing |
| Memory-optimized | Databases and in-memory workloads |
| Storage-optimized | High-throughput storage applications |
| GPU-accelerated | AI, machine learning, and graphics |
| High-performance computing | Scientific and engineering workloads |

Vertical scaling may involve changing from one machine family to another rather than simply increasing the number of CPUs.

A larger VM is not automatically better. The selected machine type should match the application's actual bottleneck.

# 🗁 Vertical Scaling in AWS

AWS EC2 supports vertical scaling by changing the instance type of an EC2 instance.

For many instance families, the instance must be stopped before its instance type can be modified.

The available instance types depend on:

* Instance architecture.
* Virtualization type.
* Root volume configuration.
* Network interface configuration.
* Availability zone.
* Instance family compatibility.

**Inspect an instance**

```bash
aws ec2 describe-instances \
  --instance-ids i-0123456789abcdef0
```

**Stop the instance**

```bash
aws ec2 stop-instances \
  --instance-ids i-0123456789abcdef0
```

**Change the instance type**

```bash
aws ec2 modify-instance-attribute \
  --instance-id i-0123456789abcdef0 \
  --instance-type "{\"Value\":\"t3.medium\"}"
```

**Start the instance**

```bash
aws ec2 start-instances \
  --instance-ids i-0123456789abcdef0
```

**Verify the instance configuration**

```bash
aws ec2 describe-instances \
  --instance-ids i-0123456789abcdef0 \
  --query "Reservations[].Instances[].{State:State.Name,Type:InstanceType}"
```

The example instance identifier is a placeholder. Choose an instance type supported by the instance's configuration and availability zone.

Stopping an EC2 instance releases its compute allocation, but attached EBS volumes normally remain and continue generating storage charges.

# 🗁 Vertical Scaling in Azure

Azure Virtual Machines support resizing by changing the VM size.

The available sizes depend on:

* Azure region.
* VM generation.
* Availability zone.
* Current hardware cluster.
* VM configuration.
* Regional capacity.

Some resize operations can be performed while a VM is running. Others require stopping and deallocating the VM.

**Inspect VM information**

```bash
az vm show \
  --resource-group my-resource-group \
  --name my-vm \
  --show-details
```

**Deallocate the VM**

```bash
az vm deallocate \
  --resource-group my-resource-group \
  --name my-vm
```

**Resize the VM**

```bash
az vm resize \
  --resource-group my-resource-group \
  --name my-vm \
  --size Standard_D4s_v5
```

**Start the VM**

```bash
az vm start \
  --resource-group my-resource-group \
  --name my-vm
```

**Verify the VM size**

```bash
az vm show \
  --resource-group my-resource-group \
  --name my-vm \
  --query hardwareProfile.vmSize
```

The example size is illustrative. Confirm that the selected size is available in the VM's region and compatible with its configuration.

# 🗁 Vertical Scaling in Google Cloud

Google Compute Engine supports vertical scaling by changing the machine type of an instance.

Many machine-type changes require the VM to be stopped first.

Some machine families and configuration changes have additional compatibility requirements.

**Inspect the VM**

```bash
gcloud compute instances describe my-vm \
  --zone=us-central1-a
```

**Stop the VM**

```bash
gcloud compute instances stop my-vm \
  --zone=us-central1-a
```

**Change the machine type**

```bash
gcloud compute instances set-machine-type my-vm \
  --machine-type=e2-standard-4 \
  --zone=us-central1-a
```

**Start the VM**

```bash
gcloud compute instances start my-vm \
  --zone=us-central1-a
```

**Verify the machine type**

```bash
gcloud compute instances describe my-vm \
  --zone=us-central1-a \
  --format="get(machineType)"
```

The example machine type is illustrative. Check zone availability, architecture compatibility, and VM configuration before changing the machine type.

# 🗁 Online and Offline Resizing

Some infrastructure platforms support certain resource modifications without stopping a VM.

Other changes require the VM to be powered off.

**Online Resizing**

A resource change is applied while the VM remains running.

Depending on the platform, this may be supported for:

* Some memory modifications.
* Some CPU modifications.
* Certain storage capacity expansions.
* Some storage performance changes.

The available operations depend on the hypervisor, guest operating system, and cloud provider.

**Offline Resizing**

The VM must be stopped or deallocated before the configuration is modified.

Typical examples include:

* Changing many VM machine types.
* Moving between incompatible machine families.
* Applying changes that require a different hardware allocation.

```mermaid id="vscale03"
flowchart TD
    A["Resize Request"] --> B{"Supported Online?"}
    B -->|Yes| C["Apply Online Change"]
    B -->|No| D["Schedule Maintenance"]
    D --> E["Stop or Deallocate VM"]
    E --> F["Modify VM Configuration"]
    F --> G["Start VM"]
    C --> H["Validate New Resources"]
    G --> H
```

Always confirm the provider's exact requirements before scheduling a maintenance operation.

# 🗁 CPU and Memory Resizing Inside Linux

Linux provides commands to inspect the resources visible to the operating system.

**Check CPU information**

```bash
lscpu
```

**Check memory**

```bash
free -h
```

**Check CPU usage**

```bash
top
```

**Check memory usage**

```bash
vmstat 1 5
```

**Inspect block devices**

```bash
lsblk
```

**Check filesystem capacity**

```bash
df -h
```

After a VM resize, these commands help verify whether the operating system recognizes the updated resources.

Some online CPU or memory changes may require additional guest operating system configuration before all newly assigned capacity becomes usable.

# 🗁 Disk Expansion and Vertical Scaling

Increasing a VM's disk capacity is related to vertical resource management, but it is not always the same operation as changing its machine type.

For example, expanding a disk from 50 GB to 200 GB may require:

1. Increasing the cloud disk size.
2. Rescanning or recognizing the expanded device.
3. Expanding the partition if required.
4. Expanding the filesystem.

On a Linux system using a suitable ext4 filesystem, an example workflow may look like this:

Inspect the disk:

```bash
lsblk
```

Inspect filesystem usage:

```bash
df -h
```

If the partition is `/dev/sda1`, and the underlying disk has already been expanded, a typical partition expansion command is:

```bash
sudo growpart /dev/sda 1
```

For an ext4 filesystem:

```bash
sudo resize2fs /dev/sda1
```

For an XFS filesystem mounted at `/`:

```bash
sudo xfs_growfs /
```

The actual device names, partition layout, filesystem type, and partitioning scheme must be verified before running these commands.

# 🗁 Performance Monitoring Before Resizing

Vertical scaling should be based on measurable resource constraints.

Monitoring helps determine whether the workload actually needs additional resources.

Important indicators include:

| Metric | Possible Interpretation |
|---|---|
| Sustained high CPU utilization | CPU capacity may be insufficient |
| Low available memory | Memory pressure may exist |
| High swap activity | Memory pressure may be affecting performance |
| High disk latency | Storage performance may be insufficient |
| High disk IOPS utilization | Storage limits may be reached |
| Network throughput saturation | Network capacity may be insufficient |
| High application response time | May indicate a resource or application bottleneck |

A single metric should not automatically determine a resize decision.

For example, high CPU utilization may result from inefficient application code rather than insufficient VM capacity.

# 🗁 Vertical Scaling and Database Workloads

Databases are common candidates for vertical scaling because they can benefit from larger individual machines.

Increasing RAM may improve database performance by allowing more frequently accessed data to remain in memory.

Increasing CPU capacity may help with:

* Complex queries.
* Concurrent transactions.
* Data transformations.
* Index operations.
* Background maintenance tasks.

Increasing storage performance may help with:

* Transaction logs.
* Random reads and writes.
* Database checkpoints.
* Large data imports.
* Write-intensive workloads.

However, a larger database VM does not automatically solve every performance issue.

Database optimization should also consider:

* Query execution plans.
* Index design.
* Connection pooling.
* Lock contention.
* Transaction duration.
* Cache efficiency.
* Storage latency.
* Database configuration.

# 🗁 Vertical Scaling Limitations

Vertical scaling has several important limitations.

**Hardware Limits**

Every machine family has maximum supported CPU, memory, storage, and network capabilities.

**Potential Downtime**

Some resize operations require stopping or deallocating the VM.

**Single-Instance Dependency**

Increasing the resources of one VM does not remove the possibility of that VM becoming a single point of failure.

**Cost Growth**

Larger machine configurations can increase infrastructure expenditure significantly.

**Resource Imbalance**

Increasing CPU without addressing memory or storage limitations may not improve application performance.

**Scaling Ceiling**

Eventually, the largest available machine type may still be insufficient.

**Application Constraints**

Some workloads cannot use additional CPU cores or memory efficiently because of software architecture limitations.

# 🗁 Advantages of Vertical Scaling

* Simple capacity management.
* Often requires fewer architectural changes.
* Suitable for applications designed around a single large server.
* Can improve performance for CPU-intensive workloads.
* Can improve performance for memory-intensive workloads.
* Useful for databases and legacy applications.
* Does not inherently require distributing application state across multiple servers.
* May reduce the operational complexity of managing multiple application instances.

# 🗁 Disadvantages of Vertical Scaling

* Limited by available machine sizes.
* May require downtime.
* Can create dependence on a single VM.
* Larger configurations can become expensive.
* Does not automatically provide redundancy.
* May require application or operating system adjustments.
* Can lead to resource overprovisioning.
* Does not necessarily solve software bottlenecks.

# 🗁 Vertical Scaling and Cost Optimization

Vertical scaling can be used to optimize cloud expenditure in both directions.

**Scaling Up**

A larger VM may increase cost but reduce processing time or eliminate performance bottlenecks.

**Scaling Down**

A smaller VM may reduce cost if the current configuration is oversized.

For example:

| Configuration | vCPUs | RAM |
|---|---:|---:|
| Small | 2 | 4 GB |
| Medium | 4 | 8 GB |
| Large | 8 | 16 GB |
| Extra Large | 16 | 32 GB |

The appropriate configuration depends on workload behavior rather than machine size alone.

Cost evaluation should include:

* Compute pricing.
* Storage pricing.
* Network traffic.
* Licensing.
* Reserved capacity or commitment discounts.
* Performance requirements.
* Downtime costs.

# 🗁 When to Use Vertical Scaling

Vertical scaling is particularly useful when:

* An application runs on a single large server.
* A database needs additional memory.
* A workload is difficult to distribute.
* Software licensing favors larger individual machines.
* The current instance is reaching CPU or memory limits.
* A short-term capacity increase is required.
* Application architecture is not yet ready for horizontal scaling.

# 🗁 When to Avoid Vertical Scaling

Vertical scaling may not be appropriate when:

* The workload exceeds the largest available instance.
* High availability requires multiple independent instances.
* Demand changes rapidly and unpredictably.
* The application is designed for distributed execution.
* Larger machine configurations are prohibitively expensive.
* Scaling requires frequent maintenance downtime.
* The application cannot efficiently use additional resources.

# 🗁 Combining Vertical and Horizontal Scaling

Real-world cloud architectures often combine both approaches.

For example, a web application might use multiple application servers, with each server having sufficient CPU and memory for its workload.

```mermaid id="vscale04"
flowchart TD
    A["Users"] --> B["Load Balancer"]
    B --> C["Application VM 1"]
    B --> D["Application VM 2"]
    B --> E["Application VM 3"]

    C --> F["Database VM"]
    D --> F
    E --> F

    F --> G["Vertical Scaling"]
    C --> H["Horizontal Scaling"]
    D --> H
    E --> H
```

In this architecture:

* Application capacity is increased horizontally.
* Database capacity is increased vertically.
* Shared services support communication between components.

This hybrid approach can balance flexibility, performance, and operational complexity.

# 🗁 Common Vertical Scaling Problems

| Problem | Possible Cause | Troubleshooting |
|---|---|---|
| Resize operation fails | Unsupported machine configuration | Check provider compatibility |
| New size unavailable | Regional or zonal capacity limitation | Select another supported size or zone |
| VM does not start after resizing | Boot or hardware compatibility issue | Inspect boot diagnostics |
| Application performance does not improve | Bottleneck is elsewhere | Profile application and storage |
| Operating system does not detect new RAM | Guest OS or configuration limitation | Inspect memory and virtualization configuration |
| Disk expansion does not increase filesystem capacity | Partition or filesystem not expanded | Inspect with `lsblk` and `df -h` |
| Unexpected cost increase | Oversized machine selected | Review utilization and pricing |
| VM becomes unavailable during resizing | Maintenance operation required | Plan downtime and recovery |
| Network performance remains unchanged | VM family or network limit not improved | Review instance networking specifications |

# 🗁 Vertical Scaling Best Practices

* Monitor workloads before changing VM sizes.
* Identify the actual resource bottleneck.
* Select machine types according to workload requirements.
* Verify regional and zonal availability.
* Check provider-specific resize restrictions.
* Back up important data before maintenance.
* Schedule downtime when required.
* Verify operating system resource detection after resizing.
* Measure application performance before and after changes.
* Avoid unnecessary overprovisioning.
* Review cloud costs after scaling.
* Maintain a rollback plan.
* Use infrastructure as code to document configuration changes.
* Combine vertical scaling with horizontal scaling where appropriate.
* Test high availability separately from capacity improvements.

# 🗁 Practical Lab: Resize a Google Compute Engine VM

This lab demonstrates vertical scaling by changing the machine type of a Google Compute Engine VM.

**Requirements**

* A Google Cloud project.
* Google Cloud CLI installed and authenticated.
* Compute Engine API enabled.
* Permission to create and modify Compute Engine instances.
* Appropriate billing configuration.

**Step 1: Configure the project**

```bash
gcloud config set project PROJECT_ID
```

**Step 2: Configure the zone**

```bash
gcloud config set compute/zone us-central1-a
```

**Step 3: Create a small VM**

```bash
gcloud compute instances create vertical-lab \
  --zone=us-central1-a \
  --machine-type=e2-micro \
  --image-family=debian-12 \
  --image-project=debian-cloud \
  --boot-disk-size=10GB
```

**Step 4: Inspect the initial machine type**

```bash
gcloud compute instances describe vertical-lab \
  --zone=us-central1-a \
  --format="get(machineType)"
```

**Step 5: Connect to the VM**

```bash
gcloud compute ssh vertical-lab \
  --zone=us-central1-a
```

**Step 6: Inspect the initial resources**

Inside the VM:

```bash
lscpu
```

```bash
free -h
```

```bash
df -h
```

**Step 7: Exit the VM**

```bash
exit
```

**Step 8: Stop the VM**

```bash
gcloud compute instances stop vertical-lab \
  --zone=us-central1-a
```

**Step 9: Change the machine type**

```bash
gcloud compute instances set-machine-type vertical-lab \
  --machine-type=e2-standard-2 \
  --zone=us-central1-a
```

**Step 10: Start the VM**

```bash
gcloud compute instances start vertical-lab \
  --zone=us-central1-a
```

**Step 11: Verify the new machine type**

```bash
gcloud compute instances describe vertical-lab \
  --zone=us-central1-a \
  --format="get(machineType)"
```

**Step 12: Inspect the updated resources**

```bash
gcloud compute ssh vertical-lab \
  --zone=us-central1-a
```

Inside the VM:

```bash
lscpu
```

```bash
free -h
```

Compare the results with the initial configuration.

**Step 13: Clean up the VM**

```bash
gcloud compute instances delete vertical-lab \
  --zone=us-central1-a
```

Confirm deletion when prompted.

**Lab Outcome**

You have created a VM, inspected its resources, changed its machine type, verified the updated CPU and memory configuration, and removed the lab infrastructure.

# 🗁 Knowledge Check

1. What is vertical scaling?
2. What is the difference between scale-up and scale-down?
3. Which resources can be increased through vertical scaling?
4. How does vertical scaling differ from horizontal scaling?
5. Why are databases often suitable candidates for vertical scaling?
6. What is a machine type?
7. Why might changing a VM's machine type require downtime?
8. What is the difference between online and offline resizing?
9. How can Linux administrators inspect CPU and memory resources?
10. Why is disk expansion a separate operation from machine-type resizing?
11. What is the purpose of `lsblk`?
12. How can an administrator verify a VM's new machine type?
13. Why should workload metrics be reviewed before resizing?
14. What is the relationship between CPU utilization and application performance?
15. Why does increasing CPU not always solve a performance problem?
16. What are the hardware limits of vertical scaling?
17. Why can vertical scaling create a single point of failure?
18. How does vertical scaling affect cloud costs?
19. When is horizontal scaling more appropriate?
20. How can vertical and horizontal scaling be combined?
21. Why should a rollback plan exist before resizing a production VM?
22. What should be checked after a VM has been resized?

# 🗁 Official Documentation

* [AWS EC2 Instance Types](https://docs.aws.amazon.com/ec2/latest/instancetypes/instance-types.html)
* [AWS Modify Instance Attributes](https://docs.aws.amazon.com/AWSEC2/latest/APIReference/API_ModifyInstanceAttribute.html)
* [Azure VM Sizes](https://learn.microsoft.com/azure/virtual-machines/sizes/overview)
* [Azure Resize Virtual Machines](https://learn.microsoft.com/azure/virtual-machines/resize-vm)
* [Google Cloud Machine Families](https://cloud.google.com/compute/docs/machine-resource)
* [Google Cloud Change Machine Type](https://cloud.google.com/compute/docs/instances/changing-machine-type-of-stopped-instance)
* [Google Cloud Persistent Disk Performance](https://cloud.google.com/compute/docs/disks/performance)
* [Linux `lscpu` Manual](https://man7.org/linux/man-pages/man1/lscpu.1.html)
* [Linux `free` Manual](https://man7.org/linux/man-pages/man1/free.1.html)

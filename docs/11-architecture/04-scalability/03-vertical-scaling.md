# Vertical Scaling

Vertical scaling is the process of increasing the computing capacity of an existing server or machine by upgrading its hardware or allocating more resources.

It is also known as **scaling up**.

Instead of adding more application instances, vertical scaling makes an individual instance more powerful by increasing resources such as:

* CPU cores.
* RAM.
* Storage capacity.
* Storage performance.
* Network bandwidth.

Vertical scaling is commonly used for databases, application servers, legacy systems, and workloads that benefit from larger individual machines.

# 🗁 Understanding Vertical Scaling

Consider an application running on a server with:

* 2 CPU cores.
* 4 GB RAM.
* 100 GB storage.

As the workload increases, the server may not have sufficient resources to process requests efficiently.

Vertical scaling addresses this by upgrading the existing server.

**Before vertical scaling:**

```text
Application Server

CPU:       2 Cores
Memory:    4 GB RAM
Storage:   100 GB
```

**After vertical scaling:**

```text
Application Server

CPU:       16 Cores
Memory:    64 GB RAM
Storage:   1 TB
```

The application continues running on one server, but that server has significantly more computing capacity.

# 🗁 Scaling Up and Scaling Down

Vertical scaling has two primary operations.

**Scale up**

Increase the resources allocated to an existing machine.

Examples:

* Upgrade from 4 CPU cores to 8 CPU cores.
* Increase RAM from 8 GB to 32 GB.
* Replace HDD storage with NVMe SSD.
* Increase network bandwidth.

**Scale down**

Reduce the resources allocated to a machine when the workload no longer requires its current capacity.

For example:

```text
Before:
  16 CPU Cores
  64 GB RAM

Scale Down:
  Reduce CPU and Memory

After:
  8 CPU Cores
  32 GB RAM
```

Scaling down can reduce infrastructure costs, particularly in cloud environments where resource allocation can be adjusted.

# 🗁 Vertical Scaling Architecture

A vertically scaled system typically uses one primary machine with increased resources.

```mermaid
flowchart TD
    A[Clients] --> B[Application Server]
    B --> C[Database Server]

    B --> D[CPU and Memory]
    C --> E[Storage and Memory]
```

The application may still communicate with separate services, but the individual machines receive more resources instead of adding more instances of the same role.

# 🗁 CPU Scaling

CPU scaling increases the processing capacity available to a server.

It can involve:

* Increasing the number of CPU cores.
* Upgrading to a faster processor.
* Using a processor with better single-thread performance.
* Allocating more virtual CPUs in a cloud instance.

CPU upgrades can improve workloads involving:

* Complex calculations.
* Data processing.
* Compression and decompression.
* Encryption.
* Application request processing.
* Database query execution.

However, adding CPU cores does not guarantee proportional performance improvements.

Some workloads are limited by sequential execution, memory access, locking, or I/O operations.

# 🗁 Memory Scaling

Memory scaling increases the amount of RAM available to a machine.

Additional memory can help applications:

* Maintain larger working sets.
* Cache frequently accessed data.
* Reduce disk swapping.
* Handle more concurrent connections.
* Process larger datasets.
* Improve database buffer capacity.

For example:

```text
Before:

RAM: 8 GB
Application Working Set: 6 GB
Available Memory: 2 GB

After:

RAM: 32 GB
Application Working Set: 6 GB
Available Memory: 26 GB
```

The additional memory provides room for growth and reduces memory pressure.

However, memory upgrades will not solve problems caused by inefficient queries, memory leaks, or excessive object allocation.

# 🗁 Storage Scaling

Storage scaling improves storage capacity, throughput, or latency.

Common approaches include:

* Increasing disk capacity.
* Moving from HDD to SSD.
* Moving from SATA SSD to NVMe SSD.
* Increasing provisioned IOPS.
* Increasing storage throughput.
* Using faster storage controllers.

Storage performance is particularly important for databases and applications that perform frequent disk operations.

| Storage Type | General Characteristics |
|---|---|
| HDD | Mechanical storage with higher access latency |
| SATA SSD | Faster random access than HDD |
| NVMe SSD | High-performance flash storage using NVMe |
| Network Storage | Storage accessed over a network |

The appropriate storage upgrade depends on the workload's I/O pattern, latency requirements, and capacity needs.

# 🗁 Network Scaling

Network scaling increases the network capacity available to a server.

It may involve:

* Increasing network interface speed.
* Allocating more network bandwidth.
* Upgrading network infrastructure.
* Improving network virtualization settings.
* Increasing cloud network throughput limits.

Network scaling is useful when applications transfer large amounts of data or serve many concurrent connections.

However, network performance also depends on latency, packet loss, routing, and the capacity of connected systems.

# 🗁 Database Vertical Scaling

Databases frequently benefit from vertical scaling because many database workloads require substantial CPU, memory, and storage performance.

A database server can be upgraded to provide:

* More CPU cores for query execution.
* More RAM for database caches and working memory.
* Faster storage for transaction logs and data files.
* Higher storage IOPS.
* Greater network throughput.

Example:

```mermaid
flowchart TD
    A[Application] --> B[Database Server]

    B --> C[CPU]
    B --> D[Memory]
    B --> E[Storage]

    C --> F[Query Processing]
    D --> G[Buffer Cache]
    E --> H[Data and Transaction Logs]
```

Vertical scaling can improve database performance without immediately introducing distributed database complexity.

However, a single database server still has a maximum capacity and may remain a critical availability dependency.

# 🗁 Virtual Machine Vertical Scaling

Cloud providers and virtualization platforms allow administrators to change the resources allocated to virtual machines.

For example, a virtual machine might be upgraded from:

```text
Instance Type: Small

vCPU: 2
RAM: 4 GB
```

To:

```text
Instance Type: Large

vCPU: 8
RAM: 32 GB
```

Depending on the platform and instance type, changing the machine size may require:

* Stopping the virtual machine.
* Changing the instance configuration.
* Restarting the machine.
* Verifying application services.
* Monitoring the upgraded workload.

Some platforms support certain resource changes without a full shutdown, but availability depends on the infrastructure and configuration.

# 🗁 Vertical Scaling in Cloud Platforms

Cloud platforms provide configurable virtual machine and database sizes.

Examples include:

| Platform | Vertical Scaling Capability |
|---|---|
| AWS | EC2 instance type changes |
| Google Cloud | Machine type changes |
| Microsoft Azure | VM resizing |
| DigitalOcean | Droplet resizing |
| Managed Databases | Instance class or compute tier upgrades |

Cloud vertical scaling allows organizations to adjust resources without purchasing and physically installing new hardware.

The actual procedure and downtime requirements vary by service.

# 🗁 Capacity Planning

Capacity planning determines whether an existing machine has sufficient resources for current and expected workloads.

Important metrics include:

| Metric | What It Indicates |
|---|---|
| CPU Utilization | Processor usage |
| Memory Utilization | RAM consumption |
| Disk Utilization | Storage capacity usage |
| Disk IOPS | Input/output operations per second |
| Disk Latency | Time required for storage operations |
| Network Throughput | Data transfer rate |
| Request Latency | Application response time |
| Connection Count | Active client or database connections |

Example:

```text
Current Server Capacity:

CPU:       8 Cores
RAM:       32 GB
Storage:   500 GB

Observed Usage:

CPU:       90%
RAM:       85%
Storage:   70%

Potential Action:

Evaluate CPU and memory upgrades.
Investigate workload bottlenecks before resizing.
```

A high utilization metric alone does not prove that vertical scaling is necessary. Performance measurements should be evaluated alongside application latency, throughput, and saturation.

# 🗁 Vertical Scaling and Performance Bottlenecks

Vertical scaling is most effective when the workload is constrained by resources that can be increased on the existing machine.

For example:

**CPU-bound workload**

Additional processing capacity may improve throughput.

**Memory-bound workload**

Additional RAM may reduce memory pressure and swapping.

**Storage-bound workload**

Faster storage may reduce disk I/O latency.

**Network-bound workload**

Higher network capacity may improve data transfer performance.

However, upgrading hardware will not necessarily solve:

* Inefficient algorithms.
* Poor database queries.
* Network latency caused by distant services.
* Application-level locking.
* External API limitations.
* Incorrect caching strategies.

Identify the actual bottleneck before selecting an upgrade.

# 🗁 Advantages of Vertical Scaling

**Simple architecture**

The application can continue operating on a single machine without introducing additional application instances.

**Simpler state management**

Local application state and storage can remain on the same machine when appropriate.

**Reduced distributed coordination**

A single instance may require less coordination between application nodes.

**Improved resource capacity**

Upgrading CPU, memory, or storage can improve performance for resource-constrained workloads.

**Database compatibility**

Many relational databases can benefit significantly from larger individual machines.

**Operational simplicity**

Managing one larger instance may be easier than managing many distributed instances.

# 🗁 Disadvantages of Vertical Scaling

**Hardware limitations**

Every machine has physical or virtual resource limits.

**Potential downtime**

Some upgrades require machine restarts or service interruptions.

**Increasing cost**

Larger machines can become significantly more expensive.

**Single-machine dependency**

If the machine fails, the application or database running on it may become unavailable unless redundancy exists elsewhere.

**Diminishing returns**

Adding more resources may produce progressively smaller performance improvements.

**Limited growth**

Eventually, the machine reaches its maximum supported capacity.

**Hardware dependency**

On-premises upgrades may require physical hardware procurement, installation, and maintenance.

# 🗁 Vertical Scaling vs Horizontal Scaling

Vertical and horizontal scaling solve capacity problems using different approaches.

| Comparison | Vertical Scaling | Horizontal Scaling |
|---|---|---|
| Common term | Scale up/down | Scale out/in |
| Method | Upgrade existing machine | Add or remove instances |
| Resource growth | Within one machine | Across multiple machines |
| Architecture | Usually simpler | Usually more distributed |
| Maximum capacity | Limited by machine size | Can grow across machines |
| State management | Often simpler | Requires distributed-state considerations |
| Fault tolerance | Does not inherently add redundancy | Can provide instance-level redundancy |
| Cost model | Larger machine costs | Multiple instance costs |
| Typical use | Databases, legacy systems | Web servers, workers, distributed services |

Both approaches can be combined.

For example, an application may use several moderately sized application servers while running a vertically scaled database server.

# 🗁 Hybrid Scaling

Hybrid scaling combines vertical and horizontal scaling.

An organization can increase the resources of existing instances while also adding more instances.

Example:

```mermaid
flowchart TD
    A[Clients] --> B[Load Balancer]

    B --> C[Application Server 1]
    B --> D[Application Server 2]
    B --> E[Application Server 3]

    C --> F[Database Server]
    D --> F
    E --> F

    F --> G[High CPU and Memory Capacity]
```

In this architecture:

* Multiple application servers provide horizontal scaling.
* A larger database server provides vertical scaling.
* The load balancer distributes incoming traffic.
* The database handles shared persistent data.

Hybrid scaling is common because different components have different resource requirements and scaling characteristics.

# 🗁 Practical Example: Upgrading a PostgreSQL Server

Suppose a PostgreSQL database runs on a virtual machine with:

```text
CPU:       4 vCPU
RAM:       8 GB
Storage:   200 GB SSD
```

As the database workload grows, monitoring shows:

* High CPU utilization during reporting operations.
* Memory pressure.
* Increasing query execution time.
* Significant disk activity.

A possible vertical scaling plan is:

```text
Previous Configuration:

CPU:       4 vCPU
RAM:       8 GB
Storage:   200 GB SSD

Upgraded Configuration:

CPU:       16 vCPU
RAM:       64 GB
Storage:   1 TB NVMe SSD
```

After the upgrade:

1. Verify PostgreSQL compatibility and configuration.
2. Confirm sufficient storage capacity.
3. Review memory-related PostgreSQL settings.
4. Verify connection limits.
5. Run representative database queries.
6. Compare query execution plans and latency.
7. Monitor resource utilization.
8. Confirm backup and recovery procedures.

The upgrade should be evaluated using actual workload measurements rather than assuming that more resources will automatically improve every query.

# 🗁 Best Practices

* Monitor resource utilization continuously.
* Identify the actual performance bottleneck.
* Upgrade only the resources that need additional capacity.
* Maintain sufficient capacity headroom.
* Test performance after every major upgrade.
* Review database memory and connection settings.
* Plan maintenance windows where downtime is required.
* Maintain reliable backups before infrastructure changes.
* Evaluate the cost of larger instances.
* Establish a future migration strategy when machine limits approach.
* Consider hybrid scaling for systems with different workload characteristics.

# 🗁 Vertical Scaling Checklist

* [ ] CPU usage and processor requirements have been evaluated.
* [ ] Memory pressure has been measured.
* [ ] Storage capacity and performance have been reviewed.
* [ ] Network throughput has been evaluated.
* [ ] Application bottlenecks have been identified.
* [ ] The target machine size has sufficient headroom.
* [ ] Upgrade compatibility has been verified.
* [ ] Backup and recovery procedures are available.
* [ ] Downtime requirements have been considered.
* [ ] Performance tests have been prepared.
* [ ] Infrastructure costs have been evaluated.
* [ ] A future scaling strategy has been documented.

# 🗁 Summary

Vertical scaling increases the capacity of an existing machine by allocating more CPU, memory, storage, or network resources.

It is often an effective approach for databases, legacy applications, and workloads that benefit from larger individual machines.

Its primary advantages are architectural simplicity and reduced distributed coordination. Its limitations include machine capacity ceilings, potential downtime, increasing costs, and the absence of inherent redundancy.

Vertical scaling can be combined with horizontal scaling to build systems that balance performance, availability, complexity, and cost.

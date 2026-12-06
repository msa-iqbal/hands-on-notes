# Virtual Machine Instance Types

Virtual machine instance types define the hardware resources and performance characteristics allocated to a cloud virtual machine.

When creating a VM, selecting an appropriate instance type determines its available virtual CPUs, memory, networking capabilities, storage performance, and sometimes specialized hardware such as GPUs.

Cloud providers offer multiple instance families to support different workloads. A general-purpose web server, memory-intensive database, high-performance computing workload, and machine learning application do not necessarily require the same hardware configuration.

Understanding instance types helps engineers select suitable compute resources, improve application performance, and control infrastructure costs.

# 🗁 Learning Objectives

By the end of this document, you should be able to:

* Explain cloud VM instance types.
* Understand instance families and their purposes.
* Differentiate general-purpose, compute-optimized, and memory-optimized instances.
* Understand storage-optimized and accelerator-optimized instances.
* Compare CPU, memory, networking, and storage characteristics.
* Understand CPU architecture and processor options.
* Select instance types for different workloads.
* Understand burstable and specialized instances.
* Apply practical instance-selection strategies.

# 🗁 What Is a VM Instance Type?

An instance type is a predefined configuration of virtual hardware that determines the resources available to a VM.

Typical characteristics include:

* Number of virtual CPUs (vCPUs).
* Amount of RAM.
* CPU architecture.
* Processor generation.
* Network bandwidth capabilities.
* Storage bandwidth and IOPS capabilities.
* GPU or accelerator availability.
* Maximum network interfaces.
* Supported disk and virtualization features.

For example, a cloud provider might offer an instance with:

| Resource | Example Configuration |
|---|---|
| vCPUs | 4 |
| Memory | 16 GiB |
| CPU architecture | x86-64 |
| Network | Up to a provider-defined bandwidth |
| Boot storage | Network-attached disk |
| Accelerator | None |

The actual configuration depends on the selected provider, instance family, size, and region.

# 🗁 Instance Type vs Instance Size

These terms describe related but different concepts.

**Instance type**

Identifies a particular virtual hardware configuration or configuration family.

**Instance family**

Groups configurations according to their intended workload characteristics.

**Instance size**

Specifies the resource capacity within a family.

For example, a hypothetical family might offer:

```text
general.small
general.medium
general.large
general.xlarge
```

Each size provides a different combination of CPU and memory resources.

Cloud providers use their own naming conventions. A size label does not guarantee identical hardware resources across providers.

# 🗁 Instance Families

Cloud providers organize VM configurations into instance families.

Common families include:

| Instance Family | Primary Optimization | Typical Workloads |
|---|---|---|
| General-purpose | Balanced CPU and memory | Web applications and APIs |
| Compute-optimized | High CPU capacity | CPU-intensive applications |
| Memory-optimized | High RAM capacity | Databases and caching |
| Storage-optimized | High storage throughput and IOPS | Data-intensive workloads |
| GPU-optimized | GPU acceleration | AI, ML, and rendering |
| High-performance computing | High-performance CPU, network, or accelerator resources | Scientific computing |
| Burstable | Short-term CPU performance bursts | Low or variable CPU utilization |

The exact families and available configurations vary by cloud provider.

# 🗁 General-Purpose Instances

General-purpose instances provide a balanced combination of CPU, memory, and networking resources.

They are suitable for workloads that do not have an extreme requirement for one particular resource.

Typical use cases include:

* Web servers.
* REST APIs.
* Development environments.
* Application servers.
* Small and medium databases.
* Internal business applications.
* Testing environments.

Example workload:

```mermaid
flowchart TD
    A["Incoming Requests"] --> B["Web Application"]
    B --> C["Application Processing"]
    C --> D["Database Queries"]
    D --> E["Response"]
```

A general-purpose instance is a reasonable starting point when an application's resource profile is not yet known.

It can later be resized or replaced based on monitoring data.

# 🗁 Compute-Optimized Instances

Compute-optimized instances provide relatively high CPU capacity compared with their memory allocation.

They are designed for workloads where processing power is the primary performance constraint.

Typical use cases include:

* Batch processing.
* Video encoding.
* High-performance web servers.
* Scientific calculations.
* Data processing.
* Gaming servers.
* CPU-intensive application services.
* Financial simulations.

Characteristics may include:

* High-performance processor generations.
* Strong CPU throughput.
* High vCPU counts.
* Optimized CPU-to-memory ratios.
* High network performance in selected configurations.

Compute optimization does not automatically improve every application. Workloads must be capable of using the available CPU resources.

# 🗁 Memory-Optimized Instances

Memory-optimized instances provide relatively large amounts of RAM compared with their CPU allocation.

They are useful when applications require large working sets to remain in memory.

Typical use cases include:

* In-memory databases.
* Redis caching.
* Large relational databases.
* Real-time analytics.
* Memory-intensive application servers.
* Large enterprise software systems.
* Data processing engines.

Example architecture:

```mermaid
flowchart TD
    A["Application Requests"] --> B["Memory-Optimized VM"]
    B --> C["In-Memory Cache"]
    B --> D["Database Engine"]
    C --> E["Fast Data Access"]
    D --> F["Query Processing"]
```

Memory-optimized instances can reduce disk access when an application can keep frequently accessed data in RAM.

However, sufficient memory alone does not guarantee database performance. CPU, storage latency, IOPS, and application configuration also matter.

# 🗁 Storage-Optimized Instances

Storage-optimized instances are designed for workloads requiring high storage performance or substantial local storage capacity.

Depending on the provider and family, they may offer:

* High local storage throughput.
* High IOPS.
* Low storage latency.
* NVMe-based local storage.
* High-performance storage interfaces.

Typical use cases include:

* Large-scale data processing.
* Search and indexing systems.
* Data warehousing.
* Distributed storage systems.
* High-throughput analytics.
* Workloads requiring intensive temporary storage.

Some storage-optimized configurations use local instance storage.

Local instance storage may be ephemeral: its contents can be lost when an instance stops, terminates, or experiences certain infrastructure events.

Applications must not treat ephemeral storage as a substitute for durable persistent storage.

# 🗁 GPU-Optimized Instances

GPU-optimized instances provide access to graphics processing units (GPUs) or other specialized accelerators.

GPUs can execute many parallel operations efficiently, making them useful for workloads that benefit from parallel computation.

Typical use cases include:

* Machine learning training.
* Deep learning inference.
* Scientific simulations.
* 3D rendering.
* Video processing.
* Computer vision.
* Large-scale matrix calculations.

GPU workloads may require specialized software such as:

* CUDA.
* cuDNN.
* GPU drivers.
* Machine learning frameworks.
* Hardware-specific libraries.

Example:

```mermaid
flowchart TD
    A["Training Dataset"] --> B["Machine Learning Application"]
    B --> C["GPU Instance"]
    C --> D["Parallel Computation"]
    D --> E["Trained Model"]
    E --> F["Model Evaluation"]
```

A GPU instance is not automatically faster for every application. The software must support GPU acceleration, and data transfer or CPU processing can still become bottlenecks.

# 🗁 High-Performance Computing Instances

High-performance computing (HPC) instances are designed for computationally demanding workloads.

They may combine:

* High-performance CPUs.
* Large memory capacity.
* High-speed networking.
* Specialized accelerators.
* Low-latency communication capabilities.

Typical workloads include:

* Computational fluid dynamics.
* Weather modeling.
* Molecular simulations.
* Engineering simulations.
* Scientific research.
* Distributed numerical computing.

HPC workloads often run across multiple machines. Network latency and communication bandwidth can therefore be as important as individual VM performance.

# 🗁 Burstable Instances

Burstable instances provide a baseline level of CPU performance and allow temporary increases in CPU utilization.

They are useful for workloads that normally use little CPU but occasionally require additional processing capacity.

Typical use cases include:

* Small web servers.
* Development environments.
* Low-traffic APIs.
* Utility servers.
* Lightweight internal applications.

Some providers use a CPU credit mechanism.

A simplified credit model:

```mermaid
flowchart TD
    A["Instance Runs Below Baseline"] --> B["CPU Credits Accumulate"]
    B --> C["Temporary High CPU Demand"]
    C --> D["Credits Are Consumed"]
    D --> E{"Credits Available?"}
    E -->|Yes| F["Allow CPU Burst"]
    E -->|No| G["Performance May Be Limited"]
```

The actual behavior depends on the provider's burstable instance model and configuration.

Before selecting a burstable instance, understand:

* Baseline CPU performance.
* Credit earning rate.
* Credit consumption rate.
* Credit balance limits.
* Unlimited or surplus-credit pricing, where supported.
* Performance behavior when credits are exhausted.

Burstable instances are not ideal for applications requiring sustained high CPU utilization.

# 🗁 CPU Architecture

Cloud instances can use different processor architectures.

Two common architectures are:

**x86-64**

A widely used 64-bit processor architecture supported by many operating systems and enterprise applications.

Examples include processors from Intel and AMD.

**ARM64**

A 64-bit ARM architecture used by several cloud instance families.

ARM-based instances can offer attractive performance and cost characteristics for compatible workloads.

Before selecting an architecture, verify:

* Operating system compatibility.
* Application binary compatibility.
* Runtime support.
* Native dependencies.
* Container image architecture.
* Third-party software availability.

An application compiled for x86-64 does not automatically run natively on ARM64.

# 🗁 CPU and vCPU Concepts

A virtual CPU represents a processing resource exposed to a VM by the virtualization platform.

A vCPU does not necessarily correspond to one dedicated physical CPU core.

Depending on the provider and instance family, vCPUs may represent hardware threads or other virtualized CPU allocations.

Important concepts include:

**Physical CPU**

The actual processor installed in the underlying server.

**CPU core**

An independent physical processing core.

**Hardware thread**

A logical execution context supported by a processor core.

**vCPU**

A virtual processing unit assigned to a virtual machine.

**CPU overcommitment**

A virtualization technique in which the total assigned virtual CPU capacity can exceed the physical CPU capacity available on a host.

The scheduling and allocation model depends on the cloud provider.

# 🗁 CPU Performance Characteristics

CPU performance is influenced by more than vCPU count.

Important factors include:

* Processor generation.
* Clock frequency.
* Instructions per cycle.
* Cache size.
* Memory bandwidth.
* CPU architecture.
* Virtualization overhead.
* Workload parallelism.
* CPU scheduling.
* Sustained power and thermal limits.

A VM with more vCPUs is not necessarily faster for every application.

For example, a single-threaded application may benefit more from stronger per-core performance than from additional vCPUs.

# 🗁 Memory Characteristics

Memory capacity and performance affect how applications execute.

Important memory considerations include:

* Total RAM.
* Memory bandwidth.
* Memory latency.
* NUMA topology.
* Application working-set size.
* Operating system overhead.
* Cache requirements.

If a VM does not have sufficient memory, the operating system may use swap space or terminate processes under memory pressure.

Useful Linux commands:

Check total memory:

```bash
free -h
```

Inspect memory statistics:

```bash
cat /proc/meminfo
```

Check memory consumption by process:

```bash
ps aux --sort=-%mem | head
```

# 🗁 Network Performance

Instance types can have different network capabilities.

Important characteristics include:

* Maximum network bandwidth.
* Packet processing capacity.
* Network interface count.
* Packet-per-second limits.
* Enhanced networking support.
* Network latency.
* Traffic direction and flow characteristics.

Some providers specify network bandwidth as a maximum or burstable value rather than a guaranteed sustained rate.

Network performance may also depend on:

* Instance size.
* Placement and host infrastructure.
* Network service configuration.
* Traffic patterns.
* Regional architecture.
* Provider-specific quotas.

For network-intensive workloads, verify both bandwidth and packet-processing capabilities.

# 🗁 Storage Performance

VM storage performance depends on the instance and the attached storage configuration.

Important characteristics include:

**IOPS**

Input/output operations per second. This indicates how many read and write operations a storage system can perform.

**Throughput**

The amount of data transferred per unit of time, usually measured in MB/s or GB/s.

**Latency**

The time required to complete a storage operation.

**Queue depth**

The number of outstanding storage operations waiting to be processed.

**Block size**

The amount of data transferred in an individual storage operation.

A database workload with many small random operations may be more sensitive to IOPS and latency than sequential throughput.

A large sequential data-processing workload may benefit more from high throughput.

# 🗁 Instance Naming Conventions

Cloud providers use naming conventions to identify instance families, generations, and sizes.

Examples include:

| Provider | Example Family | General Purpose |
|---|---|---|
| AWS | M family | General-purpose |
| AWS | C family | Compute-optimized |
| AWS | R family | Memory-optimized |
| AWS | I family | Storage-optimized |
| AWS | P family | GPU-accelerated |
| Azure | D-series | General-purpose |
| Azure | F-series | Compute-optimized |
| Azure | E-series | Memory-optimized |
| Azure | L-series | Storage-optimized |
| Google Cloud | E2 | Cost-optimized general-purpose |
| Google Cloud | N2 | General-purpose |
| Google Cloud | C3 | Compute-optimized |
| Google Cloud | M family | Memory-optimized |
| Google Cloud | A family | Accelerator-optimized |

These are representative family categories, not a guarantee that every size or feature is available in every region.

# 🗁 Instance Types Across Cloud Providers

Different cloud providers expose instance configurations through their own naming systems.

**Amazon Web Services**

AWS EC2 provides instance families such as:

* General-purpose: M and T families.
* Compute-optimized: C family.
* Memory-optimized: R and X families.
* Storage-optimized: I and D families.
* Accelerated computing: P, G, and other specialized families.

**Microsoft Azure**

Azure VM families include:

* General-purpose: D-series.
* Compute-optimized: F-series.
* Memory-optimized: E-series.
* Storage-optimized: L-series.
* GPU-accelerated: selected N-series configurations.

**Google Cloud**

Google Compute Engine provides machine families such as:

* General-purpose: E2 and N series.
* Compute-optimized: C series.
* Memory-optimized: M series.
* Accelerator-optimized: A series.
* Shared-core configurations for lightweight workloads.

Instance availability, processor generations, machine types, and capabilities vary by region and zone.

# 🗁 Shared-Core and Dedicated-Core Instances

Cloud providers may offer different CPU allocation models.

**Shared-core instances**

Share underlying CPU capacity with other workloads.

They are generally intended for lightweight or variable workloads.

**Dedicated-core or dedicated-host configurations**

Provide stronger CPU isolation or dedicated physical infrastructure, depending on the provider's offering.

They may be appropriate for:

* Predictable high-performance workloads.
* Licensing requirements.
* Isolation requirements.
* Specialized infrastructure deployments.

The exact meaning of dedicated CPU varies by provider. A dedicated host, dedicated instance, and dedicated vCPU configuration are not necessarily equivalent.

# 🗁 Instance Selection by Workload

The correct instance type depends on the application's resource profile.

| Workload | Suggested Family | Primary Consideration |
|---|---|---|
| Small website | General-purpose or burstable | Low and variable CPU demand |
| REST API | General-purpose | Balanced CPU and memory |
| CPU-heavy processing | Compute-optimized | CPU throughput |
| Redis cache | Memory-optimized | RAM capacity and memory performance |
| Large relational database | Memory or storage-optimized | RAM, IOPS, and latency |
| Video rendering | GPU or compute-optimized | Accelerator or CPU capability |
| Machine learning training | GPU-optimized | GPU type and memory |
| Scientific simulation | HPC | CPU, network, and memory |
| Search indexing | Compute or storage-optimized | CPU and storage throughput |
| Development server | General-purpose or burstable | Cost and flexibility |

This table provides starting points. Actual selection should be based on workload testing and measured requirements.

# 🗁 Instance Selection Process

A structured selection process helps avoid overprovisioning and underprovisioning.

```mermaid
flowchart TD
    A["Identify Application Workload"] --> B["Measure CPU Requirements"]
    B --> C["Measure Memory Requirements"]
    C --> D["Evaluate Storage Requirements"]
    D --> E["Evaluate Network Requirements"]
    E --> F["Identify Specialized Hardware Needs"]
    F --> G["Choose Candidate Instance Family"]
    G --> H["Select Instance Size"]
    H --> I["Benchmark Application"]
    I --> J{"Performance Meets Requirements?"}
    J -->|No| K["Adjust Instance Configuration"]
    K --> I
    J -->|Yes| L["Deploy and Monitor"]
```

Recommended steps:

1. Identify the application's workload type.
2. Measure CPU utilization.
3. Measure memory utilization.
4. Estimate storage capacity and performance needs.
5. Determine network bandwidth requirements.
6. Identify architecture and accelerator requirements.
7. Select an appropriate instance family.
8. Choose an initial size.
9. Benchmark with representative workloads.
10. Monitor production behavior and adjust.

# 🗁 Right-Sizing Instance Types

Right-sizing means selecting an instance configuration that meets workload requirements without allocating unnecessary resources.

An oversized instance may increase infrastructure costs without improving application performance.

An undersized instance may cause:

* High CPU utilization.
* Memory pressure.
* Slow application responses.
* Storage bottlenecks.
* Network saturation.
* Process failures.

A right-sizing process uses monitoring data rather than assumptions.

For example, if a web application consistently uses a small portion of its allocated memory and CPU, a smaller instance may be sufficient.

However, capacity planning should also account for traffic spikes, failover requirements, and future workload growth.

# 🗁 Benchmarking Instance Performance

Benchmarking helps compare candidate instance types under realistic conditions.

Useful tools include:

| Tool | Purpose |
|---|---|
| `sysbench` | CPU, memory, and database benchmarks |
| `stress-ng` | CPU and memory stress testing |
| `fio` | Storage performance testing |
| `iperf3` | Network throughput testing |
| `htop` | Interactive resource monitoring |
| `vmstat` | System performance statistics |
| `iostat` | Storage I/O statistics |
| `sar` | Historical system performance statistics |

Example CPU benchmark using `sysbench`:

```bash
sysbench cpu \
  --cpu-max-prime=20000 \
  --threads=4 \
  run
```

Example memory benchmark:

```bash
sysbench memory \
  --memory-block-size=1M \
  --memory-total-size=10G \
  run
```

Example system monitoring:

```bash
htop
```

Benchmark results should be compared using the same test conditions, software versions, and workload parameters.

# 🗁 Monitoring Instance Resource Utilization

After deployment, monitor the VM to determine whether the selected instance type remains appropriate.

Important metrics include:

* CPU utilization.
* Memory utilization.
* Memory pressure.
* Swap activity.
* Disk IOPS.
* Disk throughput.
* Disk latency.
* Network throughput.
* Network packet drops.
* Application response time.

Useful Linux commands:

```bash
# CPU and process activity
top

# Memory usage
free -h

# CPU and memory statistics
vmstat 1

# Disk utilization
iostat -xz 1

# Network interface statistics
ip -s link

# Filesystem usage
df -h
```

Cloud monitoring services can collect these metrics centrally and help identify resource bottlenecks.

# 🗁 Instance Type and Cost

Instance selection directly affects cloud infrastructure costs.

Pricing may depend on:

* Instance family.
* Instance size.
* CPU architecture.
* Operating system licensing.
* Region.
* Purchase model.
* Runtime duration.
* Attached storage.
* Network transfer.
* Specialized hardware.

Cloud providers may offer:

* On-demand pricing.
* Spot or interruptible capacity.
* Reserved capacity.
* Savings plans or commitment-based discounts.

The cheapest instance is not necessarily the most economical choice.

A workload that runs twice as long on a cheaper instance may cost more overall than one using a faster configuration.

Evaluate cost relative to workload performance, availability requirements, and operational constraints.

# 🗁 Common Instance Selection Mistakes

| Mistake | Consequence | Better Approach |
|---|---|---|
| Selecting only by vCPU count | CPU performance may be insufficient | Compare processor and workload performance |
| Ignoring memory requirements | Swapping and application failures | Measure working-set size |
| Using burstable instances for sustained CPU workloads | CPU throttling or additional charges | Choose a suitable sustained-performance family |
| Ignoring storage performance | Slow database and application operations | Evaluate IOPS, throughput, and latency |
| Ignoring network limits | Network bottlenecks | Review bandwidth and packet-processing limits |
| Choosing an incompatible architecture | Application deployment failures | Validate binary and dependency compatibility |
| Overprovisioning | Unnecessary infrastructure costs | Use monitoring and right-sizing |
| Underprovisioning | Poor performance and instability | Benchmark representative workloads |
| Ignoring regional availability | Deployment limitations | Verify family and size availability |
| Assuming all instance families are equivalent | Incorrect performance expectations | Compare provider specifications |

# 🗁 Best Practices

* Select instance families according to workload characteristics.
* Measure CPU and memory requirements before deployment.
* Evaluate storage IOPS, throughput, and latency.
* Consider network performance for distributed applications.
* Verify operating system and CPU architecture compatibility.
* Benchmark workloads before production deployment.
* Use monitoring data for right-sizing.
* Avoid burstable instances for sustained high CPU demand.
* Evaluate GPU instances only when applications can use accelerators.
* Check regional and zonal availability.
* Account for licensing and data transfer costs.
* Reassess instance selection as workloads evolve.
* Document the reason for selecting specialized instance families.
* Test performance under expected peak load.

# 🗁 Practical Lab: Compare Instance Resource Profiles

This lab uses Linux tools to inspect the hardware resources visible inside a VM.

You can perform it on a local Linux VM or a cloud instance.

**Step 1: Inspect CPU information**

```bash
lscpu
```

Review:

* Architecture.
* CPU model.
* CPU count.
* Thread information.
* Virtualization details where exposed.

**Step 2: Inspect memory**

```bash
free -h
```

Record the total available memory.

**Step 3: Inspect block devices**

```bash
lsblk
```

Identify available disks and their sizes.

**Step 4: Inspect filesystems**

```bash
df -h
```

Review mounted filesystems and available capacity.

**Step 5: Inspect network interfaces**

```bash
ip -br addr
```

Review the available network interfaces and their addresses.

**Step 6: Monitor CPU and memory**

```bash
top
```

Observe resource consumption while running a workload.

**Step 7: Run a CPU benchmark**

If `sysbench` is installed:

```bash
sysbench cpu \
  --cpu-max-prime=20000 \
  --threads=2 \
  run
```

**Step 8: Record the results**

Create a comparison table:

| Metric | VM A | VM B |
|---|---|---|
| vCPU count | Record result | Record result |
| RAM | Record result | Record result |
| CPU architecture | Record result | Record result |
| Disk capacity | Record result | Record result |
| CPU benchmark | Record result | Record result |
| Network configuration | Record result | Record result |

**Step 9: Analyze the results**

Consider:

* Which VM has more CPU resources?
* Which VM has more memory?
* Are the CPU architectures identical?
* Does the benchmark reflect the expected workload?
* Which VM would be more suitable for a CPU-intensive application?
* Which VM would be more suitable for a memory-intensive application?

**Lab Outcome**

You have inspected virtual hardware resources, executed a basic CPU benchmark, and compared VM resource profiles.

# 🗁 Knowledge Check

1. What is a VM instance type?
2. What is the difference between an instance family and an instance size?
3. What resources are defined by an instance type?
4. What are general-purpose instances designed for?
5. When should compute-optimized instances be selected?
6. What workloads benefit from memory-optimized instances?
7. What is a storage-optimized instance?
8. What is the purpose of GPU-optimized instances?
9. What is high-performance computing?
10. What is a burstable instance?
11. How does a CPU credit system work?
12. What is the difference between x86-64 and ARM64?
13. Does one vCPU always represent one physical CPU core?
14. What factors influence CPU performance?
15. What is memory pressure?
16. What do IOPS and storage throughput measure?
17. Why is network performance important for distributed workloads?
18. What is the difference between shared-core and dedicated-core configurations?
19. What is right-sizing?
20. Why should instance types be benchmarked?
21. Which instance family is suitable for an in-memory cache?
22. Why might a single-threaded application benefit from stronger per-core performance?
23. Why can a GPU instance be inefficient for an ordinary web application?
24. What resource metrics should be monitored after deployment?
25. Why should instance selection consider cost relative to performance?

# 🗁 Official Documentation

* [Amazon EC2 Instance Types](https://aws.amazon.com/ec2/instance-types/)
* [AWS EC2 Instance Types User Guide](https://docs.aws.amazon.com/ec2/latest/instancetypes/instance-types.html)
* [Azure Virtual Machine Sizes](https://learn.microsoft.com/azure/virtual-machines/sizes/overview)
* [Google Cloud Machine Families](https://cloud.google.com/compute/docs/machine-resource)
* [Google Cloud Machine Types](https://cloud.google.com/compute/docs/machine-types)
* [Linux `lscpu` Manual](https://man7.org/linux/man-pages/man1/lscpu.1.html)
* [Sysbench Documentation](https://github.com/akopytov/sysbench)

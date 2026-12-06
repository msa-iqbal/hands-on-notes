# Virtual Machine Sizing

Virtual machine sizing is the process of selecting the appropriate compute resources for a workload. It involves determining how much CPU, memory, storage, and network capacity an application needs to operate reliably and efficiently.

Correct VM sizing is essential for balancing application performance, availability, scalability, and infrastructure costs.

An undersized VM may experience CPU saturation, memory exhaustion, storage bottlenecks, and slow response times. An oversized VM may waste cloud resources and increase operating expenses without providing meaningful performance improvements.

For example, a small REST API may operate efficiently with two vCPUs and 4 GiB of memory, while a large database server may require substantially more memory, storage throughput, and CPU capacity.

VM sizing should be based on measured workload characteristics, performance requirements, and expected growth rather than assumptions alone.

# 🗁 Learning Objectives

By the end of this document, you should be able to:

* Explain virtual machine sizing.
* Identify the resources that influence VM sizing.
* Understand CPU, memory, storage, and network requirements.
* Differentiate vertical and horizontal capacity planning.
* Estimate resource requirements for different workloads.
* Understand baseline and peak resource utilization.
* Apply right-sizing techniques.
* Understand performance bottlenecks and resource contention.
* Use monitoring and benchmarking data for sizing decisions.
* Develop a practical VM capacity-planning strategy.

# 🗁 What Is VM Sizing?

VM sizing is the process of selecting a virtual machine configuration that provides sufficient resources for an application's workload.

The sizing decision typically considers:

* Number of vCPUs.
* Memory capacity.
* Storage capacity.
* Storage IOPS and throughput.
* Network bandwidth.
* Operating system overhead.
* Application resource consumption.
* Expected concurrent users.
* Peak traffic.
* Availability requirements.
* Future workload growth.
* Budget constraints.

A VM configuration should satisfy both functional and non-functional requirements.

**Functional requirements** describe what the application must do.

**Non-functional requirements** describe performance, availability, scalability, reliability, and other quality attributes.

For example, an e-commerce application may need to support 5,000 concurrent users while maintaining an average API response time below 300 milliseconds. These requirements influence its compute and infrastructure sizing.

# 🗁 Why VM Sizing Matters

Proper VM sizing provides several operational benefits.

**Performance**

Adequate resources help applications process requests without unnecessary CPU, memory, or storage bottlenecks.

**Cost efficiency**

Appropriate configurations reduce unnecessary resource allocation and cloud expenditure.

**Reliability**

Sufficient capacity reduces resource exhaustion and unexpected application failures.

**Scalability**

A well-understood baseline makes it easier to plan future capacity increases.

**Predictability**

Resource measurements help teams estimate infrastructure requirements under different workloads.

**Operational efficiency**

Right-sized infrastructure is easier to monitor, maintain, and optimize.

# 🗁 Core Resources Used in VM Sizing

VM sizing generally involves four primary resource categories.

| Resource | What It Represents | Common Bottleneck |
|---|---|---|
| CPU | Processing capacity | High CPU utilization and execution queues |
| Memory | Working memory available to applications | Memory pressure and swapping |
| Storage | Persistent or local disk capacity and performance | High latency, IOPS saturation, full disks |
| Network | Data transfer and packet-processing capacity | Bandwidth saturation and packet drops |

These resources interact with one another.

For example, increasing CPU capacity may not improve application performance if the application is waiting on slow storage.

# 🗁 CPU Sizing

CPU sizing determines how much processing capacity a VM needs.

Important CPU-related considerations include:

* Number of vCPUs.
* Processor generation.
* CPU architecture.
* Per-core performance.
* Application parallelism.
* Average CPU utilization.
* Peak CPU utilization.
* Sustained processing requirements.
* CPU scheduling and contention.

CPU requirements depend heavily on application behavior.

A single-threaded application may benefit more from stronger per-core performance than from additional vCPUs.

A parallel processing application may benefit from a larger number of vCPUs if its workload can execute concurrently.

# 🗁 Estimating CPU Requirements

A basic CPU sizing estimate can use measured CPU utilization and expected workload growth.

Suppose an application currently runs on a VM with four vCPUs and consumes an average of 50% CPU under normal load.

Its approximate average CPU demand is:

\[
4 \times 0.50 = 2 \text{ vCPU-equivalents}
\]

If the workload is expected to increase by 50%:

\[
2 \times 1.50 = 3 \text{ vCPU-equivalents}
\]

If the target average utilization is 60%, the estimated required capacity is:

\[
\frac{3}{0.60} = 5 \text{ vCPUs}
\]

This simplified estimate suggests a configuration with approximately five vCPUs, subject to the provider's available instance sizes and actual benchmark results.

It does not account for processor-generation differences, application parallelism, burst behavior, or virtualization scheduling.

# 🗁 CPU Utilization Targets

CPU utilization targets depend on workload characteristics and operational requirements.

| Workload Pattern | Example Planning Consideration |
|---|---|
| Low-traffic application | Moderate average utilization with peak headroom |
| General-purpose API | Capacity for traffic bursts |
| Batch processing | Higher sustained utilization may be acceptable |
| Database server | Consider CPU, memory, and storage wait time together |
| Real-time application | Maintain sufficient headroom for predictable latency |

There is no universal CPU utilization percentage that is optimal for every workload.

For latency-sensitive applications, maintaining additional headroom can help absorb sudden traffic increases.

For batch workloads, higher utilization may be acceptable if completion-time objectives are satisfied.

# 🗁 Memory Sizing

Memory sizing determines how much RAM is required by the operating system and applications.

Memory requirements depend on:

* Operating system consumption.
* Application working-set size.
* Number of application processes.
* Number of concurrent users.
* Database buffer pools.
* Cache requirements.
* Runtime memory management.
* Temporary processing data.
* Expected workload growth.

Insufficient memory can cause:

* Excessive swapping.
* Slow application response.
* Process termination.
* Out-of-memory errors.
* Database performance degradation.

# 🗁 Estimating Memory Requirements

A simplified memory estimate can be calculated by adding the memory requirements of the major workload components.

Example:

| Component | Estimated Memory |
|---|---:|
| Operating system | 1.5 GiB |
| Application runtime | 2 GiB |
| Web server | 0.5 GiB |
| Background workers | 1 GiB |
| Cache | 2 GiB |
| Operational headroom | 2 GiB |
| **Estimated total** | **9 GiB** |

A VM with 8 GiB of memory would not satisfy this estimate.

A 16 GiB configuration may provide a reasonable starting point, subject to measurement and validation.

Memory headroom should account for peak application usage, not merely average consumption.

# 🗁 Storage Capacity Sizing

Storage capacity sizing determines how much disk space is required.

The estimate should consider:

* Operating system files.
* Application binaries.
* Application data.
* Database files.
* Logs.
* Temporary files.
* Backups stored locally.
* Package caches.
* Expected data growth.
* Filesystem overhead.

A basic capacity estimate is:

\[
S_{\text{required}} =
S_{\text{OS}} +
S_{\text{application}} +
S_{\text{data}} +
S_{\text{logs}} +
S_{\text{temporary}} +
S_{\text{headroom}}
\]

Example:

| Storage Component | Estimated Capacity |
|---|---:|
| Operating system | 20 GiB |
| Application files | 10 GiB |
| Application data | 80 GiB |
| Logs | 15 GiB |
| Temporary files | 10 GiB |
| Free-space allowance | 25 GiB |
| **Total** | **160 GiB** |

A 200 GiB disk could provide additional growth capacity in this example.

Capacity planning should also consider retention policies and whether logs, backups, and application data belong on separate storage volumes.

# 🗁 Storage Performance Sizing

Disk capacity alone does not determine storage suitability.

Storage performance must also be evaluated.

Important metrics include:

**IOPS**

The number of read and write operations performed per second.

**Throughput**

The amount of data transferred per second.

**Latency**

The time required to complete an I/O operation.

**Queue depth**

The number of outstanding I/O requests.

Different workloads have different storage profiles.

| Workload | Important Storage Characteristics |
|---|---|
| Relational database | Low latency, suitable IOPS |
| Large file processing | High sequential throughput |
| Logging system | Sustained write throughput |
| Search engine | Random I/O performance and throughput |
| Operating system boot disk | Reliable general-purpose performance |
| Temporary processing | Fast local storage where appropriate |

A database may have sufficient disk capacity but still perform poorly because its storage cannot handle the required IOPS.

# 🗁 Network Sizing

Network sizing determines how much network capacity a VM needs.

Important considerations include:

* Incoming traffic volume.
* Outgoing traffic volume.
* Number of concurrent connections.
* Requests per second.
* Average request and response size.
* Packet rate.
* Network latency.
* Cross-zone and cross-region traffic.
* External API dependencies.
* Replication traffic.

A simplified bandwidth estimate can be calculated using request volume and average response size.

Suppose an API handles 500 requests per second, with an average response size of 100 KB.

\[
500 \times 100 \text{ KB} = 50{,}000 \text{ KB/s}
\]

This is approximately 50 MB/s of response payload before accounting for protocol overhead, retransmissions, request traffic, and other network activity.

Actual bandwidth requirements should be measured under representative conditions.

# 🗁 Baseline and Peak Utilization

A VM should be sized for its expected workload pattern, not just its average resource consumption.

**Baseline utilization**

The normal resource consumption during typical operating conditions.

**Peak utilization**

The highest resource consumption during periods of increased demand.

**Burst utilization**

A temporary increase above normal resource consumption.

**Headroom**

Unused capacity intentionally reserved for unexpected demand and operational stability.

```mermaid id="b4h8zc"
flowchart TD
    A["Workload Resource Demand"] --> B["Baseline Demand"]
    A --> C["Peak Demand"]
    A --> D["Burst Demand"]
    E["Available VM Capacity"] --> F["Headroom"]
    E --> G["Allocated Resources"]
    C --> H["Capacity Planning"]
    D --> H
    F --> H
```

A VM that operates at 95% CPU utilization during normal conditions may have insufficient capacity to handle a traffic spike.

Planning for peak demand and headroom helps prevent resource saturation.

# 🗁 Resource Headroom

Resource headroom is the capacity remaining after the workload's current resource demand is satisfied.

For example, if a VM has 16 GiB of RAM and currently uses 12 GiB:

\[
16 - 12 = 4 \text{ GiB}
\]

Its remaining memory capacity is 4 GiB, or 25% of the total.

Headroom provides room for:

* Traffic spikes.
* Application growth.
* Background processing.
* Operating system activity.
* Deployment operations.
* Temporary workload increases.

The appropriate headroom depends on workload variability, recovery objectives, and scaling capabilities.

# 🗁 Workload-Based Sizing

Different applications require different resource configurations.

**Small web server**

Typical characteristics:

* Low to moderate traffic.
* Lightweight application runtime.
* Limited concurrent processing.
* Modest storage requirements.

A small general-purpose VM may be sufficient.

**Application server**

Typical characteristics:

* Multiple application processes.
* Concurrent user requests.
* Runtime memory requirements.
* External service communication.

A balanced CPU and memory configuration is often appropriate.

**Database server**

Typical characteristics:

* Large memory working set.
* Random storage I/O.
* Transaction processing.
* Connection management.
* Data growth.

Memory, storage latency, and IOPS are important sizing considerations.

**Caching server**

Typical characteristics:

* Large in-memory datasets.
* High request rates.
* Low-latency access requirements.

Memory capacity and network performance are often important.

**Batch processing server**

Typical characteristics:

* CPU-intensive jobs.
* Variable execution duration.
* Large temporary datasets.
* Potentially high memory consumption.

Compute-optimized instances may be appropriate.

**Machine learning server**

Typical characteristics:

* Large datasets.
* Parallel computation.
* Specialized accelerator requirements.
* High memory and storage bandwidth.

GPU or accelerator-optimized configurations may be required.

# 🗁 Example VM Sizing Profiles

The following are illustrative starting configurations, not universal recommendations.

| Workload | Example vCPU | Example RAM | Primary Consideration |
|---|---:|---:|---|
| Small development server | 2 | 4 GiB | Cost efficiency |
| Lightweight web server | 2 | 4 GiB | Request volume |
| Medium application server | 4 | 16 GiB | CPU and memory balance |
| Memory-heavy cache | 4 | 32 GiB | RAM capacity |
| Database server | 8 | 32 GiB | Memory and storage performance |
| CPU-intensive worker | 8 | 16 GiB | Processing throughput |

Actual sizing must be validated against application benchmarks, provider specifications, and workload requirements.

# 🗁 VM Sizing Process

A systematic sizing process reduces guesswork and improves deployment decisions.

```mermaid id="i6utw3"
flowchart TD
    A["Gather Application Requirements"] --> B["Identify Workload Characteristics"]
    B --> C["Measure CPU Usage"]
    C --> D["Measure Memory Usage"]
    D --> E["Measure Storage Requirements"]
    E --> F["Measure Network Requirements"]
    F --> G["Estimate Peak Demand"]
    G --> H["Select Candidate VM"]
    H --> I["Benchmark Workload"]
    I --> J{"Meets Performance Objectives?"}
    J -->|No| K["Adjust Resources"]
    K --> I
    J -->|Yes| L["Deploy VM"]
    L --> M["Monitor Production Metrics"]
    M --> N["Review and Right-Size"]
```

The process includes:

1. Define application requirements.
2. Identify expected traffic and workload patterns.
3. Measure CPU consumption.
4. Measure memory consumption.
5. Estimate storage capacity and performance.
6. Estimate network requirements.
7. Determine peak demand and headroom.
8. Select a candidate instance type.
9. Benchmark the application.
10. Deploy and monitor.
11. Adjust the configuration when measurements justify it.

# 🗁 Performance Objectives and Sizing

VM sizing should be connected to measurable application performance objectives.

Common objectives include:

* Requests per second.
* Concurrent users.
* Average response time.
* 95th-percentile response time.
* 99th-percentile response time.
* Batch job completion time.
* Database transaction throughput.
* Error rate.
* Availability target.

For example, an API may have the following requirements:

| Metric | Target |
|---|---|
| Concurrent users | 1,000 |
| Average response time | Below 200 ms |
| 95th-percentile response time | Below 500 ms |
| Error rate | Below 1% |
| CPU utilization | Sufficient headroom under peak load |

The VM should be tested using representative traffic to determine whether the selected configuration meets these objectives.

Resource utilization alone is not a complete measure of application performance.

# 🗁 Vertical Sizing

Vertical sizing, also called vertical scaling, changes the resource capacity of an existing VM.

Examples include:

* Increasing vCPU count.
* Increasing memory.
* Expanding disk capacity.
* Selecting a higher-performance instance type.

```mermaid id="m7tn0z"
flowchart TD
    A["Small VM"] --> B["Increase CPU"]
    B --> C["Increase Memory"]
    C --> D["Larger VM"]
    D --> E["Higher Capacity"]
```

Advantages:

* Relatively simple architecture.
* Minimal application-level distribution complexity.
* Useful for workloads that are difficult to distribute.
* May require fewer infrastructure components.

Limitations:

* Instance sizes have maximum limits.
* Larger instances may cost more.
* Some resize operations require downtime.
* A single VM may remain a single point of failure.

Vertical sizing is useful when an application can benefit from additional resources on one machine.

# 🗁 Horizontal Sizing

Horizontal sizing increases capacity by adding more VM instances.

Instead of making one VM larger, multiple instances share the workload.

```mermaid id="d4y63u"
flowchart TD
    A["Incoming Traffic"] --> B["Load Balancer"]
    B --> C["VM Instance 1"]
    B --> D["VM Instance 2"]
    B --> E["VM Instance 3"]
    C --> F["Shared Backend Services"]
    D --> F
    E --> F
```

Advantages:

* Supports distributed workload processing.
* Can improve availability through redundancy.
* Allows capacity to grow across multiple instances.
* Supports automated scaling.

Limitations:

* Requires traffic distribution.
* May require application changes.
* Stateful workloads need careful data management.
* Adds operational and networking complexity.

Horizontal scaling is especially useful for stateless web and application services.

# 🗁 Choosing Between Vertical and Horizontal Sizing

| Consideration | Vertical Sizing | Horizontal Sizing |
|---|---|---|
| Capacity increase | Increase resources per VM | Add more VMs |
| Architecture complexity | Usually lower | Usually higher |
| Maximum capacity | Limited by available VM sizes | Can expand across instances |
| Availability | Does not inherently provide redundancy | Can improve redundancy |
| Application changes | Often minimal | May require distributed design |
| Typical workload | Single-node database | Stateless application tier |

Many production systems use both approaches.

For example, a web application may run multiple VM instances behind a load balancer, while each database VM is individually sized for its workload.

# 🗁 Resource Bottlenecks

A resource bottleneck occurs when one component limits overall application performance.

Common bottlenecks include:

**CPU bottleneck**

Symptoms:

* High CPU utilization.
* Long CPU run queues.
* Slow processing.
* Increased response time.

**Memory bottleneck**

Symptoms:

* Low available memory.
* High swap activity.
* Out-of-memory events.
* Process termination.

**Storage bottleneck**

Symptoms:

* High disk latency.
* High I/O wait.
* Saturated IOPS.
* Slow database operations.

**Network bottleneck**

Symptoms:

* Network saturation.
* Packet drops.
* Increased latency.
* Connection timeouts.

```mermaid id="w9g2rz"
flowchart TD
    A["Application Performance Problem"] --> B{"Which Resource Is Constrained?"}
    B -->|CPU| C["Inspect CPU Utilization and Run Queue"]
    B -->|Memory| D["Inspect RAM and Swap"]
    B -->|Storage| E["Inspect IOPS and Latency"]
    B -->|Network| F["Inspect Bandwidth and Packet Drops"]
    C --> G["Identify Root Cause"]
    D --> G
    E --> G
    F --> G
    G --> H["Apply Corrective Action"]
    H --> I["Benchmark Again"]
```

Increasing VM size without identifying the actual bottleneck can waste resources without improving performance.

# 🗁 Linux Commands for VM Sizing

Linux provides several utilities for inspecting VM resources.

**CPU information**

```bash
lscpu
```

**Memory information**

```bash
free -h
```

**Disk and partition information**

```bash
lsblk
```

**Filesystem capacity**

```bash
df -h
```

**CPU and memory monitoring**

```bash
top
```

**Interactive resource monitoring**

```bash
htop
```

**System activity**

```bash
vmstat 1
```

**Disk I/O statistics**

```bash
iostat -xz 1
```

**Network interface statistics**

```bash
ip -s link
```

**Process resource consumption**

```bash
ps aux --sort=-%cpu | head
```

```bash
ps aux --sort=-%mem | head
```

Some commands, such as `iostat` and `htop`, may require additional packages.

# 🗁 Cloud Monitoring for Sizing Decisions

Cloud monitoring services help collect resource utilization data over time.

Common metrics include:

| Metric | Sizing Purpose |
|---|---|
| CPU utilization | Determine processing capacity |
| Memory utilization | Determine RAM requirements |
| Disk utilization | Understand storage capacity usage |
| Disk IOPS | Identify I/O demand |
| Disk latency | Identify storage performance problems |
| Network bytes | Estimate bandwidth demand |
| Network packets | Understand packet-processing demand |
| Application latency | Validate user-facing performance |
| Request count | Estimate workload volume |

Cloud providers offer monitoring services such as:

* Amazon CloudWatch.
* Azure Monitor.
* Google Cloud Monitoring.

Some memory and guest operating system metrics require an installed agent or additional configuration.

# 🗁 Right-Sizing

Right-sizing is the process of adjusting VM resources to match actual workload requirements.

It can involve:

* Reducing excessive CPU allocation.
* Increasing insufficient memory.
* Selecting a different instance family.
* Changing storage performance tiers.
* Expanding disk capacity.
* Moving to a different CPU architecture when compatible.
* Replacing one large VM with multiple smaller instances.

Right-sizing should be based on historical metrics, peak utilization, application performance, and future requirements.

A safe right-sizing process includes:

1. Collect historical resource metrics.
2. Identify workload peaks.
3. Review application performance objectives.
4. Identify the actual bottleneck.
5. Select a candidate configuration.
6. Test the new configuration.
7. Apply the change.
8. Monitor for regressions.
9. Document the result.

Avoid reducing resources based only on a short period of low utilization.

# 🗁 Capacity Planning

Capacity planning estimates future infrastructure requirements.

It considers:

* Current workload.
* Expected user growth.
* Traffic trends.
* Seasonal demand.
* Data growth.
* Application changes.
* Business expansion.
* Availability requirements.

A simplified capacity projection can use a growth factor.

If current demand is 100 units and expected growth is 30%:

\[
D_{\text{future}} = 100 \times 1.30 = 130
\]

If demand grows by 30% annually, a simple compound growth estimate over three years is:

\[
D_3 = 100 \times (1.30)^3
\]

\[
D_3 = 219.7
\]

This model assumes a constant growth rate. Real workload growth may be irregular and should be validated using historical trends and business forecasts.

# 🗁 Sizing for High Availability

VM sizing for high availability must account for failure scenarios.

A system that normally runs three instances may need sufficient remaining capacity to handle traffic if one instance becomes unavailable.

For example, if three identical instances each handle one-third of the workload, losing one instance leaves two instances to handle the remaining traffic.

The surviving instances may need additional capacity or the system may need extra replicas.

A high-availability sizing plan should consider:

* Expected traffic during failure.
* Minimum healthy instance count.
* Failure-domain distribution.
* Load balancer behavior.
* Database capacity.
* Recovery time objectives.
* Autoscaling response time.

```mermaid id="g5t2xm"
flowchart TD
    A["Normal Operation"] --> B["VM 1"]
    A --> C["VM 2"]
    A --> D["VM 3"]
    E["Instance Failure"] --> F["Health Check Detects Failure"]
    F --> G["Load Balancer Removes Unhealthy VM"]
    G --> H["Remaining Instances Handle Traffic"]
    H --> I["Capacity Must Meet Failure Demand"]
```

High availability is not achieved merely by adding more VMs. The remaining infrastructure must have enough capacity to continue serving the required workload.

# 🗁 Cost Considerations

VM sizing has a direct effect on cloud spending.

Costs may include:

* Compute instance charges.
* Operating system licensing.
* Persistent disk charges.
* Provisioned storage performance.
* GPU and accelerator charges.
* Network data transfer.
* Monitoring and management services.
* Backup and snapshot storage.

A larger VM may cost more per hour, but it could complete a workload faster.

For batch processing, compare total job cost rather than hourly price alone.

For continuously running workloads, compare sustained resource requirements and available pricing commitments.

Cost optimization should not compromise required performance, availability, or security objectives.

# 🗁 Common VM Sizing Mistakes

| Mistake | Impact | Better Approach |
|---|---|---|
| Sizing based only on average CPU | Peak demand causes saturation | Measure peak utilization |
| Ignoring operating system memory | Insufficient application memory | Include system overhead |
| Selecting storage by capacity only | I/O bottlenecks | Evaluate IOPS and latency |
| Ignoring network demand | Network saturation | Measure traffic and packet rates |
| Overprovisioning every resource | Unnecessary expenditure | Use workload measurements |
| Underprovisioning for peak traffic | Slow response and failures | Plan for realistic peak demand |
| Ignoring application architecture | Incorrect scaling strategy | Understand parallelism and state |
| Resizing without testing | Unexpected regressions | Benchmark before and after |
| Ignoring failure scenarios | Insufficient failover capacity | Include high-availability demand |
| Using short monitoring windows | Incorrect sizing decisions | Analyze representative historical data |

# 🗁 Best Practices

* Start with measurable application requirements.
* Analyze workload characteristics before selecting a VM.
* Measure CPU, memory, storage, and network demand.
* Include operating system and background-service overhead.
* Plan for peak traffic and operational headroom.
* Evaluate storage performance separately from storage capacity.
* Benchmark representative workloads.
* Use monitoring data for right-sizing.
* Consider vertical and horizontal scaling together.
* Include failure scenarios in capacity planning.
* Review resource utilization regularly.
* Avoid unnecessary overprovisioning.
* Document sizing assumptions and decisions.
* Reassess capacity when application behavior changes.
* Validate cost and performance together.

# 🗁 Practical Lab: Estimate and Validate VM Size

This lab demonstrates a basic VM sizing exercise using a Linux virtual machine.

**Requirements**

* A Linux VM.
* Access to a terminal.
* `sysbench` for basic benchmarking.
* `htop` for interactive monitoring.
* `sysstat` for `iostat` and `vmstat`.

**Step 1: Inspect CPU resources**

```bash
lscpu
```

Record the CPU architecture, CPU model, and available vCPUs.

**Step 2: Inspect memory capacity**

```bash
free -h
```

Record total memory, available memory, and swap usage.

**Step 3: Inspect storage capacity**

```bash
lsblk
```

```bash
df -h
```

Record disk sizes and available filesystem capacity.

**Step 4: Inspect network interfaces**

```bash
ip -br addr
```

```bash
ip -s link
```

Record interface names, addresses, and packet statistics.

**Step 5: Install benchmarking tools**

On Ubuntu or Debian:

```bash
sudo apt update

sudo apt install -y \
  sysbench \
  htop \
  sysstat
```

**Step 6: Run a CPU benchmark**

```bash
sysbench cpu \
  --cpu-max-prime=20000 \
  --threads=2 \
  run
```

Record the execution time and events per second.

**Step 7: Run a memory benchmark**

```bash
sysbench memory \
  --memory-block-size=1M \
  --memory-total-size=1G \
  run
```

Record the reported memory transfer rate.

**Step 8: Monitor resource utilization**

Open a separate terminal:

```bash
htop
```

Inspect CPU and memory consumption while running the benchmarks.

**Step 9: Inspect disk statistics**

```bash
iostat -xz 1
```

Observe disk utilization, latency-related metrics, and I/O activity.

**Step 10: Create a sizing report**

Record your observations:

| Resource | Current Configuration | Observation | Recommended Action |
|---|---|---|---|
| CPU | Record vCPU count | Record utilization | Evaluate CPU capacity |
| Memory | Record RAM | Record available memory | Evaluate RAM requirements |
| Storage | Record disk size | Record usage and I/O | Evaluate capacity and performance |
| Network | Record interface | Record traffic statistics | Evaluate bandwidth requirements |

**Step 11: Analyze the results**

Answer these questions:

* Is the VM CPU-bound?
* Is there sufficient available memory?
* Is swap activity occurring?
* Is storage performance adequate?
* Are network interfaces reporting errors or drops?
* Which resource should be investigated further?
* Would vertical or horizontal scaling be more appropriate?

**Lab Outcome**

You have inspected a VM's resource configuration, executed basic benchmarks, observed resource utilization, and prepared an initial sizing assessment.

# 🗁 Knowledge Check

1. What is VM sizing?
2. Why is correct VM sizing important?
3. Which four primary resource categories influence VM sizing?
4. What is the difference between average and peak utilization?
5. What is resource headroom?
6. How can CPU requirements be estimated?
7. Why does application parallelism influence CPU sizing?
8. What factors determine memory requirements?
9. What can happen when a VM has insufficient memory?
10. How is storage capacity estimated?
11. What is the difference between IOPS and throughput?
12. Why is storage latency important for databases?
13. What factors influence network sizing?
14. What is vertical sizing?
15. What is horizontal sizing?
16. When is vertical scaling appropriate?
17. Why do stateless applications commonly benefit from horizontal scaling?
18. What is a resource bottleneck?
19. Which Linux commands help inspect CPU and memory?
20. How can cloud monitoring improve sizing decisions?
21. What is right-sizing?
22. Why should historical metrics be considered before reducing VM capacity?
23. What is capacity planning?
24. Why should high-availability sizing consider instance failures?
25. Why should VM sizing evaluate both performance and total workload cost?

# 🗁 Official Documentation

* [AWS EC2 Instance Types](https://aws.amazon.com/ec2/instance-types/)
* [AWS Compute Optimizer](https://docs.aws.amazon.com/compute-optimizer/latest/ug/what-is-compute-optimizer.html)
* [Azure Virtual Machine Sizes](https://learn.microsoft.com/azure/virtual-machines/sizes/overview)
* [Azure Advisor](https://learn.microsoft.com/azure/advisor/advisor-overview)
* [Google Cloud Machine Types](https://cloud.google.com/compute/docs/machine-types)
* [Google Cloud Recommender](https://cloud.google.com/recommender/docs/overview)
* [Linux `lscpu` Manual](https://man7.org/linux/man-pages/man1/lscpu.1.html)
* [Linux `free` Manual](https://man7.org/linux/man-pages/man1/free.1.html)
* [Sysbench Documentation](https://github.com/akopytov/sysbench)

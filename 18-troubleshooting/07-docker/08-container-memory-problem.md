# Docker Container Memory Problems

Docker container memory problems occur when a container consumes excessive memory, exceeds its configured memory limit, or cannot obtain enough memory to operate reliably.

Memory-related problems can cause:

* Containers to terminate unexpectedly.
* Applications to crash.
* Containers to restart repeatedly.
* Processes to be killed by the Linux Out-Of-Memory (OOM) killer.
* Database queries to fail.
* Application response times to increase.
* Memory allocation errors.
* Host memory exhaustion.
* Docker containers to become unresponsive.
* Kubernetes or other orchestration platforms to restart workloads.

Common causes include memory leaks, excessive application caching, large workloads, inefficient queries, insufficient memory limits, and incorrect runtime configuration.

Docker provides resource monitoring and memory constraints that help identify and control container memory consumption.

# 🗁 Understand Docker Container Memory Usage

On Linux, containers use the host kernel's memory management system.

Docker relies on Linux control groups (cgroups) to account for and limit container resources.

Memory usage can include:

* Application heap memory.
* Process stacks.
* Shared libraries.
* File-backed memory.
* Page cache.
* Anonymous memory.
* Memory used by child processes.
* Kernel memory accounted to the cgroup, depending on the cgroup version and configuration.

A container's memory consumption is not necessarily equal to the application's reported heap usage.

For example, a Node.js application may report moderate heap usage while the container consumes substantially more memory due to native allocations, buffers, child processes, and other runtime overhead.

# 🗁 Understand Docker Memory Limits

Docker supports memory constraints when creating containers.

The main options include:

| Option | Purpose |
|---|---|
| `--memory` | Sets the maximum memory limit |
| `--memory-reservation` | Sets a soft memory reservation |
| `--memory-swap` | Controls the combined memory and swap allowance |
| `--memory-swappiness` | Controls anonymous memory swapping behavior on supported Linux systems |
| `--oom-kill-disable` | Disables the container OOM killer behavior under specific conditions |

Example:

```bash
docker run -d \
  --name app \
  --memory=512m \
  my-app:latest
```

This sets a memory limit of approximately 512 MiB.

When the container exceeds its effective memory limit, the kernel may invoke OOM handling and terminate one or more processes.

The exact behavior depends on the kernel, cgroup configuration, and container resource settings.

# 🗁 Inspect Container Memory Usage

The first step is to identify how much memory a container currently consumes.

List running containers:

```bash
docker ps
```

Display resource statistics:

```bash
docker stats
```

Example:

```text
CONTAINER ID   NAME       CPU %   MEM USAGE / LIMIT     MEM %
a1b2c3d4e5f6   app        12.5%   420MiB / 512MiB       82.03%
b2c3d4e5f6g7   database    8.2%   1.2GiB / 2GiB         60.00%
```

Inspect a specific container:

```bash
docker stats app
```

Display a single snapshot:

```bash
docker stats --no-stream
```

Monitor all containers:

```bash
docker stats --all
```

Use these commands to identify containers with unusually high memory consumption.

# 🗁 Inspect Container Memory Configuration

Check the configured memory limit:

```bash
docker inspect \
  --format '{{.HostConfig.Memory}}' \
  app
```

Check the memory reservation:

```bash
docker inspect \
  --format '{{.HostConfig.MemoryReservation}}' \
  app
```

Check the memory and swap configuration:

```bash
docker inspect \
  --format 'Memory={{.HostConfig.Memory}} MemorySwap={{.HostConfig.MemorySwap}}' \
  app
```

A value of `0` for a memory setting generally means that no explicit limit was configured through that option.

Inspect the full container configuration:

```bash
docker inspect app
```

Check whether the container has an appropriate memory limit for its workload.

# 🗁 Fix Container Out-Of-Memory Errors

An Out-Of-Memory event occurs when the system cannot satisfy memory requirements under the applicable memory constraints.

Inspect the container state:

```bash
docker inspect \
  --format '{{.State.Status}} {{.State.OOMKilled}} {{.State.ExitCode}}' \
  app
```

A result such as:

```text
exited true 137
```

may indicate that the container was terminated following an OOM kill.

However, exit code `137` alone does not prove an OOM event. It can also result from a process receiving `SIGKILL`.

Check kernel logs on Linux:

```bash
sudo journalctl -k | grep -i -E 'oom|out of memory|killed process'
```

Alternatively:

```bash
sudo dmesg -T | grep -i -E 'oom|out of memory|killed process'
```

Check Docker events:

```bash
docker events --filter container=app
```

Inspect container logs:

```bash
docker logs --tail 100 app
```

Possible solutions:

* Increase the container memory limit when justified.
* Reduce application memory consumption.
* Identify memory leaks.
* Optimize database queries.
* Reduce excessive caching.
* Limit worker and process counts.
* Configure application runtime memory settings.
* Monitor host memory availability.

Do not simply increase the memory limit without identifying the underlying cause.

# 🗁 Increase Container Memory Limit

If the application legitimately requires more memory, recreate the container with an appropriate limit.

Example:

```bash
docker rm -f app
```

Start it with a larger memory allowance:

```bash
docker run -d \
  --name app \
  --memory=1g \
  my-app:latest
```

For a running production container, use an appropriate deployment or maintenance procedure rather than removing it blindly.

For a new deployment, verify the configured limit:

```bash
docker inspect \
  --format '{{.HostConfig.Memory}}' \
  app
```

Choose a limit based on:

* Application baseline memory usage.
* Peak workload requirements.
* Runtime overhead.
* Number of worker processes.
* Host memory capacity.
* Memory requirements of other containers.

A container limit should leave sufficient memory for the host and other workloads.

# 🗁 Configure Memory Reservation

Memory reservation provides a soft memory allocation target.

Example:

```bash
docker run -d \
  --name app \
  --memory=1g \
  --memory-reservation=512m \
  my-app:latest
```

Here:

* Maximum memory limit: 1 GiB.
* Memory reservation: 512 MiB.

Memory reservation is not a guaranteed allocation of physical memory.

It influences memory management under applicable pressure conditions but does not replace the hard memory limit.

Use reservations when you want to express expected memory requirements while retaining an upper bound.

# 🗁 Understand Memory and Swap Configuration

Docker supports memory and swap configuration on Linux systems.

The `--memory` option limits memory usage.

The `--memory-swap` option controls the combined memory and swap allowance.

Example:

```bash
docker run -d \
  --name app \
  --memory=512m \
  --memory-swap=1g \
  my-app:latest
```

This configures:

* Memory limit: 512 MiB.
* Combined memory and swap limit: 1 GiB.
* Potential additional swap allowance: 512 MiB.

If `--memory-swap` is set equal to `--memory`, additional swap usage is disabled for the container.

If `--memory-swap` is omitted, Docker's default behavior depends on the host and daemon configuration.

Inspect host swap:

```bash
free -h
```

Inspect swap devices:

```bash
swapon --show
```

Inspect memory and swap statistics:

```bash
vmstat 1
```

Excessive swapping can significantly reduce application performance.

Swap should not be treated as a substitute for sufficient physical memory.

# 🗁 Fix Host Memory Exhaustion

A container may experience memory problems because the host itself is running out of available memory.

Inspect host memory:

```bash
free -h
```

Example:

```text
               total        used        free      shared  buff/cache   available
Mem:            16Gi        13Gi       500Mi       300Mi        2.5Gi        2.1Gi
Swap:            4Gi        1.2Gi       2.8Gi
```

Inspect processes consuming memory:

```bash
ps aux --sort=-%mem | head -20
```

Use `top`:

```bash
top
```

Use `htop` if installed:

```bash
htop
```

Inspect container resource consumption:

```bash
docker stats
```

Potential solutions:

* Stop unnecessary workloads.
* Reduce excessive application memory consumption.
* Adjust container memory limits.
* Increase host RAM when required.
* Optimize database memory settings.
* Reduce unnecessary background processes.
* Investigate memory leaks.
* Review memory reservations and workload placement.

Do not assume that a container is responsible for all host memory consumption.

# 🗁 Identify Memory Leaks

A memory leak occurs when an application retains memory that it no longer needs.

Over time, memory consumption increases even when the workload remains relatively stable.

Common causes include:

* Unreleased object references.
* Unbounded caches.
* Event listeners that are never removed.
* Growing in-memory collections.
* Unclosed resources.
* Background tasks retaining objects.
* Improper connection management.
* Native memory leaks.

Monitor memory over time:

```bash
docker stats app
```

Capture periodic measurements:

```bash
while true; do
  docker stats --no-stream app
  sleep 10
done
```

Compare memory usage against application activity.

A steadily increasing memory trend under a stable workload may indicate a leak.

Investigate using the language-specific profiling tools available for the application.

# 🗁 Troubleshoot Node.js Memory Problems

Node.js applications use V8 heap memory along with native and external memory allocations.

Inspect the Node.js process:

```bash
docker exec app ps aux
```

Use Node.js runtime memory statistics inside the application:

```javascript
const memory = process.memoryUsage();

console.log({
  rss: memory.rss,
  heapTotal: memory.heapTotal,
  heapUsed: memory.heapUsed,
  external: memory.external,
  arrayBuffers: memory.arrayBuffers
});
```

Important metrics:

| Metric | Meaning |
|---|---|
| `rss` | Total resident memory used by the process |
| `heapTotal` | Total allocated V8 heap |
| `heapUsed` | Memory currently used by the V8 heap |
| `external` | Memory associated with native objects managed outside the V8 heap |
| `arrayBuffers` | Memory used by ArrayBuffers and related buffers |

Inspect the Node.js heap limit:

```bash
node -e "console.log(require('v8').getHeapStatistics().heap_size_limit)"
```

Configure a larger V8 old-space limit when the workload genuinely requires it:

```bash
node --max-old-space-size=1024 server.js
```

This sets the V8 old-space limit to approximately 1024 MiB.

The option does not limit the entire Node.js process. Total process memory can exceed the V8 heap limit.

Ensure the container's memory limit accounts for native allocations, buffers, child processes, and runtime overhead.

# 🗁 Troubleshoot Java Memory Problems

Java applications use heap and non-heap memory.

Common memory-related problems include:

* `java.lang.OutOfMemoryError`.
* Heap exhaustion.
* Excessive garbage collection.
* Metaspace exhaustion.
* Direct buffer memory exhaustion.
* Thread creation failures.

Inspect Java processes:

```bash
docker exec app jps -lv
```

Inspect heap usage:

```bash
docker exec app jcmd <PID> GC.heap_info
```

Inspect JVM flags:

```bash
docker exec app jcmd <PID> VM.flags
```

Configure JVM memory:

```bash
java \
  -Xms256m \
  -Xmx768m \
  -jar application.jar
```

Here:

* `-Xms256m` sets the initial heap size.
* `-Xmx768m` sets the maximum heap size.

The JVM also needs memory for metaspace, thread stacks, direct buffers, garbage collector structures, and native allocations.

Do not set the Java heap equal to the entire container memory limit.

Leave sufficient memory for non-heap usage and operating system overhead.

# 🗁 Troubleshoot Python Memory Problems

Python applications may consume excessive memory because of:

* Large in-memory data structures.
* Unbounded caches.
* Large file processing.
* Excessive worker processes.
* Retained object references.
* Dataframe operations.
* Memory-intensive machine learning workloads.

Inspect the process:

```bash
docker exec app ps aux
```

Use Python's `tracemalloc` module to identify Python allocation patterns:

```python
import tracemalloc

tracemalloc.start()

# Execute the application workload here.

snapshot = tracemalloc.take_snapshot()

for statistic in snapshot.statistics("lineno")[:10]:
    print(statistic)
```

Monitor memory usage at the container level:

```bash
docker stats app
```

Potential solutions:

* Process large datasets in chunks.
* Avoid loading unnecessary data into memory.
* Release references to unused objects.
* Limit worker process counts.
* Use streaming file processing.
* Investigate caching behavior.
* Profile native extensions separately when necessary.

`tracemalloc` primarily tracks Python memory allocations and does not account for every native allocation.

# 🗁 Fix Docker Compose Memory Limit Problems

Docker Compose supports resource configuration, although the exact supported fields and enforcement behavior depend on the Compose implementation and deployment mode.

For regular Docker Compose deployments, an example service configuration is:

```yaml
services:
  app:
    image: my-app:latest
    mem_limit: 512m
    mem_reservation: 256m
```

Validate the configuration:

```bash
docker compose config
```

Recreate the service:

```bash
docker compose up -d --force-recreate app
```

Verify the effective container memory limit:

```bash
docker inspect \
  --format '{{.HostConfig.Memory}}' \
  app
```

For Docker Swarm deployments, service resource limits use deploy configuration:

```yaml
services:
  app:
    image: my-app:latest
    deploy:
      resources:
        limits:
          memory: 512M
        reservations:
          memory: 256M
```

Deploy the stack:

```bash
docker stack deploy -c compose.yaml my-stack
```

Verify service configuration:

```bash
docker service inspect my-stack_app
```

Do not assume that a Compose `deploy` resource section is enforced identically by every Compose implementation and deployment mode.

Always inspect the effective resource configuration.

# 🗁 Inspect Linux cgroup Memory Usage

Linux cgroups account for and enforce resource limits.

Docker commonly uses cgroup v2 on modern Linux systems, although cgroup v1 is also found in older environments.

Identify the cgroup version:

```bash
stat -fc %T /sys/fs/cgroup
```

A result of:

```text
cgroup2fs
```

indicates cgroup v2.

For cgroup v2, inspect the container's cgroup location:

```bash
docker inspect \
  --format '{{.State.Pid}}' \
  app
```

Find its cgroup membership:

```bash
PID=$(docker inspect --format '{{.State.Pid}}' app)
cat "/proc/$PID/cgroup"
```

Locate the corresponding cgroup directory under `/sys/fs/cgroup`.

Common cgroup v2 files include:

| File | Purpose |
|---|---|
| `memory.current` | Current memory usage |
| `memory.max` | Maximum memory limit |
| `memory.high` | Memory pressure threshold |
| `memory.events` | Memory limit and OOM event counters |
| `memory.stat` | Detailed memory statistics |
| `memory.swap.current` | Current swap usage |
| `memory.swap.max` | Maximum swap usage |

Inspect the relevant files:

```bash
cat memory.current
cat memory.max
cat memory.events
cat memory.stat
```

For cgroup v1, memory accounting commonly uses files such as:

```text
memory.usage_in_bytes
memory.limit_in_bytes
memory.failcnt
memory.stat
```

The exact location depends on the system's cgroup mount configuration.

These files provide more detailed information than application-level memory metrics alone.

# 🗁 Inspect Docker OOM Events

Docker can report container state changes and OOM-related events.

Inspect events:

```bash
docker events \
  --filter container=app
```

Inspect the container's OOM status:

```bash
docker inspect \
  --format '{{.State.OOMKilled}}' \
  app
```

Inspect kernel messages:

```bash
sudo journalctl -k --since "1 hour ago" | grep -i oom
```

For cgroup v2, inspect the `memory.events` file.

Example:

```text
low 0
high 0
max 12
oom 1
oom_kill 1
oom_group_kill 0
```

These counters help identify memory pressure and OOM activity.

A nonzero OOM counter indicates that an OOM-related event occurred in the cgroup.

Correlate the event with container logs and application metrics to identify the process and workload responsible.

# 🗁 Understand the Docker OOM Killer

The Linux kernel may terminate processes when memory cannot be allocated within the applicable constraints.

Docker also provides OOM-related configuration.

Example:

```bash
docker run -d \
  --name app \
  --memory=512m \
  my-app:latest
```

Inspect OOM-related settings:

```bash
docker inspect \
  --format 'OOMKilled={{.State.OOMKilled}} OOMScoreAdj={{.HostConfig.OomScoreAdj}} OOMKillDisable={{.HostConfig.OomKillDisable}}' \
  app
```

Avoid disabling OOM killing as a routine solution.

Disabling container OOM killing without sufficient protection can contribute to host-wide memory exhaustion.

Prefer appropriate memory limits, monitoring, and application-level memory optimization.

# 🗁 Fix Memory Problems Caused by Excessive Caching

Applications often cache data to improve response time.

However, unbounded caches can consume excessive memory.

Investigate:

* Cache size.
* Cache eviction policy.
* Cache expiration.
* Number of cached objects.
* Duplicate cache entries.
* Per-process cache allocation.

For example, an application should avoid maintaining an unlimited in-memory collection of user sessions or API responses.

Use bounded caches with suitable expiration and eviction policies.

Where appropriate, move large or shared caches to an external service such as Redis.

Monitor both application cache metrics and container memory usage.

# 🗁 Fix Memory Problems Caused by Excessive Worker Processes

Applications may create multiple worker processes to handle concurrent requests or background jobs.

Each worker can consume additional memory.

For example:

```bash
worker-processes=8
```

If each worker consumes approximately 200 MiB, eight workers can consume a substantial amount of memory before accounting for the main process and other overhead.

Reduce worker counts when memory consumption is excessive.

For web applications, consider:

* Request concurrency.
* Worker process count.
* Thread count.
* Background job concurrency.
* Database connection pool size.
* Per-worker memory usage.

Choose concurrency settings according to the container's memory capacity and expected workload.

# 🗁 Fix Container Memory Problems in Databases

Database containers can consume significant memory for:

* Buffer pools.
* Query execution.
* Connection handling.
* Sort and join operations.
* Cache management.
* Background maintenance.
* Temporary operations.

Inspect database logs:

```bash
docker logs database
```

Inspect memory usage:

```bash
docker stats database
```

For PostgreSQL, inspect memory-related configuration:

```sql
SHOW shared_buffers;
SHOW work_mem;
SHOW maintenance_work_mem;
SHOW max_connections;
```

For MySQL or MariaDB, inspect relevant settings:

```sql
SHOW VARIABLES LIKE 'innodb_buffer_pool_size';
SHOW VARIABLES LIKE 'max_connections';
SHOW VARIABLES LIKE 'tmp_table_size';
SHOW VARIABLES LIKE 'max_heap_table_size';
```

Database memory settings must be planned together.

For example, PostgreSQL `work_mem` can be used by multiple query operations and concurrent sessions. Setting it too high may produce substantial aggregate memory consumption.

Likewise, MySQL connection and buffer settings can increase total memory requirements.

Do not increase every database cache setting simply because the container is experiencing memory pressure.

# 🗁 Fix Memory Problems Caused by Large File Processing

Applications may consume excessive memory when loading large files entirely into memory.

For example:

```python
with open("large-file.csv", "r") as file:
    content = file.read()
```

This approach can allocate substantial memory for large files.

Use streaming or chunk-based processing:

```python
with open("large-file.csv", "r") as file:
    for line in file:
        process(line)
```

For large datasets, use appropriate chunking and streaming APIs.

Also review:

* File upload size limits.
* Concurrent file processing.
* Image and video processing.
* Compression and decompression.
* Temporary data retention.

# 🗁 Monitor Container Memory Over Time

A single memory snapshot cannot reveal long-term behavior.

Use periodic monitoring:

```bash
while true; do
  date
  docker stats --no-stream app
  sleep 30
done
```

For production environments, consider monitoring tools such as:

* Prometheus.
* Grafana.
* cAdvisor.
* Docker Engine metrics.
* Application Performance Monitoring platforms.

Monitor:

* Current memory usage.
* Memory limit.
* Memory utilization percentage.
* Memory growth rate.
* OOM events.
* Restart count.
* Application heap usage.
* Host available memory.

Create alerts when memory usage approaches a defined operational threshold.

A threshold such as 80% may be useful as an initial alerting example, but the actual threshold should reflect workload behavior and available headroom.

# 🗁 Troubleshoot Docker Container Memory Problems

```mermaid
flowchart TD
    A["Container Memory Problem"] --> B["Inspect Docker Stats"]
    B --> C["Check Container Memory Limit"]
    C --> D["Inspect Container State and Logs"]
    D --> E{"OOM Event Detected?"}
    E -->|Yes| F["Check cgroup Events and Kernel Logs"]
    E -->|No| G["Inspect Application Memory Usage"]
    F --> H["Check Host Memory Availability"]
    G --> I{"Memory Usage Increasing?"}
    I -->|Yes| J["Investigate Memory Leak or Unbounded Cache"]
    I -->|No| K["Review Workload and Resource Requirements"]
    H --> L["Adjust Limits or Reduce Host Pressure"]
    J --> M["Optimize Application"]
    K --> M
    L --> M
    M --> N["Monitor Memory Under Normal Workload"]
    N --> O["Verify Stability"]
```

# 🗁 Common Docker Memory Errors

| Error or symptom | Possible cause |
|---|---|
| `OOMKilled=true` | Container process was killed due to an OOM event |
| Exit code `137` | Process received `SIGKILL`; OOM is one possible cause |
| `java.lang.OutOfMemoryError` | JVM memory allocation failure |
| `JavaScript heap out of memory` | V8 heap exhaustion |
| `MemoryError` | Python memory allocation failure |
| Container repeatedly restarts | Application crashes or resource pressure |
| High memory usage | Large workload, caching, or memory leak |
| Host becomes unresponsive | Host-wide memory exhaustion |
| Slow application response | Memory pressure or excessive swapping |
| Database process terminates | Database memory exhaustion or OOM handling |

# 🗁 Best Practices

* Set appropriate memory limits for production containers.
* Use memory reservations where supported and appropriate.
* Monitor container and host memory separately.
* Investigate memory leaks instead of repeatedly increasing limits.
* Configure application runtime memory according to container capacity.
* Avoid setting JVM heap equal to the container memory limit.
* Account for Node.js native memory and external buffers.
* Configure database memory settings carefully.
* Limit worker and background job concurrency.
* Use bounded caches.
* Process large files and datasets in chunks.
* Monitor OOM events and container restarts.
* Maintain sufficient memory headroom for the host.
* Avoid disabling OOM protection without a specific, justified design.
* Load-test applications under realistic workloads.
* Document memory requirements and operational thresholds.

# 🗁 Verification Checklist

After resolving a Docker container memory problem, verify:

* [ ] Container memory usage is understood.
* [ ] Memory limits are appropriate.
* [ ] Memory reservations are configured where needed.
* [ ] Swap configuration is understood.
* [ ] Host memory availability is sufficient.
* [ ] No unexpected OOM events occur.
* [ ] Application memory usage is stable.
* [ ] Memory leaks have been investigated.
* [ ] Runtime heap settings are appropriate.
* [ ] Database memory settings are appropriate.
* [ ] Worker and process counts are controlled.
* [ ] Caches have appropriate limits.
* [ ] Large file processing is memory-efficient.
* [ ] Monitoring and alerting are configured.
* [ ] The application remains stable under expected workload.

# 🗁 Summary

Docker container memory problems commonly result from memory leaks, excessive caching, large workloads, insufficient memory limits, or host memory pressure.

A reliable troubleshooting process is:

1. Inspect container memory usage with `docker stats`.
2. Check configured memory limits.
3. Inspect container state and OOM status.
4. Review Docker events and kernel logs.
5. Examine application-specific memory metrics.
6. Check host memory and swap availability.
7. Investigate leaks, caches, and concurrency.
8. Adjust memory limits and runtime settings.
9. Monitor the application under realistic workloads.

The objective is to maintain predictable memory consumption while ensuring that containers have sufficient resources to operate reliably without exhausting host memory.

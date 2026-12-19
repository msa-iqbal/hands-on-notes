# Docker Container CPU Problems

Docker container CPU problems occur when a container consumes excessive processing resources, reaches its configured CPU limit, or cannot obtain enough CPU time to handle its workload efficiently.

Common symptoms include:

* Application response times increase.
* Containers become slow or unresponsive.
* CPU utilization remains consistently high.
* Background jobs take longer to complete.
* Database queries become slower.
* API requests experience increased latency.
* Containers compete for available CPU resources.
* Applications experience request timeouts.
* Host system performance deteriorates.
* Multiple containers compete for CPU capacity.

Common causes include:

* Inefficient application code.
* Infinite loops or excessive computation.
* Excessive worker processes.
* High request concurrency.
* CPU-intensive background tasks.
* Inefficient database queries.
* Incorrect CPU limits.
* CPU throttling.
* Host resource contention.
* Poorly configured thread pools.

This document explains how to diagnose, troubleshoot, and optimize CPU consumption in Docker containers.

# 🗁 Understand Docker CPU Management

Docker uses Linux control groups (cgroups) to manage and account for container CPU resources.

CPU management includes:

* CPU time allocation.
* CPU quotas.
* CPU shares or weights.
* CPU affinity.
* CPU set restrictions.
* CPU throttling.

Unlike memory limits, CPU limits generally restrict how much processing time a container can consume rather than terminating the container when it reaches the limit.

For example, a container configured with a CPU limit of one CPU can consume approximately one CPU's worth of processing capacity over time.

# 🗁 Understand CPU Usage

CPU utilization represents the amount of processing capacity consumed by a process or container.

A system with four logical CPUs has approximately four CPUs' worth of processing capacity.

Depending on the monitoring tool, container CPU utilization may be displayed relative to one CPU or normalized across the host's available CPUs.

Docker's `docker stats` reports CPU usage as a percentage that can exceed 100% when a container uses multiple CPU cores.

For example:

| CPU usage | Interpretation |
|---|---|
| 25% | Approximately one-quarter of one CPU |
| 100% | Approximately one fully utilized CPU |
| 200% | Approximately two fully utilized CPUs |
| 400% | Approximately four fully utilized CPUs |

Actual interpretation depends on the host CPU capacity and monitoring method.

# 🗁 Inspect Container CPU Usage

Start by identifying containers consuming excessive CPU resources.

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
CONTAINER ID   NAME       CPU %   MEM USAGE / LIMIT
a1b2c3d4e5f6   app        185.5%  420MiB / 1GiB
b2c3d4e5f6g7   database    42.3%  1.2GiB / 2GiB
```

The application container is consuming approximately 1.85 CPUs' worth of processing capacity.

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

Use these commands to identify CPU-intensive workloads.

# 🗁 Inspect Container CPU Configuration

Inspect the container's CPU settings:

```bash
docker inspect app
```

Display CPU quota:

```bash
docker inspect \
  --format '{{.HostConfig.CpuQuota}}' \
  app
```

Display CPU period:

```bash
docker inspect \
  --format '{{.HostConfig.CpuPeriod}}' \
  app
```

Display configured CPU shares:

```bash
docker inspect \
  --format '{{.HostConfig.CpuShares}}' \
  app
```

Display CPU affinity:

```bash
docker inspect \
  --format '{{.HostConfig.CpusetCpus}}' \
  app
```

Inspect the complete CPU configuration:

```bash
docker inspect \
  --format 'NanoCPUs={{.HostConfig.NanoCpus}} Quota={{.HostConfig.CpuQuota}} Period={{.HostConfig.CpuPeriod}} Shares={{.HostConfig.CpuShares}} Cpuset={{.HostConfig.CpusetCpus}}' \
  app
```

Check whether the container has an explicit CPU restriction.

# 🗁 Fix Excessive CPU Usage

Excessive CPU usage may result from inefficient application behavior or unusually high workload demand.

Inspect container processes:

```bash
docker top app
```

Display process information:

```bash
docker exec app ps aux
```

Sort processes by CPU usage:

```bash
docker exec app \
  sh -c 'ps -eo pid,ppid,comm,%cpu,%mem --sort=-%cpu | head -20'
```

Inspect application logs:

```bash
docker logs --tail 100 app
```

Look for:

* Repeated background operations.
* Infinite loops.
* Excessive retry attempts.
* High request concurrency.
* Repeated database queries.
* Unnecessary scheduled tasks.
* Excessive logging.
* CPU-intensive data processing.

Potential solutions:

* Optimize inefficient code.
* Reduce unnecessary processing.
* Limit worker concurrency.
* Optimize database queries.
* Reduce excessive polling.
* Improve caching.
* Schedule CPU-intensive tasks appropriately.
* Scale workloads when necessary.

# 🗁 Identify CPU-Intensive Processes

A container may contain several processes, but only one process may be responsible for excessive CPU consumption.

Inspect running processes:

```bash
docker exec app ps aux
```

Use `top`:

```bash
docker exec -it app top
```

If `top` is unavailable, use the host's process inspection tools:

```bash
docker top app
```

On the Docker host:

```bash
top
```

Or:

```bash
htop
```

Identify:

* Process ID.
* CPU percentage.
* Memory consumption.
* Process state.
* Command name.
* Parent process.

If a single process consistently consumes excessive CPU, investigate that process before changing the container's resource limits.

# 🗁 Fix CPU Limits

Docker allows CPU limits to restrict the processing capacity available to a container.

Use `--cpus` to define the maximum CPU capacity.

Example:

```bash
docker run -d \
  --name app \
  --cpus="1.5" \
  my-app:latest
```

This limits the container to approximately 1.5 CPUs' worth of processing capacity.

Another example:

```bash
docker run -d \
  --name app \
  --cpus="2" \
  my-app:latest
```

This allows the container to consume up to approximately two CPUs' worth of processing capacity.

Inspect the configured limit:

```bash
docker inspect \
  --format '{{.HostConfig.NanoCpus}}' \
  app
```

CPU limits should be based on expected workload and available host capacity.

# 🗁 Understand CPU Quota and Period

Docker implements CPU limits through CPU quota and period settings on supported Linux systems.

Example:

```bash
docker run -d \
  --name app \
  --cpu-period=100000 \
  --cpu-quota=150000 \
  my-app:latest
```

Here:

* CPU period: 100,000 microseconds.
* CPU quota: 150,000 microseconds.
* Effective CPU capacity: approximately 1.5 CPUs.

The relationship is:

$$
\text{CPU Capacity} =
\frac{\text{CPU Quota}}{\text{CPU Period}}
$$

For example:

$$
\frac{150000}{100000} = 1.5
$$

A container may be throttled when it exhausts its CPU quota during a scheduling period.

Use `--cpus` when possible because it provides a simpler way to express the intended CPU limit.

# 🗁 Understand CPU Throttling

CPU throttling occurs when a container reaches its configured CPU quota and must wait for another scheduling period before receiving additional CPU time.

Symptoms include:

* High application latency.
* Slow background processing.
* Inconsistent response times.
* CPU usage remaining near the configured limit.
* Increased request queue lengths.

Inspect CPU statistics:

```bash
docker stats app
```

On Linux with cgroup v2, inspect the container's cgroup configuration.

Get the container process ID:

```bash
PID=$(docker inspect --format '{{.State.Pid}}' app)
```

Inspect its cgroup membership:

```bash
cat "/proc/$PID/cgroup"
```

Locate the corresponding directory under:

```text
/sys/fs/cgroup/
```

Inspect CPU statistics:

```bash
cat cpu.stat
```

Important cgroup v2 fields include:

| Field | Description |
|---|---|
| `usage_usec` | Total CPU time consumed |
| `user_usec` | CPU time spent in user mode |
| `system_usec` | CPU time spent in kernel mode |
| `nr_periods` | Number of enforcement periods |
| `nr_throttled` | Number of periods in which throttling occurred |
| `throttled_usec` | Total throttled time |

A growing `nr_throttled` value indicates that the workload is encountering CPU quota enforcement.

Correlate throttling metrics with application latency before changing limits.

# 🗁 Increase CPU Allocation

If a container has an unnecessarily restrictive CPU limit, increase its allocation.

For a newly created container:

```bash
docker run -d \
  --name app \
  --cpus="2" \
  my-app:latest
```

For an existing container, Docker supports updating CPU resource constraints with `docker update`.

Example:

```bash
docker update \
  --cpus="2" \
  app
```

Verify the updated configuration:

```bash
docker inspect \
  --format '{{.HostConfig.NanoCpus}}' \
  app
```

Increasing CPU allocation does not necessarily improve application performance if the workload is limited by:

* Database latency.
* Network latency.
* Disk I/O.
* Lock contention.
* External API response times.
* Single-threaded execution.

Measure application performance before and after changing the limit.

# 🗁 Understand CPU Shares

CPU shares define relative CPU scheduling weight when multiple containers compete for CPU resources.

Example:

```bash
docker run -d \
  --name app \
  --cpu-shares=1024 \
  my-app:latest
```

Another container:

```bash
docker run -d \
  --name background-worker \
  --cpu-shares=512 \
  my-worker:latest
```

When both containers compete for CPU time under the applicable scheduler, the first container receives a higher relative weight.

Important points:

* CPU shares are relative weights.
* They are not fixed CPU reservations.
* They do not independently define a maximum CPU limit.
* Their effect depends on CPU contention.

Use CPU quotas or `--cpus` when a hard CPU ceiling is required.

Use CPU shares when relative priority under contention is the intended behavior.

# 🗁 Configure CPU Affinity

CPU affinity restricts a container to specific CPU cores.

Example:

```bash
docker run -d \
  --name app \
  --cpuset-cpus="0,1" \
  my-app:latest
```

This restricts the container to logical CPU IDs 0 and 1.

Restrict it to one CPU:

```bash
docker run -d \
  --name app \
  --cpuset-cpus="0" \
  my-app:latest
```

Inspect available CPUs on Linux:

```bash
lscpu
```

Display CPU information:

```bash
nproc
```

Inspect the configured CPU set:

```bash
docker inspect \
  --format '{{.HostConfig.CpusetCpus}}' \
  app
```

CPU affinity can be useful for workload isolation and specialized performance tuning.

However, restricting a container to too few CPUs can increase contention and reduce application throughput.

# 🗁 Fix CPU Problems Caused by Excessive Worker Processes

Applications frequently create multiple workers to handle concurrent tasks.

Each worker may consume CPU resources.

For example, a web application with too many worker processes can compete for available CPU capacity.

Review:

* Worker process count.
* Thread count.
* Request concurrency.
* Background job concurrency.
* Database connection pool size.
* Task queue configuration.

Example Node.js application:

```javascript
const os = require("node:os");

console.log("Available CPUs:", os.availableParallelism?.() ?? os.cpus().length);
```

Use the result as an input to application configuration rather than assuming every container should create a worker for every host CPU.

The host may have many CPUs while the container has a much smaller CPU quota or CPU set.

Configure worker counts according to the container's effective CPU allocation.

# 🗁 Troubleshoot Node.js CPU Problems

Node.js applications may experience high CPU usage because of:

* Infinite loops.
* Synchronous blocking operations.
* Excessive JSON processing.
* Large regular expression operations.
* Inefficient algorithms.
* Excessive logging.
* CPU-intensive calculations.

Inspect the process:

```bash
docker exec app ps aux
```

Use Node.js profiling tools to identify CPU-intensive functions.

Start the application with CPU profiling:

```bash
node --cpu-prof server.js
```

After the application exits, Node.js generates a CPU profile file.

Analyze the profile using Chrome DevTools or another compatible profiling tool.

Avoid performing expensive synchronous operations on the event loop when they can be moved to worker threads or background processing.

For CPU-intensive tasks, consider:

* Worker threads.
* Separate worker containers.
* Efficient algorithms.
* Batching.
* Caching.
* Reduced unnecessary computation.

# 🗁 Troubleshoot Python CPU Problems

Python applications may consume excessive CPU because of:

* Infinite loops.
* Inefficient algorithms.
* Excessive serialization.
* Large data transformations.
* Unnecessary polling.
* Excessive process creation.
* CPU-intensive data processing.

Inspect processes:

```bash
docker exec app ps aux
```

Use Python's profiling module:

```bash
python -m cProfile -o profile.out app.py
```

Analyze the profile:

```bash
python -m pstats profile.out
```

Inside the interactive statistics interface, useful commands include:

```text
sort cumulative
stats 20
```

Use profiling results to identify functions consuming the most execution time.

Potential improvements:

* Optimize algorithms.
* Avoid repeated calculations.
* Use efficient data structures.
* Batch operations.
* Reduce unnecessary loops.
* Use asynchronous I/O for I/O-bound workloads.
* Use multiprocessing or native extensions for appropriate CPU-bound workloads.

Python's Global Interpreter Lock affects conventional CPython threading for CPU-bound Python bytecode. Additional threads do not automatically provide parallel execution of Python code across multiple CPU cores.

# 🗁 Troubleshoot Java CPU Problems

Java applications may consume excessive CPU because of:

* Garbage collection overhead.
* Excessive thread activity.
* Busy loops.
* Inefficient algorithms.
* High request concurrency.
* Lock contention.
* Repeated object creation.
* Excessive background processing.

Inspect Java processes:

```bash
docker exec app jps -lv
```

Inspect thread activity:

```bash
docker exec app jcmd <PID> Thread.print
```

Check garbage collection information:

```bash
docker exec app jcmd <PID> GC.heap_info
```

Use Java Flight Recorder when available:

```bash
docker exec app \
  jcmd <PID> JFR.start name=cpu-troubleshooting duration=60s filename=/tmp/app.jfr
```

Retrieve the recording:

```bash
docker cp app:/tmp/app.jfr ./app.jfr
```

Analyze the recording using Java Mission Control.

Investigate:

* CPU-intensive methods.
* Garbage collection frequency.
* Thread scheduling.
* Lock contention.
* Excessive object allocation.

Optimize the application before increasing CPU limits without evidence.

# 🗁 Fix CPU Problems Caused by Inefficient Database Queries

Database workloads can consume substantial CPU resources.

Common causes include:

* Missing indexes.
* Full table scans.
* Inefficient joins.
* Large sorting operations.
* Poor query plans.
* Excessive concurrent queries.
* Unnecessary repeated queries.

For PostgreSQL:

```sql
EXPLAIN ANALYZE
SELECT *
FROM users
WHERE email = 'user@example.com';
```

For MySQL:

```sql
EXPLAIN
SELECT *
FROM users
WHERE email = 'user@example.com';
```

Investigate:

* Query execution plans.
* Index usage.
* Rows scanned.
* Sorting operations.
* Join strategies.
* Query frequency.
* Concurrent workload.

Use appropriate indexes and query optimization techniques.

Avoid assuming that database CPU consumption should be solved by increasing the CPU limit alone.

# 🗁 Fix CPU Problems Caused by Excessive Logging

High-volume logging can consume CPU resources.

Possible causes include:

* Logging every request.
* Excessive debug logging.
* Large object serialization.
* Repeated formatting operations.
* Synchronous logging.
* High-volume error messages.

Inspect container logs:

```bash
docker logs --tail 100 app
```

Check log size:

```bash
docker inspect \
  --format '{{.LogPath}}' \
  app
```

Inspect the resulting path on the host:

```bash
sudo ls -lh /path/to/container-log-file
```

Potential improvements:

* Use appropriate log levels.
* Avoid unnecessary debug logging in production.
* Reduce repeated messages.
* Use structured logging efficiently.
* Avoid expensive object serialization.
* Use asynchronous logging where appropriate.
* Configure log rotation.

Example Docker logging configuration:

```bash
docker run -d \
  --name app \
  --log-driver=json-file \
  --log-opt max-size=10m \
  --log-opt max-file=3 \
  my-app:latest
```

Log rotation primarily controls storage growth, but reducing unnecessary logging can also lower application and logging-driver overhead.

# 🗁 Fix CPU Problems Caused by Excessive Polling

Applications may repeatedly poll databases, APIs, or internal services even when no new work is available.

Example of inefficient polling:

```javascript
while (true) {
  checkForUpdates();
}
```

This can consume excessive CPU when the loop has no appropriate waiting mechanism.

Use a controlled polling interval:

```javascript
async function poll() {
  await checkForUpdates();

  setTimeout(poll, 5000);
}

poll();
```

For production applications, consider:

* Event-driven processing.
* Message queues.
* Webhooks.
* Appropriate polling intervals.
* Exponential backoff.
* Cancellation and shutdown handling.

Avoid uncontrolled retry loops.

# 🗁 Fix Docker Compose CPU Configuration

Docker Compose supports CPU resource configuration for regular Compose deployments.

Example:

```yaml
services:
  app:
    image: my-app:latest
    cpus: 1.5
    cpu_shares: 1024
```

The `cpus` setting defines a CPU limit.

The `cpu_shares` setting defines relative scheduling weight under contention.

Validate the configuration:

```bash
docker compose config
```

Recreate the service:

```bash
docker compose up -d --force-recreate app
```

Verify the effective CPU configuration:

```bash
docker inspect \
  --format 'NanoCPUs={{.HostConfig.NanoCpus}} CpuShares={{.HostConfig.CpuShares}}' \
  app
```

For Docker Swarm deployments, use deployment resource constraints:

```yaml
services:
  app:
    image: my-app:latest
    deploy:
      resources:
        limits:
          cpus: "1.5"
        reservations:
          cpus: "0.5"
```

Deploy the stack:

```bash
docker stack deploy -c compose.yaml my-stack
```

Inspect service configuration:

```bash
docker service inspect my-stack_app
```

The enforcement of Compose resource settings depends on the deployment mode and implementation. Always inspect the effective runtime configuration.

# 🗁 Inspect Linux cgroup CPU Statistics

Linux cgroups provide detailed CPU accounting and control.

On cgroup v2 systems, identify the container process ID:

```bash
PID=$(docker inspect --format '{{.State.Pid}}' app)
```

Inspect its cgroup membership:

```bash
cat "/proc/$PID/cgroup"
```

Locate the corresponding directory under:

```text
/sys/fs/cgroup/
```

Important cgroup v2 files include:

| File | Purpose |
|---|---|
| `cpu.stat` | CPU usage and throttling statistics |
| `cpu.max` | CPU quota and period |
| `cpu.weight` | Relative CPU scheduling weight |
| `cpuset.cpus` | Allowed CPU list |
| `cpuset.cpus.effective` | Effective CPU list |

Inspect CPU statistics:

```bash
cat cpu.stat
```

Inspect CPU quota:

```bash
cat cpu.max
```

Example:

```text
150000 100000
```

This represents a quota of 150,000 microseconds per 100,000-microsecond period, equivalent to approximately 1.5 CPUs.

Inspect CPU weight:

```bash
cat cpu.weight
```

For cgroup v1, commonly used files include:

```text
cpu.stat
cpu.cfs_quota_us
cpu.cfs_period_us
cpu.shares
```

The exact file locations depend on the host's cgroup mount configuration.

# 🗁 Understand CPU Load and CPU Utilization

CPU utilization and system load average are different metrics.

CPU utilization measures how much CPU processing capacity is being consumed.

Load average represents the average number of tasks that are runnable or waiting in uninterruptible sleep.

Inspect host load:

```bash
uptime
```

Inspect CPU information:

```bash
lscpu
```

Monitor CPU usage:

```bash
top
```

A high load average does not necessarily mean that CPU utilization is high.

Tasks waiting for disk I/O can also contribute to load average.

Investigate CPU and I/O activity together before deciding that a container needs additional CPU allocation.

# 🗁 Monitor Container CPU Usage Over Time

A single CPU snapshot may not reveal the actual performance problem.

Monitor a container periodically:

```bash
while true; do
  date
  docker stats --no-stream app
  sleep 10
done
```

For production systems, consider:

* Prometheus.
* Grafana.
* cAdvisor.
* Docker Engine metrics.
* Application Performance Monitoring platforms.

Monitor:

* CPU utilization.
* CPU throttling.
* CPU quota.
* Application latency.
* Request throughput.
* Process count.
* Host load average.
* Restart count.
* Database query performance.

Use historical metrics to identify whether CPU consumption increases during particular workloads or deployment events.

# 🗁 Troubleshoot Docker Container CPU Problems

```mermaid
flowchart TD
    A["Container Performance Problem"] --> B["Inspect docker stats"]
    B --> C["Identify High CPU Container"]
    C --> D["Inspect Container Processes"]
    D --> E["Check CPU Limits and Affinity"]
    E --> F{"CPU Throttling Detected?"}
    F -->|Yes| G["Review CPU Quota and Allocation"]
    F -->|No| H["Profile Application Processes"]
    H --> I{"Inefficient Code or Workload?"}
    I -->|Yes| J["Optimize Application"]
    I -->|No| K["Inspect Database and External Dependencies"]
    G --> L["Adjust CPU Resources"]
    J --> M["Test Under Expected Workload"]
    K --> M
    L --> M
    M --> N["Monitor CPU and Latency"]
    N --> O["Verify Performance Stability"]
```

# 🗁 Common Docker CPU Errors and Symptoms

| Error or symptom | Possible cause |
|---|---|
| High CPU percentage | CPU-intensive workload |
| Application becomes slow | CPU contention or inefficient code |
| High throttling counters | CPU quota is restrictive |
| CPU usage reaches configured limit | Container has exhausted its CPU allowance |
| High host load average | CPU contention or tasks waiting for I/O |
| Database CPU spikes | Inefficient queries or excessive concurrency |
| Node.js event loop becomes unresponsive | Blocking or CPU-intensive operations |
| Java process consumes high CPU | Garbage collection, thread activity, or inefficient code |
| Python process consumes high CPU | Inefficient computation or busy loops |
| Background jobs take longer | Insufficient CPU capacity or excessive workload |
| Multiple containers compete for CPU | Host resource contention |

# 🗁 Best Practices

* Monitor CPU utilization continuously.
* Set CPU limits according to workload requirements.
* Use CPU shares for relative scheduling priority when appropriate.
* Avoid unnecessarily restrictive CPU quotas.
* Use CPU affinity only when workload isolation requires it.
* Profile applications before increasing CPU allocation.
* Optimize inefficient algorithms and database queries.
* Control worker and thread counts.
* Avoid uncontrolled polling and retry loops.
* Reduce unnecessary logging.
* Monitor CPU throttling.
* Evaluate host CPU capacity before deploying additional workloads.
* Use load testing to determine realistic CPU requirements.
* Monitor application latency alongside CPU utilization.
* Document resource requirements and operational thresholds.

# 🗁 Verification Checklist

After resolving a Docker container CPU problem, verify:

* [ ] High CPU-consuming processes have been identified.
* [ ] Container CPU usage is understood.
* [ ] CPU limits are appropriate.
* [ ] CPU shares are configured appropriately.
* [ ] CPU affinity is correct when configured.
* [ ] CPU throttling has been investigated.
* [ ] Host CPU capacity is sufficient.
* [ ] Application code has been profiled where necessary.
* [ ] Worker and thread counts are appropriate.
* [ ] Database queries have been reviewed.
* [ ] Excessive logging has been addressed.
* [ ] Polling and retry loops are controlled.
* [ ] Application latency has improved.
* [ ] Monitoring and alerting are configured.
* [ ] Performance remains stable under expected workload.

# 🗁 Summary

Docker container CPU problems commonly result from inefficient application code, excessive concurrency, CPU throttling, restrictive resource limits, or host resource contention.

A reliable troubleshooting process is:

1. Inspect container CPU usage with `docker stats`.
2. Identify CPU-intensive processes.
3. Review CPU limits, shares, and affinity.
4. Check cgroup CPU statistics and throttling.
5. Profile application workloads.
6. Investigate database queries and background tasks.
7. Optimize inefficient operations.
8. Adjust CPU allocation when justified.
9. Monitor performance under realistic workloads.

The objective is to provide sufficient processing capacity while maintaining predictable resource consumption and stable application performance.

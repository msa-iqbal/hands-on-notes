# Container Resource Management

Docker containers share the host machine's CPU, memory, storage, and network resources.

By default, Docker containers have no resource constraints imposed by Docker on their CPU or memory consumption. A container can potentially consume resources until the host's available capacity becomes exhausted.

Docker provides resource-management options to control container resource consumption, improve workload isolation, and maintain system stability.

# 🗁 Understanding Container Resources

The main resources managed for Docker containers include:

| Resource | Description |
|---|---|
| CPU | Controls how much processing capacity a container can use. |
| Memory | Limits the amount of RAM available to a container. |
| Swap | Controls additional memory usage through swap space. |
| Storage | Manages writable-layer and volume storage consumption. |
| Block I/O | Controls storage read and write activity. |
| Process limits | Restricts the number of processes and threads. |

Resource constraints help prevent one container from consuming excessive host resources and affecting other workloads.

# 🗁 Monitoring Container Resources

The `docker stats` command provides real-time resource usage information.

Monitor all running containers:

```bash
docker stats
```

Monitor a specific container:

```bash
docker stats web-server
```

Display a single snapshot:

```bash
docker stats --no-stream
```

Display selected resource metrics:

```bash
docker stats \
  --format "table {{.Name}}\t{{.CPUPerc}}\t{{.MemUsage}}\t{{.NetIO}}\t{{.BlockIO}}"
```

Example output:

```text
NAME         CPU %     MEM USAGE / LIMIT     NET I/O
web-server   2.50%     120MiB / 2GiB         1.2MB / 800kB
database     8.20%     850MiB / 4GiB         5.4MB / 2.1MB
```

Important metrics:

* CPU %: CPU utilization.
* MEM USAGE: Current memory consumption.
* MEM LIMIT: Maximum memory available to the container.
* NET I/O: Network data received and transmitted.
* BLOCK I/O: Storage data read and written.
* PIDS: Number of processes and threads reported for the container.

# 🗁 CPU Resource Management

Docker provides several options for controlling CPU consumption.

These controls are especially useful when multiple containers share the same host.

# 🗁 CPU Shares

CPU shares define the relative CPU weight of a container when CPU resources are contended.

Use `--cpu-shares`:

```bash
docker run -d \
  --name app \
  --cpu-shares 512 \
  nginx
```

The default CPU share value is `1024`.

Example:

```bash
docker run -d \
  --name app-1 \
  --cpu-shares 1024 \
  nginx

docker run -d \
  --name app-2 \
  --cpu-shares 512 \
  nginx
```

When both containers compete for CPU resources, the first container receives approximately twice the relative CPU weight of the second.

CPU shares are relative weights, not hard CPU limits. If CPU resources are available, a container may use more than its proportional share.

# 🗁 CPU Quota and Period

Docker can limit CPU consumption using the CPU CFS scheduler quota and period.

The `--cpus` option provides a convenient way to specify the maximum CPU capacity.

Limit a container to one CPU:

```bash
docker run -d \
  --name app \
  --cpus="1.0" \
  nginx
```

Limit a container to half a CPU:

```bash
docker run -d \
  --name app \
  --cpus="0.5" \
  nginx
```

Limit a container to two CPUs:

```bash
docker run -d \
  --name app \
  --cpus="2.0" \
  nginx
```

The lower-level options are:

* `--cpu-period`: CPU scheduling period in microseconds.
* `--cpu-quota`: CPU time available during each scheduling period.

Example:

```bash
docker run -d \
  --name app \
  --cpu-period=100000 \
  --cpu-quota=50000 \
  nginx
```

This allows the container to consume approximately 50% of one CPU over each scheduling period.

# 🗁 CPU Affinity

CPU affinity controls which host CPU cores a container can execute on.

Use `--cpuset-cpus`:

```bash
docker run -d \
  --name app \
  --cpuset-cpus="0" \
  nginx
```

Allow execution on CPU cores 0 and 1:

```bash
docker run -d \
  --name app \
  --cpuset-cpus="0-1" \
  nginx
```

Select multiple non-consecutive CPU cores:

```bash
docker run -d \
  --name app \
  --cpuset-cpus="0,2,4" \
  nginx
```

CPU affinity is useful for workloads requiring specific processor placement or predictable CPU allocation.

# 🗁 Memory Resource Management

Docker supports memory limits to prevent containers from consuming excessive RAM.

Use `--memory` or `-m`:

```bash
docker run -d \
  --name app \
  --memory="512m" \
  nginx
```

Other examples:

```bash
docker run -d \
  --name app \
  --memory="1g" \
  nginx
```

```bash
docker run -d \
  --name app \
  --memory="256m" \
  nginx
```

Common memory units:

| Unit | Meaning |
|---|---|
| `b` | Bytes |
| `k` | Kilobytes |
| `m` | Megabytes |
| `g` | Gigabytes |

A container exceeding its memory limit may experience allocation failures or be terminated by the kernel's out-of-memory mechanism.

# 🗁 Memory Reservation

Memory reservation defines a soft memory limit.

Use `--memory-reservation`:

```bash
docker run -d \
  --name app \
  --memory="1g" \
  --memory-reservation="512m" \
  nginx
```

The reservation indicates a preferred memory boundary under memory pressure. It is not a guaranteed allocation of physical RAM.

The hard limit remains `1g` in this example.

# 🗁 Memory and Swap Limits

Docker can configure the combined memory and swap limit.

Use `--memory-swap`:

```bash
docker run -d \
  --name app \
  --memory="512m" \
  --memory-swap="1g" \
  nginx
```

In this example:

* Maximum RAM: 512 MB.
* Maximum combined RAM and swap: 1 GB.
* Potential additional swap allowance: 512 MB.

If `--memory-swap` is set to the same value as `--memory`, the container is prevented from using additional swap space.

Example:

```bash
docker run -d \
  --name app \
  --memory="512m" \
  --memory-swap="512m" \
  nginx
```

This configuration limits the container to 512 MB of memory without additional swap allowance.

# 🗁 OOM Killer Configuration

The Linux kernel's Out-Of-Memory (OOM) mechanism can terminate processes when memory resources are exhausted.

Docker provides the `--oom-kill-disable` option:

```bash
docker run -d \
  --name app \
  --memory="512m" \
  --oom-kill-disable \
  nginx
```

Disabling the OOM killer for a container without an appropriate memory limit can create serious host stability problems.

Use this option only when the workload and host-level memory management have been carefully designed.

# 🗁 Block I/O Resource Management

Docker can control the relative priority of container storage operations.

These controls apply to supported Linux storage drivers and block devices.

# 🗁 Block I/O Weight

The `--blkio-weight` option controls the relative weight of block I/O operations.

```bash
docker run -d \
  --name app \
  --blkio-weight 500 \
  nginx
```

The supported weight range is generally `10` to `1000`, with a default of `500`.

Higher weights provide greater relative priority when multiple workloads compete for I/O resources.

Set a lower weight:

```bash
docker run -d \
  --name background-worker \
  --blkio-weight 200 \
  nginx
```

Block I/O weight is a relative priority mechanism, not a guaranteed throughput limit.

# 🗁 Block I/O Read and Write Limits

Docker supports per-device bandwidth limits.

Limit read bandwidth:

```bash
docker run -d \
  --name app \
  --device-read-bps /dev/sda:10mb \
  nginx
```

Limit write bandwidth:

```bash
docker run -d \
  --name app \
  --device-write-bps /dev/sda:5mb \
  nginx
```

Limit read operations per second:

```bash
docker run -d \
  --name app \
  --device-read-iops /dev/sda:100 \
  nginx
```

Limit write operations per second:

```bash
docker run -d \
  --name app \
  --device-write-iops /dev/sda:50 \
  nginx
```

These settings depend on the host's available block devices and kernel support.

# 🗁 Process Limits

Docker can restrict the number of processes and threads that a container can create.

Use `--pids-limit`:

```bash
docker run -d \
  --name app \
  --pids-limit 100 \
  nginx
```

Set a limit of 50:

```bash
docker run -d \
  --name app \
  --pids-limit 50 \
  nginx
```

Disable the limit where supported:

```bash
docker run -d \
  --name app \
  --pids-limit -1 \
  nginx
```

Process limits help protect the host against uncontrolled process creation and fork bombs.

# 🗁 Updating Container Resource Limits

The `docker update` command changes supported resource settings for existing containers.

Update CPU limits:

```bash
docker update \
  --cpus="2.0" \
  web-server
```

Update memory limits:

```bash
docker update \
  --memory="1g" \
  web-server
```

Update CPU and memory limits together:

```bash
docker update \
  --cpus="2.0" \
  --memory="1g" \
  web-server
```

Update the memory reservation:

```bash
docker update \
  --memory-reservation="512m" \
  web-server
```

Update the restart policy:

```bash
docker update \
  --restart unless-stopped \
  web-server
```

Not every resource setting can be modified on an existing container. Settings such as CPU affinity and certain device-specific constraints may require recreating the container.

# 🗁 Inspecting Resource Configuration

Use `docker inspect` to examine resource settings.

Inspect memory configuration:

```bash
docker inspect \
  --format '{{.HostConfig.Memory}}' \
  web-server
```

Inspect CPU shares:

```bash
docker inspect \
  --format '{{.HostConfig.CpuShares}}' \
  web-server
```

Inspect CPU quota:

```bash
docker inspect \
  --format '{{.HostConfig.CpuQuota}}' \
  web-server
```

Inspect CPU period:

```bash
docker inspect \
  --format '{{.HostConfig.CpuPeriod}}' \
  web-server
```

Inspect CPU affinity:

```bash
docker inspect \
  --format '{{.HostConfig.CpusetCpus}}' \
  web-server
```

Inspect process limits:

```bash
docker inspect \
  --format '{{.HostConfig.PidsLimit}}' \
  web-server
```

Inspect several settings together:

```bash
docker inspect web-server \
  --format 'Memory={{.HostConfig.Memory}} CPUQuota={{.HostConfig.CpuQuota}} CPUPeriod={{.HostConfig.CpuPeriod}}'
```

# 🗁 Resource Limits with Docker Compose

Docker Compose supports resource configuration through service-level options and deployment resource settings.

For ordinary local Docker Compose deployments, supported service-level options include `mem_limit`, `mem_reservation`, `cpus`, and `pids_limit`.

Example:

**`compose.yaml`**

```yaml
services:
  app:
    image: nginx
    container_name: web-server
    cpus: 1.5
    mem_limit: 512m
    mem_reservation: 256m
    pids_limit: 100
```

Start the service:

```bash
docker compose up -d
```

Inspect resource usage:

```bash
docker stats web-server
```

For deployments using an orchestrator that supports the Compose Deploy Specification, resource limits can also be expressed under `deploy.resources`.

```yaml
services:
  app:
    image: nginx
    deploy:
      resources:
        limits:
          cpus: "1.5"
          memory: 512M
        reservations:
          cpus: "0.5"
          memory: 256M
```

The `deploy` resource settings depend on the deployment platform and implementation. Verify that the target environment supports and enforces them.

# 🗁 Understanding Resource Constraints

Different resource controls serve different purposes.

| Configuration | Type | Purpose |
|---|---|---|
| `--cpu-shares` | Relative | CPU scheduling priority |
| `--cpus` | Hard limit | Maximum CPU capacity |
| `--cpuset-cpus` | Placement | Restricts allowed CPU cores |
| `--memory` | Hard limit | Maximum memory consumption |
| `--memory-reservation` | Soft limit | Memory pressure preference |
| `--memory-swap` | Hard limit | Combined memory and swap allowance |
| `--blkio-weight` | Relative | Block I/O priority |
| `--device-read-bps` | Hard limit | Maximum read bandwidth |
| `--device-write-bps` | Hard limit | Maximum write bandwidth |
| `--pids-limit` | Hard limit | Maximum number of processes and threads |

# 🗁 Practical Example: Resource-Limited Application

Create a resource-limited Nginx container:

```bash
docker run -d \
  --name web-server \
  --restart unless-stopped \
  --cpus="1.0" \
  --memory="512m" \
  --memory-reservation="256m" \
  --pids-limit 100 \
  --publish 8080:80 \
  nginx
```

This configuration:

* Limits CPU capacity to one CPU.
* Sets a maximum memory limit of 512 MB.
* Defines a soft memory reservation of 256 MB.
* Limits the number of processes and threads.
* Restarts the container automatically unless explicitly stopped.
* Publishes container port 80 on host port 8080.

Monitor its resource usage:

```bash
docker stats web-server
```

Inspect its resource configuration:

```bash
docker inspect web-server
```

Update its CPU limit:

```bash
docker update --cpus="2.0" web-server
```

Update its memory limit:

```bash
docker update --memory="1g" web-server
```

Remove the container when finished:

```bash
docker stop web-server
docker rm web-server
```

# 🗁 Best Practices

* Set appropriate CPU and memory limits for production workloads.
* Monitor resource consumption regularly with `docker stats`.
* Avoid allocating more memory than the host can reasonably support.
* Use CPU quotas when workloads require predictable CPU limits.
* Use CPU shares when relative scheduling priority is more important than a hard limit.
* Configure process limits for workloads that may create many processes or threads.
* Use memory reservations to express expected memory requirements.
* Understand the difference between memory limits and combined memory-and-swap limits.
* Monitor OOM events and investigate unexpected container termination.
* Validate resource settings on the actual host and runtime environment.
* Use Docker Compose resource configuration consistently across deployments.
* Avoid setting limits so low that normal application operations become unstable.

# 🗁 Key Takeaways

* Docker containers share host resources.
* Resource limits help isolate workloads and protect host stability.
* `docker stats` monitors real-time resource consumption.
* `--cpus` limits CPU capacity.
* `--cpu-shares` controls relative CPU scheduling weight.
* `--cpuset-cpus` restricts CPU core placement.
* `--memory` defines a hard memory limit.
* `--memory-reservation` defines a soft memory limit.
* `--memory-swap` controls the combined memory and swap allowance.
* Block I/O options control storage priority and bandwidth.
* `--pids-limit` restricts process and thread creation.
* `docker update` modifies supported resource settings on existing containers.
* `docker inspect` helps verify configured resource constraints.

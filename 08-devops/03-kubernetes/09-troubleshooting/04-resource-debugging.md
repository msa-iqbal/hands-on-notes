# Kubernetes Resource Debugging

Kubernetes resource debugging is the process of identifying and resolving problems related to CPU, memory, storage, resource allocation, and node capacity.

Kubernetes uses resource requests and limits to manage workload consumption and scheduling. Incorrect resource configurations can cause Pods to remain Pending, containers to be terminated, applications to become slow, or nodes to experience resource pressure.

This document covers resource requests, limits, CPU and memory troubleshooting, resource quotas, LimitRanges, node capacity, eviction, autoscaling, and practical debugging workflows.

# 🗁 Understanding Kubernetes Resource Management

Kubernetes manages several types of resources:

| Resource | Description |
|---|---|
| CPU | Processing capacity |
| Memory | RAM consumption |
| Ephemeral Storage | Temporary local storage |
| Persistent Storage | Durable storage provided through volumes |
| HugePages | Explicitly allocated large memory pages |
| Extended Resources | Specialized resources such as GPUs |

CPU and memory are the most commonly configured container resources.

Kubernetes uses resource requests and limits to control scheduling and resource consumption.

# 🗁 Understanding Resource Requests

A resource request specifies the amount of a resource that a container requires.

The scheduler uses requests when selecting a suitable node.

Example:

```yaml
resources:
  requests:
    cpu: 250m
    memory: 256Mi
```

This means:

* CPU request: 250 millicores.
* Memory request: 256 mebibytes.

A request is primarily a scheduling reservation, not a strict maximum usage limit.

A container can sometimes consume more than its request when additional resources are available and no limit prevents it.

# 🗁 Understanding Resource Limits

A resource limit defines the maximum resource consumption allowed for a container.

Example:

```yaml
resources:
  limits:
    cpu: "1"
    memory: 512Mi
```

This configuration allows:

* Up to one CPU core.
* Up to 512 MiB of memory.

CPU limits are enforced through CPU scheduling controls and throttling.

Memory limits are enforced through memory controls, and exceeding them can cause the container to be terminated by the kernel.

# 🗁 Understanding CPU Units

Kubernetes represents CPU resources using cores and millicores.

| CPU Value | Equivalent |
|---|---|
| `1` | 1 CPU core |
| `500m` | 0.5 CPU core |
| `250m` | 0.25 CPU core |
| `100m` | 0.1 CPU core |
| `50m` | 0.05 CPU core |

One CPU corresponds to one logical CPU unit available to the Kubernetes node.

For example:

```yaml
resources:
  requests:
    cpu: 500m

  limits:
    cpu: "1"
```

The container requests half a CPU core and can use up to one CPU core.

# 🗁 Understanding Memory Units

Kubernetes supports decimal and binary memory units.

| Unit | Meaning |
|---|---|
| `K` | 1,000 bytes |
| `M` | 1,000,000 bytes |
| `G` | 1,000,000,000 bytes |
| `Ki` | 1,024 bytes |
| `Mi` | 1,048,576 bytes |
| `Gi` | 1,073,741,824 bytes |

Example:

```yaml
resources:
  requests:
    memory: 256Mi

  limits:
    memory: 512Mi
```

Use binary units such as `Mi` and `Gi` when configuring memory resources to make the intended capacity clear.

# 🗁 Inspecting Pod Resource Configuration

Inspect a Pod's resource configuration:

```bash
kubectl get pod web-app -o yaml
```

Display container resource requests and limits:

```bash
kubectl get pod web-app \
  -o jsonpath='{range .spec.containers[*]}{.name}{"\t"}{.resources.requests}{"\t"}{.resources.limits}{"\n"}{end}'
```

Inspect resource configuration using:

```bash
kubectl describe pod web-app
```

Look for:

* Requests.
* Limits.
* QoS Class.
* Container States.
* Restart Count.
* Events.

# 🗁 Monitoring Node Resource Usage

The `kubectl top` command displays current resource usage when the Metrics Server or another compatible metrics API provider is available.

Display node resource usage:

```bash
kubectl top nodes
```

Example output:

```text
NAME       CPU(cores)   CPU(%)   MEMORY(bytes)   MEMORY(%)
worker-1   850m         42%      3200Mi          65%
worker-2   1200m        60%      4100Mi          82%
```

Display resource usage for all nodes:

```bash
kubectl top nodes --use-protocol-buffers
```

The values are snapshots of resource consumption, not complete historical monitoring data.

# 🗁 Monitoring Pod Resource Usage

Display Pod resource usage:

```bash
kubectl top pods
```

Display Pods across all namespaces:

```bash
kubectl top pods -A
```

Display usage for a specific namespace:

```bash
kubectl top pods -n production
```

Display individual container usage:

```bash
kubectl top pod web-app --containers
```

Display usage for Pods consuming the most CPU:

```bash
kubectl top pods --sort-by=cpu
```

Display usage sorted by memory:

```bash
kubectl top pods --sort-by=memory
```

Use these commands to identify workloads that consume unusually high resources.

# 🗁 Understanding CPU Throttling

CPU throttling occurs when a container reaches its configured CPU limit and is prevented from consuming additional CPU time during the enforcement period.

Symptoms include:

* Increased application latency.
* Slow request processing.
* Delayed background jobs.
* Poor throughput.
* Failed health probes.

Inspect configured CPU limits:

```bash
kubectl describe pod web-app
```

Inspect current CPU usage:

```bash
kubectl top pod web-app --containers
```

Review CPU throttling metrics from your monitoring system.

Prometheus-based environments commonly expose container CPU throttling metrics through cAdvisor data.

For example:

```promql
rate(container_cpu_cfs_throttled_periods_total[5m])
/
rate(container_cpu_cfs_periods_total[5m])
```

This expression estimates the proportion of CPU enforcement periods in which throttling occurred, where the relevant metrics are available.

Possible corrective actions:

* Increase the CPU limit when justified.
* Optimize application processing.
* Reduce unnecessary background work.
* Investigate excessive concurrency.
* Scale the workload horizontally.
* Review CPU requests and node capacity.

Do not increase CPU limits automatically without examining actual application demand.

# 🗁 Debugging OOMKilled Containers

`OOMKilled` indicates that a container was terminated because it exceeded its memory limit or was affected by memory pressure.

Inspect Pod details:

```bash
kubectl describe pod web-app
```

Inspect the termination reason:

```bash
kubectl get pod web-app \
  -o jsonpath='{.status.containerStatuses[*].lastState.terminated.reason}'
```

Inspect previous container logs:

```bash
kubectl logs web-app --previous
```

Inspect memory consumption:

```bash
kubectl top pod web-app --containers
```

Common causes include:

* Memory leaks.
* Large in-memory collections.
* Unbounded caching.
* Excessive concurrency.
* Large application payloads.
* Incorrect memory limits.

Corrective actions:

* Profile application memory usage.
* Fix memory leaks.
* Optimize data processing.
* Reduce unnecessary caching.
* Adjust memory limits based on measured demand.
* Configure suitable resource requests.

# 🗁 Understanding Memory Pressure

Memory pressure occurs when a node has insufficient available memory to maintain its workloads comfortably.

Inspect node conditions:

```bash
kubectl describe node worker-1
```

Look for:

```text
MemoryPressure
```

Check memory consumption:

```bash
kubectl top nodes
```

Inspect Pod resource usage:

```bash
kubectl top pods -A --sort-by=memory
```

Inspect node events:

```bash
kubectl get events -A \
  --sort-by=.metadata.creationTimestamp
```

Potential corrective actions:

* Reduce memory-intensive workloads.
* Fix application memory leaks.
* Increase node memory capacity.
* Distribute workloads across nodes.
* Review resource requests and limits.
* Configure appropriate workload priorities.

# 🗁 Understanding Ephemeral Storage

Ephemeral storage is temporary storage available to containers and Pods on a node.

It commonly includes:

* Writable container layers.
* Container logs.
* Temporary files.
* Disk-backed `emptyDir` volumes.

Example:

```yaml
resources:
  requests:
    ephemeral-storage: 1Gi

  limits:
    ephemeral-storage: 2Gi
```

Inspect Pod resource configuration:

```bash
kubectl describe pod web-app
```

Inspect node conditions:

```bash
kubectl describe node worker-1
```

Look for:

```text
DiskPressure
```

Common causes include:

* Excessive application logs.
* Large temporary files.
* Container image accumulation.
* Excessive writable-layer usage.
* Disk-backed temporary volumes.
* Insufficient node storage.

Corrective actions include log rotation, temporary-file cleanup, appropriate storage requests, and increasing node storage capacity.

# 🗁 Debugging DiskPressure

`DiskPressure` indicates that a node is experiencing storage pressure.

Inspect node conditions:

```bash
kubectl describe node worker-1
```

Inspect events:

```bash
kubectl get events -A \
  --sort-by=.metadata.creationTimestamp
```

Inspect disk usage on the node:

```bash
df -h
```

Inspect inode availability:

```bash
df -i
```

Inspect container runtime storage:

```bash
du -sh /var/lib/containerd
```

The actual runtime storage location may differ between installations.

Investigate:

* Container image accumulation.
* Unrotated logs.
* Temporary application files.
* Container writable layers.
* Node filesystem capacity.
* Inode exhaustion.

# 🗁 Debugging PIDPressure

PID pressure occurs when a node approaches its process identifier capacity.

Inspect node conditions:

```bash
kubectl describe node worker-1
```

Inspect process counts on the node:

```bash
ps -e --no-headers | wc -l
```

Inspect process limits:

```bash
cat /proc/sys/kernel/pid_max
```

Inspect processes inside a container:

```bash
kubectl exec web-app -- ps aux
```

Common causes:

* Excessive process creation.
* Application process leaks.
* Too many worker processes.
* Misconfigured process pools.
* Runaway background jobs.

Corrective actions:

* Fix process leaks.
* Reduce unnecessary worker processes.
* Configure application concurrency.
* Review Pod process limits.
* Increase node capacity when appropriate.

# 🗁 Understanding QoS Classes

Kubernetes assigns Quality of Service (QoS) classes to Pods based on their container resource requests and limits.

The three QoS classes are:

| QoS Class | Description |
|---|---|
| Guaranteed | Every container has matching CPU and memory requests and limits |
| Burstable | Pod does not qualify as Guaranteed but has at least one resource request or limit |
| BestEffort | No container specifies CPU or memory requests or limits |

Example Guaranteed Pod:

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: guaranteed-pod

spec:
  containers:
    - name: application
      image: nginx:1.28

      resources:
        requests:
          cpu: "500m"
          memory: 512Mi

        limits:
          cpu: "500m"
          memory: 512Mi
```

Inspect the QoS class:

```bash
kubectl get pod guaranteed-pod \
  -o jsonpath='{.status.qosClass}'
```

QoS classes influence resource management and eviction behavior during node pressure.

# 🗁 Debugging ResourceQuota

A ResourceQuota limits aggregate resource consumption within a namespace.

Example:

```yaml
apiVersion: v1
kind: ResourceQuota

metadata:
  name: production-quota
  namespace: production

spec:
  hard:
    requests.cpu: "4"
    requests.memory: 8Gi
    limits.cpu: "8"
    limits.memory: 16Gi
    pods: "20"
```

Inspect quotas:

```bash
kubectl get resourcequotas -n production
```

Inspect quota details:

```bash
kubectl describe resourcequota production-quota \
  -n production
```

Inspect quota usage:

```bash
kubectl get resourcequota production-quota \
  -n production \
  -o yaml
```

Common problems:

* Namespace CPU quota exhausted.
* Namespace memory quota exhausted.
* Maximum Pod count reached.
* Requested storage quota exceeded.
* Container creation rejected because required resource declarations are missing.

Kubernetes may reject a new workload when its requested resources would exceed the namespace quota.

# 🗁 Debugging LimitRange

A LimitRange defines default resource requests, default limits, and permitted resource boundaries within a namespace.

Example:

```yaml
apiVersion: v1
kind: LimitRange

metadata:
  name: container-limits
  namespace: production

spec:
  limits:
    - type: Container

      default:
        cpu: "500m"
        memory: 512Mi

      defaultRequest:
        cpu: "100m"
        memory: 128Mi

      max:
        cpu: "2"
        memory: 2Gi

      min:
        cpu: "50m"
        memory: 64Mi
```

Inspect LimitRanges:

```bash
kubectl get limitranges -n production
```

Inspect a specific LimitRange:

```bash
kubectl describe limitrange container-limits \
  -n production
```

A LimitRange can reject Pod creation when the requested resource values fall outside the permitted boundaries.

It can also assign default requests and limits when a container does not specify them.

# 🗁 Debugging Pending Pods Caused by Resources

A Pod may remain Pending because no suitable node has sufficient available resources.

Inspect the Pod:

```bash
kubectl describe pod web-app
```

Look for events such as:

```text
FailedScheduling
Insufficient cpu
Insufficient memory
```

Inspect node resource capacity:

```bash
kubectl describe nodes
```

Inspect current resource consumption:

```bash
kubectl top nodes
```

Inspect Pod resource requests:

```bash
kubectl get pod web-app -o yaml
```

Remember that scheduling is based primarily on resource requests and allocatable capacity, not merely on the current usage reported by `kubectl top`.

# 🗁 Understanding Node Capacity and Allocatable Resources

A Kubernetes node exposes several resource values.

| Resource | Meaning |
|---|---|
| Capacity | Total resource capacity available on the node |
| Allocatable | Resources available for scheduling Pods |
| Requests | Resources requested by scheduled workloads |
| Usage | Current measured resource consumption |

Inspect node capacity:

```bash
kubectl describe node worker-1
```

Display capacity and allocatable resources:

```bash
kubectl get node worker-1 \
  -o jsonpath='{.status.capacity}{"\n"}{.status.allocatable}'
```

Inspect allocated resources:

```bash
kubectl describe node worker-1
```

The Allocated resources section shows how much requested CPU and memory have been assigned to workloads.

System reservations and Kubernetes reservations reduce the resources available for scheduling.

# 🗁 Debugging Resource Requests That Are Too High

A container with unnecessarily large requests can make scheduling difficult.

For example:

```yaml
resources:
  requests:
    cpu: "8"
    memory: 16Gi
```

If the cluster does not have a node with sufficient allocatable resources, the Pod cannot be scheduled.

Inspect the Pod:

```bash
kubectl describe pod web-app
```

Inspect node allocatable resources:

```bash
kubectl describe nodes
```

Corrective actions:

* Measure actual workload consumption.
* Reduce unrealistic requests.
* Distribute workloads across nodes.
* Add suitable node capacity.
* Review application resource requirements.

Requests should reflect realistic resource demand rather than arbitrary maximum values.

# 🗁 Debugging Resource Requests That Are Too Low

Very low requests can cause overcommitment and poor workload placement.

For example:

```yaml
resources:
  requests:
    cpu: 50m
    memory: 64Mi
```

If the application normally consumes much more, the scheduler may place too many workloads on the same node.

Possible consequences include:

* Memory pressure.
* CPU contention.
* Evictions.
* OOMKilled containers.
* Unpredictable application latency.

Review actual consumption:

```bash
kubectl top pods -A
```

Use monitoring history to determine realistic baseline and peak requirements.

# 🗁 Understanding Resource Overcommitment

Kubernetes allows the sum of container resource limits to exceed node allocatable capacity.

This is called resource overcommitment.

For example:

```text
Node allocatable memory: 16Gi

Pod A memory limit: 8Gi
Pod B memory limit: 8Gi
Pod C memory limit: 8Gi

Total limits: 24Gi
```

The combined limits exceed the node's allocatable memory.

This does not mean all Pods will immediately consume their maximum memory. However, simultaneous high consumption can cause node memory pressure and container termination.

Monitor:

* Total requests.
* Total limits.
* Actual usage.
* Node memory pressure.
* Eviction events.
* Application performance.

# 🗁 Debugging Container Resource Limits

Inspect container resource configuration:

```bash
kubectl get pod web-app \
  -o jsonpath='{.spec.containers[*].resources}'
```

Inspect usage:

```bash
kubectl top pod web-app --containers
```

Inspect detailed container states:

```bash
kubectl describe pod web-app
```

When a workload consistently approaches its configured limits, investigate whether the limit is too restrictive or the application has inefficient resource consumption.

# 🗁 Debugging Storage Resource Problems

Persistent storage problems can affect workload startup and operation.

Inspect PersistentVolumeClaims:

```bash
kubectl get pvc -A
```

Inspect PersistentVolumes:

```bash
kubectl get pv
```

Inspect StorageClasses:

```bash
kubectl get storageclass
```

Inspect a claim:

```bash
kubectl describe pvc database-data
```

Look for:

* Unbound claims.
* Insufficient storage capacity.
* Storage provisioner failures.
* Access mode conflicts.
* Volume attachment errors.
* Filesystem mount problems.

Storage capacity is managed separately from CPU and memory resource scheduling, although storage-related constraints can prevent workloads from becoming operational.

# 🗁 Debugging Resource Usage with Metrics Server

Metrics Server collects resource usage information from Kubernetes nodes and exposes it through the Metrics API.

Check whether it is available:

```bash
kubectl get deployment metrics-server \
  -n kube-system
```

Inspect its Pods:

```bash
kubectl get pods -n kube-system \
  -l k8s-app=metrics-server
```

Inspect API resource availability:

```bash
kubectl get apiservices \
  | grep metrics
```

Test metrics:

```bash
kubectl top nodes
```

```bash
kubectl top pods -A
```

If `kubectl top` fails, investigate:

* Metrics Server availability.
* Kubelet connectivity.
* TLS configuration.
* Metrics API registration.
* Node reachability.

Metrics Server provides short-term resource metrics. For historical analysis, use a monitoring solution such as Prometheus.

# 🗁 Debugging Horizontal Pod Autoscaler

Horizontal Pod Autoscaler (HPA) adjusts the number of Pod replicas based on observed metrics.

Inspect HPAs:

```bash
kubectl get hpa -A
```

Inspect a specific HPA:

```bash
kubectl describe hpa web-hpa
```

Example:

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler

metadata:
  name: web-hpa

spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: web-app

  minReplicas: 2
  maxReplicas: 10

  metrics:
    - type: Resource

      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
```

Common problems:

* Metrics are unavailable.
* CPU requests are missing.
* Target utilization is unrealistic.
* Maximum replicas have been reached.
* The target Deployment is unavailable.
* Scaling is constrained by cluster capacity.

Inspect HPA events and conditions before changing scaling configuration.

# 🗁 Debugging Vertical Pod Autoscaler

Vertical Pod Autoscaler (VPA) recommends or adjusts resource requests based on observed workload consumption.

VPA commonly operates through:

* Recommender.
* Updater.
* Admission Controller.

Inspect VPA resources when the VPA components and custom resource definitions are installed:

```bash
kubectl get vpa -A
```

Inspect a specific VPA:

```bash
kubectl describe vpa web-vpa
```

Review recommendations for:

* CPU requests.
* Memory requests.
* Minimum allowed resources.
* Maximum allowed resources.

VPA behavior depends on its update mode and installed components. It is not part of every default Kubernetes installation.

# 🗁 Debugging Pod Evictions

Kubernetes may evict Pods when a node experiences resource pressure.

Common eviction conditions include:

* MemoryPressure.
* DiskPressure.
* PIDPressure.

Inspect Pod status:

```bash
kubectl get pods -A
```

Inspect node conditions:

```bash
kubectl describe nodes
```

Inspect eviction events:

```bash
kubectl get events -A \
  --sort-by=.metadata.creationTimestamp
```

An evicted Pod may show:

```text
Status: Failed
Reason: Evicted
```

Possible corrective actions:

* Reduce workload resource consumption.
* Increase node capacity.
* Improve resource requests.
* Configure appropriate workload priorities.
* Investigate node storage and memory usage.

# 🗁 Understanding Eviction Priority

During node pressure, Kubernetes considers several factors when deciding which Pods to evict.

Important considerations include:

* Whether the Pod's usage exceeds its requests.
* Pod Priority.
* Pod QoS class.

A general tendency is for BestEffort workloads and Burstable workloads exceeding their requests to be more vulnerable than appropriately configured Guaranteed workloads.

Priority and actual resource pressure also affect eviction decisions, so QoS class alone does not determine the outcome.

# 🗁 Debugging Resource Problems with Prometheus

Prometheus can collect resource metrics for historical analysis and alerting.

Examples of useful metrics include:

| Metric | Purpose |
|---|---|
| `container_cpu_usage_seconds_total` | Container CPU consumption |
| `container_memory_working_set_bytes` | Container memory working set |
| `container_memory_rss` | Resident memory usage |
| `kube_pod_container_resource_requests` | Configured resource requests |
| `kube_pod_container_resource_limits` | Configured resource limits |
| `node_memory_MemAvailable_bytes` | Available node memory |
| `node_cpu_seconds_total` | Node CPU time |

Example CPU usage query:

```promql
sum by (pod) (
  rate(container_cpu_usage_seconds_total{
    container!="",
    image!=""
  }[5m])
)
```

Example memory usage query:

```promql
sum by (pod) (
  container_memory_working_set_bytes{
    container!="",
    image!=""
  }
)
```

Example node available memory:

```promql
node_memory_MemAvailable_bytes
```

These queries can help identify resource trends and workloads approaching their capacity.

# 🗁 Practical Lab: Debug an OOMKilled Pod

Create a Pod with a low memory limit:

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: memory-test

spec:
  containers:
    - name: memory-test
      image: polinux/stress

      args:
        - "--vm"
        - "1"
        - "--vm-bytes"
        - "200M"
        - "--vm-hang"
        - "1"

      resources:
        requests:
          memory: 32Mi

        limits:
          memory: 64Mi
```

Save the configuration as `memory-test.yaml`.

Create the Pod:

```bash
kubectl apply -f memory-test.yaml
```

Inspect its status:

```bash
kubectl get pod memory-test
```

Inspect termination details:

```bash
kubectl describe pod memory-test
```

Inspect the restart count:

```bash
kubectl get pod memory-test \
  -o jsonpath='{.status.containerStatuses[*].restartCount}'
```

Identify whether the container was terminated because of memory exhaustion.

Clean up:

```bash
kubectl delete pod memory-test
```

# 🗁 Practical Lab: Debug Insufficient CPU Resources

Create a namespace:

```bash
kubectl create namespace resource-lab
```

Create a Pod requesting a large amount of CPU:

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: cpu-test
  namespace: resource-lab

spec:
  containers:
    - name: application
      image: nginx:1.28

      resources:
        requests:
          cpu: "100"

        limits:
          cpu: "100"
```

Save it as `cpu-test.yaml`.

Apply it:

```bash
kubectl apply -f cpu-test.yaml
```

Inspect the Pod:

```bash
kubectl get pod cpu-test -n resource-lab
```

Inspect scheduling events:

```bash
kubectl describe pod cpu-test \
  -n resource-lab
```

The Pod will generally remain Pending because the requested CPU capacity is far beyond ordinary node capacity.

Remove the test resources:

```bash
kubectl delete namespace resource-lab
```

# 🗁 Practical Lab: Inspect ResourceQuota Usage

Create a namespace:

```bash
kubectl create namespace quota-lab
```

Create a ResourceQuota:

```yaml
apiVersion: v1
kind: ResourceQuota

metadata:
  name: compute-quota
  namespace: quota-lab

spec:
  hard:
    requests.cpu: "1"
    requests.memory: 1Gi
    limits.cpu: "2"
    limits.memory: 2Gi
    pods: "3"
```

Save it as `quota.yaml`.

Apply the quota:

```bash
kubectl apply -f quota.yaml
```

Inspect it:

```bash
kubectl describe resourcequota compute-quota \
  -n quota-lab
```

Create a Deployment:

```bash
kubectl create deployment web-app \
  --image=nginx:1.28 \
  --namespace quota-lab
```

Inspect quota usage:

```bash
kubectl get resourcequota -n quota-lab
```

Increase the Deployment's replicas:

```bash
kubectl scale deployment web-app \
  --replicas=4 \
  --namespace quota-lab
```

Inspect Pods and events:

```bash
kubectl get pods -n quota-lab
```

```bash
kubectl get events -n quota-lab
```

Observe how quota limits affect workload creation.

Clean up:

```bash
kubectl delete namespace quota-lab
```

# 🗁 Practical Lab: Monitor Resource Consumption

Create a Deployment:

```bash
kubectl create deployment resource-app \
  --image=nginx:1.28
```

Inspect Pod usage:

```bash
kubectl top pods
```

Inspect individual containers:

```bash
kubectl top pods --containers
```

Inspect node usage:

```bash
kubectl top nodes
```

Sort Pods by memory consumption:

```bash
kubectl top pods --sort-by=memory
```

Sort Pods by CPU consumption:

```bash
kubectl top pods --sort-by=cpu
```

Compare observed consumption with configured requests and limits.

Clean up:

```bash
kubectl delete deployment resource-app
```

# 🗁 Common Kubernetes Resource Problems

| Problem | Likely Cause | Diagnostic Command |
|---|---|---|
| Pod remains Pending | Insufficient CPU or memory requests capacity | `kubectl describe pod` |
| OOMKilled | Container exceeded memory limit | `kubectl describe pod` |
| CPU throttling | CPU limit is restrictive | `kubectl top pod` and Prometheus |
| MemoryPressure | Node has insufficient available memory | `kubectl describe node` |
| DiskPressure | Node storage or inode exhaustion | `df -h` on the node |
| PIDPressure | Too many processes | `ps -e` on the node |
| Quota exceeded | Namespace resource quota exhausted | `kubectl describe resourcequota` |
| LimitRange violation | Resource values outside permitted boundaries | `kubectl describe limitrange` |
| Metrics unavailable | Metrics Server or Metrics API problem | `kubectl top nodes` |
| Unexpected evictions | Node resource pressure | `kubectl get events -A` |
| HPA cannot scale | Missing metrics or insufficient capacity | `kubectl describe hpa` |

# 🗁 Resource Debugging Best Practices

* Configure realistic CPU and memory requests.
* Set limits based on workload requirements.
* Monitor actual resource consumption.
* Investigate memory leaks before increasing memory limits.
* Review CPU throttling when application latency increases.
* Monitor node capacity and allocatable resources.
* Understand the difference between requests and limits.
* Inspect ResourceQuota and LimitRange configuration.
* Investigate storage pressure separately from memory pressure.
* Use QoS classes appropriately.
* Monitor historical resource consumption with Prometheus.
* Configure autoscaling based on meaningful metrics.
* Avoid excessive resource overcommitment.
* Investigate eviction events before recreating workloads.
* Verify resource changes through workload and node monitoring.

# 🗁 Key Takeaways

* Kubernetes resource management controls CPU, memory, storage, and other workload resources.
* Requests influence scheduling decisions.
* Limits constrain container resource consumption.
* CPU throttling can reduce application performance.
* Memory limit violations can cause OOMKilled containers.
* Node pressure can trigger Pod evictions.
* QoS classes influence resource management and eviction behavior.
* ResourceQuota controls aggregate namespace consumption.
* LimitRange establishes default and permitted resource values.
* Metrics Server enables short-term resource usage inspection through `kubectl top`.
* Prometheus provides historical monitoring and alerting.
* HPA and VPA support different resource scaling strategies.
* Effective resource debugging requires comparing configured requests and limits with actual workload consumption.

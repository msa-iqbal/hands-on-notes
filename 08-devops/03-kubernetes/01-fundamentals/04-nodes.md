# Kubernetes Nodes

A Kubernetes Node is a machine that provides computing resources for running containerized applications inside a Kubernetes cluster.

A node can be a physical server or a virtual machine. It runs Kubernetes node components that communicate with the control plane and execute assigned workloads.

Nodes are fundamental to Kubernetes because they provide the CPU, memory, storage, and networking resources required by Pods.

Understanding nodes is essential for workload scheduling, resource management, cluster scaling, troubleshooting, and high availability.

# 🗁 What Is a Kubernetes Node?

A Kubernetes Node is a worker machine registered with a Kubernetes cluster.

Each node provides resources that Kubernetes can allocate to application workloads.

A node typically contains:

* kubelet.
* Container runtime.
* kube-proxy or an equivalent networking implementation.
* Operating system.
* CPU and memory resources.
* Storage resources.
* Network interfaces.

The control plane manages nodes and assigns workloads to them through the Kubernetes scheduling system.

# 🗁 Node Architecture

A Kubernetes cluster consists of a control plane and one or more nodes.

```mermaid
flowchart TB
    CP["Kubernetes Control Plane"]

    subgraph CLUSTER["Kubernetes Cluster"]
        subgraph NODE1["Worker Node 1"]
            K1["kubelet"]
            CR1["Container Runtime"]
            P1["Frontend Pod"]
            P2["Backend Pod"]
            K1 --> CR1
            CR1 --> P1
            CR1 --> P2
        end

        subgraph NODE2["Worker Node 2"]
            K2["kubelet"]
            CR2["Container Runtime"]
            P3["Database Pod"]
            P4["Worker Pod"]
            K2 --> CR2
            CR2 --> P3
            CR2 --> P4
        end
    end

    CP <--> K1
    CP <--> K2
```

The control plane coordinates workload placement, while each node manages the Pods assigned to it.

# 🗁 Types of Kubernetes Nodes

Kubernetes environments commonly distinguish between two functional categories.

**Control Plane Nodes**

Control plane nodes run components responsible for managing the cluster.

Typical components include:

* kube-apiserver.
* kube-scheduler.
* kube-controller-manager.
* etcd.

In production environments, control plane components are commonly isolated from application workloads.

**Worker Nodes**

Worker nodes primarily execute application workloads.

They commonly run:

* kubelet.
* Container runtime.
* kube-proxy or an alternative Service networking implementation.
* Application Pods.

In some configurations, control plane nodes can also run application workloads if their scheduling restrictions permit it.

# 🗁 Node Components

Each Kubernetes node requires several components to participate in the cluster.

| Component | Responsibility |
|---|---|
| kubelet | Manages Pods assigned to the node |
| Container Runtime | Executes containers |
| kube-proxy | Implements Service networking in applicable configurations |
| CNI Plugin | Configures Pod networking |
| Operating System | Provides the underlying execution environment |

The exact components depend on the Kubernetes distribution and networking architecture.

# 🗁 kubelet

The kubelet is the primary Kubernetes agent running on each node.

It communicates with the API Server and ensures that assigned Pods are running according to their specifications.

Its responsibilities include:

* Registering the node with the cluster.
* Monitoring assigned Pods.
* Creating and terminating containers through the runtime.
* Reporting node conditions.
* Reporting Pod status.
* Executing configured health probes.
* Coordinating volume mounting.
* Reporting resource information.

Inspect kubelet status on a Linux system using systemd:

```bash
sudo systemctl status kubelet
```

Follow kubelet logs:

```bash
sudo journalctl -u kubelet -f
```

These commands apply to systems where kubelet is installed and managed through systemd.

# 🗁 Container Runtime

The container runtime executes application containers on a node.

Kubernetes communicates with compatible runtimes through the Container Runtime Interface (CRI).

Common runtimes include:

* containerd.
* CRI-O.

The runtime handles:

* Pulling container images.
* Creating containers.
* Starting containers.
* Stopping containers.
* Managing container execution.
* Providing container lifecycle operations.

The kubelet communicates with the runtime to implement the Pod specifications assigned to the node.

# 🗁 kube-proxy

kube-proxy is responsible for implementing Kubernetes Service networking in many cluster configurations.

It watches Service and EndpointSlice resources and configures network rules that allow traffic to reach the appropriate backend Pods.

Common implementations have used:

* iptables.
* IPVS.

Some networking solutions provide their own Service dataplane and do not require kube-proxy.

Inspect kube-proxy Pods:

```bash
kubectl get pods -n kube-system -l k8s-app=kube-proxy
```

# 🗁 Node Registration

A node must register with the Kubernetes control plane before it can participate in normal cluster scheduling.

The kubelet communicates with the API Server and provides node information.

Node information can include:

* Node name.
* Operating system.
* Kernel version.
* Architecture.
* CPU capacity.
* Memory capacity.
* Runtime information.
* Network addresses.

Once registered, the node appears as a Kubernetes Node resource.

List registered nodes:

```bash
kubectl get nodes
```

Display additional information:

```bash
kubectl get nodes -o wide
```

Inspect a specific node:

```bash
kubectl describe node <node-name>
```

# 🗁 Node Object

Kubernetes represents each registered machine as a Node API object.

A Node resource contains information about the machine and its current condition.

Important Node object fields include:

| Field | Description |
|---|---|
| metadata.name | Node name |
| metadata.labels | Node labels |
| metadata.annotations | Additional node metadata |
| spec.taints | Scheduling restrictions |
| spec.unschedulable | Whether normal scheduling is disabled |
| status.capacity | Total allocatable resource capacity before reservations |
| status.allocatable | Resources available for Pods |
| status.conditions | Node health conditions |
| status.addresses | Node network addresses |
| status.nodeInfo | Operating system and runtime information |

Inspect the complete Node object:

```bash
kubectl get node <node-name> -o yaml
```

Display node labels:

```bash
kubectl get nodes --show-labels
```

# 🗁 Node Capacity and Allocatable Resources

Kubernetes tracks two important resource measurements.

**Capacity**

Capacity represents the total resources available on the node as reported by the node.

Examples include:

* CPU.
* Memory.
* Ephemeral storage.
* Maximum Pod count.

**Allocatable**

Allocatable represents the resources available for scheduling Pods after accounting for resources reserved for the operating system, kubelet, and other system requirements.

For example:

```text
Capacity:
  cpu: 8
  memory: 32Gi

Allocatable:
  cpu: 7500m
  memory: 30Gi
```

In this example, the node has eight CPUs and 32 GiB of memory, but only 7.5 CPUs and 30 GiB are available for scheduling Pods.

Inspect node capacity and allocatable resources:

```bash
kubectl describe node <node-name>
```

# 🗁 Node Conditions

Kubernetes uses node conditions to represent the health and operational state of a node.

Important conditions include:

| Condition | Meaning |
|---|---|
| Ready | Node is healthy and ready to accept workloads |
| MemoryPressure | Node is experiencing memory pressure |
| DiskPressure | Node is experiencing disk pressure |
| PIDPressure | Node is experiencing process ID pressure |
| NetworkUnavailable | Node networking is unavailable or not configured |

A healthy node commonly reports:

```text
Conditions:
  Type              Status
  Ready             True
  MemoryPressure    False
  DiskPressure      False
  PIDPressure       False
```

Inspect node conditions:

```bash
kubectl describe node <node-name>
```

Or extract conditions with JSONPath:

```bash
kubectl get node <node-name> \
  -o jsonpath='{range .status.conditions[*]}{.type}={.status}{"\n"}{end}'
```

# 🗁 Node Status

Kubernetes represents the node's operational state through its conditions and related status information.

Common situations include:

**Ready**

The node is healthy and available for normal workload scheduling.

**NotReady**

The node is not reporting healthy operation.

Possible causes include:

* Kubelet failure.
* Container runtime failure.
* Network connectivity problems.
* Node resource pressure.
* Operating system problems.

**Unknown**

The control plane cannot determine the node's current health, commonly because it has stopped receiving node status updates.

Inspect node status:

```bash
kubectl get nodes
```

# 🗁 Node Heartbeats

Kubernetes uses node heartbeats to monitor node availability.

The kubelet periodically updates node status and renews its Lease object in the `kube-node-lease` namespace.

The control plane uses this information to determine whether a node is healthy.

When heartbeats stop arriving within the configured monitoring period, the node controller may mark the node as unhealthy.

Inspect node Lease objects:

```bash
kubectl get leases -n kube-node-lease
```

Inspect a specific Lease:

```bash
kubectl describe lease <node-name> -n kube-node-lease
```

Heartbeats help Kubernetes detect node communication failures and initiate appropriate recovery behavior.

# 🗁 Node Labels

Labels are key-value pairs attached to Kubernetes objects.

Node labels are commonly used to control workload placement and express node characteristics.

Examples include:

* Operating system.
* CPU architecture.
* Hardware type.
* Availability zone.
* Environment.
* Application-specific workload groups.

Display node labels:

```bash
kubectl get nodes --show-labels
```

Add a custom label:

```bash
kubectl label nodes worker-01 environment=production
```

Update an existing label:

```bash
kubectl label nodes worker-01 environment=staging --overwrite
```

Remove a label:

```bash
kubectl label nodes worker-01 environment-
```

Example Pod using a node selector:

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: production-pod

spec:
  nodeSelector:
    environment: production

  containers:
    - name: nginx
      image: nginx:stable
```

The Pod can be scheduled only onto nodes matching the specified label, subject to other scheduling constraints.

# 🗁 Node Taints and Pod Tolerations

Taints allow administrators to restrict which Pods can be scheduled onto particular nodes.

A taint contains:

* Key.
* Value.
* Effect.

The main taint effects are:

| Effect | Behavior |
|---|---|
| NoSchedule | Prevents scheduling Pods that do not tolerate the taint |
| PreferNoSchedule | Attempts to avoid scheduling non-tolerating Pods |
| NoExecute | Prevents scheduling and can evict existing non-tolerating Pods |

Add a taint:

```bash
kubectl taint nodes worker-01 dedicated=database:NoSchedule
```

A Pod can tolerate this taint:

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: database-pod

spec:
  tolerations:
    - key: dedicated
      operator: Equal
      value: database
      effect: NoSchedule

  containers:
    - name: database
      image: postgres:17
```

A toleration allows the Pod to be considered for scheduling onto the tainted node. It does not guarantee that the scheduler will select that node.

Remove a taint:

```bash
kubectl taint nodes worker-01 dedicated=database:NoSchedule-
```

Taints and tolerations are useful for workload isolation and specialized infrastructure.

# 🗁 Node Scheduling

Kubernetes uses the Scheduler to select appropriate nodes for Pods.

Scheduling decisions can consider:

* Available CPU and memory.
* Node selectors.
* Node affinity.
* Pod affinity.
* Pod anti-affinity.
* Taints and tolerations.
* Storage requirements.
* Topology constraints.

For example, a Pod requesting one CPU and 512 MiB of memory cannot be scheduled onto a node that does not have sufficient allocatable resources available.

Inspect scheduling events:

```bash
kubectl describe pod <pod-name>
```

A Pod that cannot be scheduled may show a `FailedScheduling` event.

# 🗁 Node Cordon

Cordon marks a node as unschedulable for new ordinary Pods.

Existing Pods continue running.

This operation is useful before performing maintenance.

Cordon a node:

```bash
kubectl cordon worker-01
```

Check node scheduling status:

```bash
kubectl get nodes
```

The node will be marked:

```text
SchedulingDisabled
```

Uncordon the node:

```bash
kubectl uncordon worker-01
```

Cordon does not terminate existing workloads. It only prevents normal scheduling of new Pods onto the node.

# 🗁 Node Drain

Drain prepares a node for maintenance by evicting eligible Pods from it.

Kubernetes attempts to gracefully terminate evictable workloads so that they can be recreated elsewhere when managed by appropriate controllers.

Drain a node:

```bash
kubectl drain worker-01
```

In some environments, additional options are required.

For example, to allow eviction of Pods using `emptyDir` volumes:

```bash
kubectl drain worker-01 --ignore-daemonsets --delete-emptydir-data
```

Important considerations:

* DaemonSet-managed Pods are not evicted by normal drain behavior.
* Pods managed directly without a suitable controller may prevent draining.
* PodDisruptionBudgets can restrict voluntary disruptions.
* Local ephemeral data may be lost when Pods are terminated.
* Stateful workloads may require additional planning.

After maintenance, allow scheduling again:

```bash
kubectl uncordon worker-01
```

# 🗁 Node Affinity

Node affinity allows administrators to express more advanced node placement rules than a simple node selector.

Two important forms are:

* `requiredDuringSchedulingIgnoredDuringExecution`: A hard scheduling requirement.
* `preferredDuringSchedulingIgnoredDuringExecution`: A scheduling preference.

Example:

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: affinity-pod

spec:
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
          - matchExpressions:
              - key: environment
                operator: In
                values:
                  - production

  containers:
    - name: nginx
      image: nginx:stable
```

This Pod requires a node with the label `environment=production` when scheduling occurs.

# 🗁 Node Resource Management

Kubernetes manages node resources through resource requests, limits, reservations, and scheduling policies.

Important resource types include:

**CPU**

CPU is a compressible resource. When a container exceeds its CPU limit, it may be throttled.

**Memory**

Memory is generally treated as a non-compressible resource. A container that exceeds its memory limit may be terminated with an out-of-memory condition.

**Ephemeral Storage**

Ephemeral storage is used for temporary files, container writable layers, and related local data.

**Pod Capacity**

A node also has a limit on the number of Pods it can host.

Example resource configuration:

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: resource-pod

spec:
  containers:
    - name: nginx
      image: nginx:stable

      resources:
        requests:
          cpu: "250m"
          memory: "256Mi"

        limits:
          cpu: "500m"
          memory: "512Mi"
```

Requests influence scheduling decisions, while limits constrain resource consumption at runtime.

# 🗁 Node Maintenance

Node maintenance involves temporarily removing a node from normal workload scheduling and performing operational tasks.

Common maintenance activities include:

* Operating system updates.
* Kernel updates.
* Container runtime upgrades.
* Kubernetes node component upgrades.
* Hardware replacement.
* Disk maintenance.
* Network configuration changes.
* Security patching.

A typical maintenance workflow:

```mermaid
flowchart TD
    A["Select Node"]
    B["Cordon Node"]
    C["Drain Eligible Workloads"]
    D["Perform Maintenance"]
    E["Validate Node Health"]
    F["Uncordon Node"]

    A --> B --> C --> D --> E --> F
```

Before draining, verify workload redundancy, PodDisruptionBudgets, storage dependencies, and application availability.

# 🗁 Node Autoscaling

Node autoscaling adjusts cluster computing capacity based on workload requirements.

When existing nodes cannot accommodate pending Pods, an autoscaler may provision additional nodes.

When nodes become underutilized, an autoscaler may remove suitable nodes after safely moving workloads.

Common node autoscaling solutions include:

* Cluster Autoscaler.
* Cloud provider node autoscaling integrations.
* Karpenter.

Node autoscaling is different from workload autoscaling.

| Autoscaling Type | Purpose |
|---|---|
| Horizontal Pod Autoscaler | Changes the number of Pod replicas |
| Vertical Pod Autoscaler | Adjusts container resource requests |
| Node Autoscaler | Adds or removes cluster nodes |

Node autoscaling requires compatible infrastructure provisioning and appropriate workload scheduling configuration.

# 🗁 Node Pools

A node pool is a group of nodes managed with shared configuration or infrastructure characteristics.

Node pools are common in managed Kubernetes services and infrastructure automation systems.

Examples include:

* General-purpose nodes.
* Memory-optimized nodes.
* CPU-optimized nodes.
* GPU-enabled nodes.
* Spot or preemptible nodes.
* Development nodes.
* Production nodes.

Node pools allow infrastructure teams to organize capacity according to application requirements.

Example node labels:

```bash
kubectl label nodes worker-01 node-pool=general
kubectl label nodes worker-02 node-pool=memory-optimized
kubectl label nodes worker-03 node-pool=gpu
```

Workloads can use selectors or affinity rules to target suitable node groups.

# 🗁 Node Security

Nodes execute application workloads and have access to important cluster resources.

Their security directly affects the security of the Kubernetes environment.

Important security practices include:

* Keep the operating system updated.
* Restrict administrative SSH access.
* Use secure container runtimes.
* Apply host firewall rules.
* Restrict access to the kubelet API.
* Protect node credentials and certificates.
* Apply least-privilege permissions.
* Monitor system logs.
* Use supported kernel security features.
* Avoid unnecessary services.
* Protect container runtime sockets.
* Separate sensitive workloads using appropriate isolation controls.

Kubelet authentication and authorization should be configured correctly to prevent unauthorized access to node operations.

# 🗁 Node Troubleshooting

Node problems can affect workload scheduling, application availability, and cluster health.

Common issues include:

| Problem | Possible Cause | Investigation |
|---|---|---|
| Node NotReady | Kubelet or runtime failure | Inspect kubelet status and node conditions |
| MemoryPressure | Insufficient memory | Inspect memory usage and Pod limits |
| DiskPressure | Insufficient disk capacity | Inspect filesystem and container storage |
| Pods Pending | Insufficient resources or scheduling constraints | Inspect Pod events |
| ImagePullBackOff | Registry or image problem | Inspect Pod events and image configuration |
| NetworkUnavailable | CNI or network configuration issue | Inspect networking components |
| Node unreachable | Hardware, network, or operating system failure | Inspect node connectivity and system logs |

**Inspect all nodes**

```bash
kubectl get nodes -o wide
```

**Inspect node conditions**

```bash
kubectl describe node <node-name>
```

**Inspect Pods on a node**

```bash
kubectl get pods -A -o wide \
  --field-selector spec.nodeName=<node-name>
```

**Inspect node resource usage**

```bash
kubectl top node <node-name>
```

**Inspect kubelet service**

```bash
sudo systemctl status kubelet
```

**Inspect kubelet logs**

```bash
sudo journalctl -u kubelet -n 100 --no-pager
```

**Inspect container runtime service**

For containerd installations:

```bash
sudo systemctl status containerd
```

These commands help identify whether a problem originates from Kubernetes configuration, node resources, the container runtime, or the underlying operating system.

# 🗁 Practical Node Administration Exercise

Use a development Kubernetes cluster to practice node administration.

**Step 1: List nodes**

```bash
kubectl get nodes -o wide
```

**Step 2: Inspect a node**

```bash
kubectl describe node <node-name>
```

**Step 3: Add a label**

```bash
kubectl label nodes <node-name> environment=testing
```

**Step 4: Verify the label**

```bash
kubectl get nodes --show-labels
```

**Step 5: Cordon the node**

```bash
kubectl cordon <node-name>
```

**Step 6: Verify scheduling status**

```bash
kubectl get nodes
```

**Step 7: Uncordon the node**

```bash
kubectl uncordon <node-name>
```

**Step 8: Verify node readiness**

```bash
kubectl get nodes
```

**Step 9: Remove the test label**

```bash
kubectl label nodes <node-name> environment-
```

Use a disposable development environment for exercises involving node draining or infrastructure maintenance.

# 🗁 Summary

Kubernetes Nodes provide the computing infrastructure required to execute containerized workloads.

The kubelet communicates with the control plane and manages assigned Pods. The container runtime executes containers, while kube-proxy or an equivalent networking implementation supports Service connectivity.

Important node administration concepts include:

* Node registration and status.
* Capacity and allocatable resources.
* Node conditions and heartbeats.
* Labels, taints, and tolerations.
* Scheduling and node affinity.
* Cordon and drain.
* Node maintenance and autoscaling.
* Node security and troubleshooting.

Effective node management is essential for maintaining cluster stability, workload availability, and efficient resource utilization.

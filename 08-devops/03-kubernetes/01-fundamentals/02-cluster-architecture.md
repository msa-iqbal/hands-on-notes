# Kubernetes Cluster Architecture

Kubernetes cluster architecture defines how control plane components, worker nodes, networking, storage, and container runtimes work together to manage containerized applications.

A Kubernetes cluster follows a distributed architecture. The control plane manages the cluster's desired state, while worker nodes execute application workloads.

Understanding this architecture is essential for deploying applications, diagnosing cluster failures, planning infrastructure, and operating Kubernetes in production.

# 🗁 What Is Kubernetes Cluster Architecture?

A Kubernetes cluster is a collection of machines that work together to run containerized workloads.

It consists of two primary groups of components:

* **Control Plane:** Manages the cluster, maintains its state, and coordinates workloads.
* **Worker Nodes:** Provide computing resources and run application Pods.

The control plane exposes the Kubernetes API, stores cluster state, schedules workloads, and coordinates controllers.

Worker nodes communicate with the control plane to receive workload instructions and report their status.

# 🗁 High-Level Kubernetes Architecture

The following diagram illustrates the relationship between the major components.

```mermaid
flowchart TB
    USER["Administrator / Developer"]
    CLI["kubectl / Kubernetes Clients"]

    subgraph CONTROL["Kubernetes Control Plane"]
        API["API Server"]
        ETCD[("etcd")]
        SCHED["Scheduler"]
        CM["Controller Manager"]
        CCM["Cloud Controller Manager"]
    end

    subgraph WORKERS["Worker Nodes"]
        subgraph NODE1["Worker Node 1"]
            K1["Kubelet"]
            CR1["Container Runtime"]
            P1["Application Pods"]
        end

        subgraph NODE2["Worker Node 2"]
            K2["Kubelet"]
            CR2["Container Runtime"]
            P2["Application Pods"]
        end
    end

    USER --> CLI
    CLI --> API
    API <--> ETCD
    API --> SCHED
    API --> CM
    API --> CCM
    API <--> K1
    API <--> K2
    K1 --> CR1
    CR1 --> P1
    K2 --> CR2
    CR2 --> P2
```

The API Server acts as the central communication interface between Kubernetes components.

# 🗁 Control Plane Architecture

The control plane manages the overall state of the Kubernetes cluster.

Its primary responsibilities include:

* Exposing the Kubernetes API.
* Maintaining cluster state.
* Scheduling Pods onto suitable nodes.
* Running controllers.
* Managing cluster-level resources.
* Coordinating infrastructure integrations.

The main control plane components are:

| Component | Responsibility |
|---|---|
| kube-apiserver | Exposes the Kubernetes API |
| etcd | Stores cluster state |
| kube-scheduler | Selects nodes for unscheduled Pods |
| kube-controller-manager | Runs core Kubernetes controllers |
| cloud-controller-manager | Integrates Kubernetes with cloud infrastructure |

The control plane can run on one or multiple machines, depending on the cluster design.

# 🗁 API Server

The API Server, implemented by `kube-apiserver`, is the central management interface of Kubernetes.

All standard administrative operations interact with the API Server.

For example, when an administrator executes:

```bash
kubectl apply -f deployment.yaml
```

The request is sent to the API Server.

The API Server performs several operations:

1. Receives the API request.
2. Authenticates the client.
3. Authorizes the requested operation.
4. Runs admission control.
5. Validates the resource configuration.
6. Persists the accepted state through the storage layer.

The API Server also provides the interface used by controllers, the scheduler, kubelets, and external Kubernetes clients.

Inspect the API Server endpoint:

```bash
kubectl cluster-info
```

Inspect API Server-related Pods in a kubeadm-based cluster:

```bash
kubectl get pods -n kube-system
```

In kubeadm installations, control plane components commonly run as static Pods.

# 🗁 etcd

etcd is a distributed, consistent key-value store used by Kubernetes to persist cluster state.

It stores information such as:

* Pod definitions.
* Deployment configurations.
* Service definitions.
* ConfigMaps.
* Secrets.
* Namespace information.
* Cluster metadata.
* Resource versions.

The API Server communicates with etcd to store and retrieve Kubernetes objects.

```mermaid
flowchart TD
    CLIENT["kubectl / Controllers"]
    API["API Server"]
    ETCD[("etcd Cluster")]

    CLIENT --> API
    API -->|"Read / Write"| ETCD
    ETCD -->|"Stored State"| API
```

Important etcd characteristics include:

* Distributed data storage.
* Strong consistency.
* Raft-based consensus.
* Leader-based coordination.
* Persistent storage.

In production, etcd should be protected carefully because losing its data can result in losing the cluster's persisted state.

Common operational requirements include:

* Regular backups.
* Reliable storage.
* Network connectivity between members.
* Monitoring.
* Access control.
* Encryption in transit.

# 🗁 kube-scheduler

The Kubernetes Scheduler determines which worker node should run a newly created Pod that has not yet been assigned to a node.

The scheduler evaluates scheduling requirements and available node resources.

Its responsibilities include:

* Identifying eligible nodes.
* Filtering nodes that cannot run the Pod.
* Scoring suitable nodes.
* Selecting a node.
* Binding the Pod to the selected node through the API Server.

Scheduling decisions can consider:

* CPU requests.
* Memory requests.
* Node selectors.
* Node affinity.
* Pod affinity and anti-affinity.
* Taints and tolerations.
* Topology constraints.
* Storage requirements.
* Scheduling policies.

Example Pod scheduling constraints:

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: web-pod

spec:
  nodeSelector:
    kubernetes.io/os: linux

  containers:
    - name: nginx
      image: nginx:stable
```

The scheduler selects a node matching the specified node selector and other scheduling requirements.

# 🗁 kube-controller-manager

The Controller Manager runs Kubernetes controllers responsible for maintaining the desired state of cluster resources.

A controller continuously observes the current state and compares it with the desired state.

When a difference is detected, it takes corrective action.

Examples of controllers include:

| Controller | Responsibility |
|---|---|
| Node Controller | Monitors node health |
| Deployment Controller | Manages Deployment resources |
| ReplicaSet Controller | Maintains desired Pod replicas |
| Job Controller | Manages Job execution |
| Namespace Controller | Handles namespace lifecycle |
| EndpointSlice Controller | Maintains EndpointSlice resources |
| Service Account Controller | Manages service account-related resources |

Example:

A Deployment specifies three replicas, but one Pod terminates unexpectedly.

The relevant controllers detect that the actual replica count is below the desired count and work to create a replacement.

```mermaid
flowchart TD
    A["Desired Replicas: 3"]
    B["Actual Replicas: 2"]
    C["Deployment / ReplicaSet Controllers"]
    D["Create Replacement Pod"]
    E["Actual Replicas: 3"]

    A --> C
    B --> C
    C --> D
    D --> E
```

This reconciliation process is one of Kubernetes' most important architectural principles.

# 🗁 Cloud Controller Manager

The Cloud Controller Manager integrates Kubernetes with supported cloud infrastructure providers.

It separates cloud-specific operations from the core Kubernetes control plane.

Its responsibilities may include:

* Managing cloud-backed node information.
* Provisioning or integrating load balancers.
* Managing cloud routes.
* Handling cloud-specific node lifecycle operations.

For example, creating a Kubernetes Service of type `LoadBalancer` may trigger a cloud provider integration to provision an external load balancer.

The Cloud Controller Manager is relevant when operating Kubernetes on infrastructure that supports an external cloud provider integration.

It is not required in every Kubernetes deployment.

# 🗁 Worker Node Architecture

Worker nodes provide the computing environment for application workloads.

A worker node typically contains three important components:

* kubelet.
* Container runtime.
* kube-proxy or an equivalent networking implementation.

It also runs supporting operating system services and networking components.

```mermaid
flowchart TB
    subgraph NODE["Worker Node"]
        KL["kubelet"]
        KP["kube-proxy / Networking Implementation"]
        CR["Container Runtime"]

        subgraph PODS["Pods"]
            P1["Frontend Pod"]
            P2["Backend Pod"]
            P3["Worker Pod"]
        end

        KL --> CR
        CR --> P1
        CR --> P2
        CR --> P3
    end

    API["Control Plane API Server"]
    API <--> KL
```

Each worker node must provide sufficient CPU, memory, storage, and networking capacity for its assigned workloads.

# 🗁 kubelet

The kubelet is the primary node agent responsible for ensuring that Pods assigned to its node are running as expected.

It communicates with the API Server and coordinates with the container runtime.

Its responsibilities include:

* Registering the node.
* Monitoring assigned Pods.
* Starting and stopping containers through the runtime.
* Reporting node status.
* Reporting Pod status.
* Executing configured health probes.
* Managing mounted volumes through supported integrations.

The kubelet receives Pod specifications and works to make the node's actual workload match the assigned configuration.

Inspect kubelet service status on a Linux node using systemd:

```bash
sudo systemctl status kubelet
```

View kubelet logs:

```bash
sudo journalctl -u kubelet -f
```

These commands apply to nodes where kubelet is installed and managed as a systemd service.

# 🗁 Container Runtime

The container runtime executes containers on worker nodes.

Kubernetes communicates with compatible runtimes through the Container Runtime Interface (CRI).

Common Kubernetes container runtimes include:

* containerd.
* CRI-O.

The runtime handles operations such as:

* Creating containers.
* Starting containers.
* Stopping containers.
* Managing container processes.
* Providing container execution environments.
* Managing container images and snapshots.

The runtime does not decide which node should run a Pod. That responsibility belongs to the scheduler.

The kubelet coordinates with the runtime to implement the Pod specification.

# 🗁 kube-proxy

kube-proxy is a network component that implements Kubernetes Service networking on nodes in many cluster configurations.

It watches Service and EndpointSlice information and configures network rules to support traffic forwarding.

Depending on the implementation, it may use:

* iptables.
* IPVS.

Some Kubernetes networking implementations replace kube-proxy with their own Service dataplane.

Therefore, kube-proxy is common but not universally required in every cluster architecture.

Inspect kube-proxy Pods where the component is deployed:

```bash
kubectl get pods -n kube-system -l k8s-app=kube-proxy
```

# 🗁 Kubernetes Networking Architecture

Kubernetes networking allows Pods, Services, and external clients to communicate.

Its architecture generally follows these principles:

* Every Pod receives an IP address.
* Pods can communicate with other Pods across nodes through the cluster network.
* Containers within the same Pod share a network namespace.
* Services provide stable virtual network endpoints.
* Network implementations provide the required connectivity.

Kubernetes commonly relies on a Container Network Interface (CNI) implementation to configure Pod networking.

Examples of CNI implementations include:

* Calico.
* Cilium.
* Flannel.
* Antrea.

```mermaid
flowchart TB
    CLIENT["External Client"]
    SERVICE["Kubernetes Service"]

    subgraph CLUSTER["Kubernetes Cluster"]
        subgraph NODE1["Worker Node 1"]
            P1["Frontend Pod"]
        end

        subgraph NODE2["Worker Node 2"]
            P2["Backend Pod"]
            P3["Backend Pod"]
        end

        CNI["Cluster Networking / CNI"]
    end

    CLIENT --> SERVICE
    SERVICE --> P2
    SERVICE --> P3
    P1 <--> CNI
    P2 <--> CNI
    P3 <--> CNI
```

Networking implementations may also provide network policies, encryption, observability, and advanced routing.

# 🗁 Kubernetes Storage Architecture

Kubernetes provides abstractions for attaching storage to workloads.

Storage architecture commonly involves:

* Volumes.
* PersistentVolumes.
* PersistentVolumeClaims.
* StorageClasses.
* CSI drivers.

A Pod can use ephemeral storage or persistent storage depending on application requirements.

The Container Storage Interface (CSI) allows storage providers to integrate with Kubernetes.

Examples of storage integrations include:

* Cloud block storage.
* Network-attached storage.
* Distributed storage systems.
* Local persistent storage.

```mermaid
flowchart TD
    APP["Application Pod"]
    PVC["PersistentVolumeClaim"]
    PV["PersistentVolume"]
    DRIVER["CSI Driver"]
    STORAGE["Storage Backend"]

    APP --> PVC
    PVC --> PV
    PV --> DRIVER
    DRIVER --> STORAGE
```

Persistent storage is particularly important for databases, stateful applications, and workloads that must retain data beyond a Pod's lifecycle.

# 🗁 Kubernetes Component Communication

Kubernetes components communicate primarily through the API Server.

The API Server acts as the central coordination point.

Examples:

| Component | Communication |
|---|---|
| kubectl | Sends API requests to API Server |
| Scheduler | Watches unscheduled Pods and updates scheduling decisions |
| Controller Manager | Watches resources and updates desired state |
| kubelet | Watches assigned workloads and reports node status |
| API Server | Reads and writes persistent state through etcd |
| Cloud Controller Manager | Coordinates cloud-specific resources through Kubernetes APIs and provider integrations |

The architecture does not require every component to communicate directly with every other component.

This centralized API model simplifies cluster coordination and access control.

# 🗁 Kubernetes Cluster Deployment Models

Kubernetes can be deployed in several infrastructure environments.

**Local development cluster**

Used for learning, testing, and application development.

Common tools include:

* Minikube.
* kind.
* Docker Desktop Kubernetes.

**Self-managed cluster**

Administrators provision and maintain the control plane and worker nodes.

Common environments include:

* Virtual machines.
* Physical servers.
* Private data centers.

**Managed Kubernetes**

A cloud provider operates significant parts of the Kubernetes control plane and infrastructure integration.

Examples include:

* Amazon Elastic Kubernetes Service (EKS).
* Azure Kubernetes Service (AKS).
* Google Kubernetes Engine (GKE).

The amount of operational responsibility transferred to the provider depends on the service and configuration.

# 🗁 Single-Node and Multi-Node Clusters

Kubernetes clusters can run on a single machine or across multiple machines.

**Single-node cluster**

A single machine runs the control plane and workloads.

Typical use cases:

* Learning.
* Local development.
* Testing.
* Small experiments.

**Multi-node cluster**

Multiple machines share the workload.

Typical use cases:

* Production applications.
* High availability.
* Workload distribution.
* Resource isolation.
* Infrastructure scalability.

| Feature | Single-node | Multi-node |
|---|---|---|
| Infrastructure | One machine | Multiple machines |
| Workload distribution | Limited | Across nodes |
| Fault tolerance | Limited | Can tolerate selected node failures |
| Resource capacity | Limited to one machine | Aggregated across nodes |
| Operational complexity | Lower | Higher |
| Common usage | Development | Production and larger environments |

Multiple nodes alone do not guarantee high availability. Control plane redundancy, etcd design, networking, storage, and workload distribution must also be configured correctly.

# 🗁 High Availability Architecture

A highly available Kubernetes control plane is designed to reduce the impact of individual component or machine failures.

Common design elements include:

* Multiple API Server instances.
* Multiple control plane nodes.
* A highly available API endpoint.
* An appropriately configured etcd cluster.
* Reliable networking.
* Redundant infrastructure.

A simplified architecture:

```mermaid
flowchart TB
    CLIENT["kubectl / Clients"]
    LB["Control Plane Load Balancer"]

    subgraph CP["Highly Available Control Plane"]
        API1["API Server 1"]
        API2["API Server 2"]
        API3["API Server 3"]

        ETCD1[("etcd Member 1")]
        ETCD2[("etcd Member 2")]
        ETCD3[("etcd Member 3")]
    end

    CLIENT --> LB
    LB --> API1
    LB --> API2
    LB --> API3

    API1 <--> ETCD1
    API2 <--> ETCD2
    API3 <--> ETCD3
```

An etcd cluster commonly uses an odd number of members to support quorum-based consensus.

For example, a three-member etcd cluster can tolerate one member failure while retaining quorum.

High availability requires careful failure-domain planning, not simply adding more machines.

# 🗁 Kubernetes Architecture and Reconciliation

Kubernetes uses a control-loop architecture.

Controllers continuously observe resources and attempt to reconcile actual state with desired state.

For example:

1. An administrator requests a Deployment with three replicas.
2. The API Server validates and stores the resource.
3. The Deployment controller observes the new Deployment.
4. A ReplicaSet is created or updated.
5. The ReplicaSet controller creates the required Pods.
6. The scheduler assigns unscheduled Pods to nodes.
7. Kubelets start the containers through their runtimes.
8. The nodes report workload status.

```mermaid
sequenceDiagram
    participant User
    participant API as API Server
    participant Store as etcd
    participant DC as Deployment Controller
    participant RC as ReplicaSet Controller
    participant S as Scheduler
    participant K as Kubelet
    participant CR as Container Runtime

    User->>API: Apply Deployment
    API->>Store: Persist desired state
    Store-->>API: Confirm storage
    DC->>API: Observe Deployment
    DC->>API: Create ReplicaSet
    RC->>API: Observe ReplicaSet
    RC->>API: Create Pods
    S->>API: Watch unscheduled Pods
    S->>API: Bind Pod to node
    K->>API: Observe assigned Pod
    K->>CR: Request container creation
    CR-->>K: Container running
    K->>API: Report Pod status
```

This process demonstrates how Kubernetes transforms declarative configuration into running application workloads.

# 🗁 Important Kubernetes Interfaces

Kubernetes uses several standardized interfaces to integrate with infrastructure components.

| Interface | Full Name | Purpose |
|---|---|---|
| CRI | Container Runtime Interface | Integrates container runtimes |
| CNI | Container Network Interface | Integrates networking implementations |
| CSI | Container Storage Interface | Integrates storage systems |

These interfaces allow Kubernetes to support different runtime, networking, and storage implementations without tightly coupling the core platform to a single provider.

# 🗁 Inspecting Cluster Architecture

The following commands help inspect a running Kubernetes cluster.

**View cluster information**

```bash
kubectl cluster-info
```

**List nodes**

```bash
kubectl get nodes -o wide
```

**Inspect node details**

```bash
kubectl describe node <node-name>
```

**List system Pods**

```bash
kubectl get pods -n kube-system -o wide
```

**View system namespaces**

```bash
kubectl get namespaces
```

**Inspect cluster events**

```bash
kubectl get events -A --sort-by=.metadata.creationTimestamp
```

**View available API resources**

```bash
kubectl api-resources
```

**Inspect node resource usage**

```bash
kubectl top nodes
```

The `kubectl top` command requires the Metrics API to be available, commonly through Metrics Server.

# 🗁 Common Architecture Problems

| Problem | Possible cause | Investigation |
|---|---|---|
| API Server unavailable | Control plane failure or network issue | Inspect API Server health and connectivity |
| Node NotReady | Kubelet, runtime, or network problem | Inspect node conditions and kubelet logs |
| Pods remain Pending | Insufficient resources or scheduling constraints | Inspect Pod events and scheduling decisions |
| Containers fail to start | Image, runtime, or configuration problem | Inspect Pod events and container logs |
| Services cannot reach Pods | Service selectors or networking issue | Inspect Services, EndpointSlices, and CNI |
| Cluster state problems | etcd availability or storage issue | Inspect etcd health and control plane logs |
| Persistent volume unavailable | Storage provider or CSI issue | Inspect PVC, PV, and CSI components |
| DNS resolution fails | Cluster DNS or network problem | Inspect DNS Pods and Service configuration |

# 🗁 Kubernetes Architecture Best Practices

* Separate control plane responsibilities from application workloads where appropriate.
* Use multiple control plane instances for production high availability.
* Protect etcd with secure access and regular backups.
* Monitor API Server and control plane health.
* Maintain reliable node networking.
* Use supported CRI, CNI, and CSI implementations.
* Plan CPU, memory, and storage capacity.
* Distribute critical workloads across suitable failure domains.
* Apply least-privilege access controls.
* Keep Kubernetes components compatible and supported.
* Document cluster topology and operational procedures.
* Test backup restoration and failure recovery.

# 🗁 Practical Architecture Inspection Exercise

Use an existing Kubernetes cluster to identify its major architectural components.

**Step 1: Inspect cluster information**

```bash
kubectl cluster-info
```

**Step 2: List all nodes**

```bash
kubectl get nodes -o wide
```

**Step 3: Inspect node details**

```bash
kubectl describe nodes
```

**Step 4: Inspect system workloads**

```bash
kubectl get pods -n kube-system -o wide
```

**Step 5: Identify system services**

```bash
kubectl get services -n kube-system
```

**Step 6: Inspect cluster events**

```bash
kubectl get events -A
```

**Step 7: Inspect API resources**

```bash
kubectl api-resources
```

**Step 8: Draw the architecture**

Document the following:

* Number of control plane nodes.
* Number of worker nodes.
* API Server location.
* etcd deployment model, if accessible.
* Container runtime.
* Networking implementation.
* Storage integration.
* Cluster DNS implementation.

Some managed Kubernetes services do not expose control plane internals directly. In those environments, document the provider-managed components using the provider's architecture documentation.

# 🗁 Summary

Kubernetes cluster architecture is based on cooperation between the control plane and worker nodes.

The control plane manages cluster state, scheduling, API access, and reconciliation. Worker nodes execute Pods through kubelets and container runtimes.

The most important architectural components are:

* API Server.
* etcd.
* Scheduler.
* Controller Manager.
* Cloud Controller Manager.
* kubelet.
* Container Runtime.
* kube-proxy or an equivalent networking implementation.
* CNI networking.
* CSI storage.

Understanding how these components communicate provides the foundation for Kubernetes administration, troubleshooting, scalability, and high availability.

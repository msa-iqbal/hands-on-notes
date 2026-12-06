# Kubernetes Control Plane

The Kubernetes Control Plane is the central management layer responsible for maintaining the desired state of a Kubernetes cluster.

It coordinates workloads, manages cluster resources, schedules Pods, and responds to changes in the cluster.

The control plane continuously works to ensure that the actual cluster state matches the desired state declared by users or automation systems.

Understanding the control plane is essential for Kubernetes administration, cluster troubleshooting, high availability, and production operations.

# 🗁 What Is the Kubernetes Control Plane?

The control plane is a collection of components that manage the Kubernetes cluster.

Its primary responsibilities include:

* Exposing the Kubernetes API.
* Managing cluster configuration and state.
* Scheduling workloads onto worker nodes.
* Monitoring resource conditions.
* Reconciling actual state with desired state.
* Managing cluster-level operations.
* Coordinating infrastructure integrations.

The control plane does not normally execute application containers itself. Application workloads are generally scheduled onto worker nodes.

# 🗁 Control Plane Components

The main Kubernetes control plane components are:

| Component | Primary Responsibility |
|---|---|
| kube-apiserver | Provides the Kubernetes API |
| etcd | Stores persistent cluster state |
| kube-scheduler | Assigns unscheduled Pods to nodes |
| kube-controller-manager | Runs core Kubernetes controllers |
| cloud-controller-manager | Integrates with cloud infrastructure |

These components cooperate through the Kubernetes API.

# 🗁 Control Plane Architecture

The following diagram illustrates the major control plane components and their relationships.

```mermaid
flowchart TB
    CLIENT["kubectl / API Clients"]

    subgraph CP["Kubernetes Control Plane"]
        API["kube-apiserver"]
        ETCD[("etcd")]
        SCHED["kube-scheduler"]
        CM["kube-controller-manager"]
        CCM["cloud-controller-manager"]
    end

    subgraph WORKERS["Worker Nodes"]
        K1["kubelet - Node 1"]
        K2["kubelet - Node 2"]
    end

    CLIENT --> API
    API <--> ETCD
    SCHED --> API
    CM --> API
    CCM --> API
    API <--> K1
    API <--> K2
```

The API Server is the central communication interface. Other control plane components observe or modify cluster resources through it.

# 🗁 kube-apiserver

The API Server is the frontend of the Kubernetes control plane.

It exposes a RESTful API that allows users, automation systems, and Kubernetes components to interact with cluster resources.

Common operations include:

* Creating resources.
* Reading resource information.
* Updating configurations.
* Deleting resources.
* Watching resource changes.
* Managing access permissions.

For example:

```bash
kubectl get pods
```

The `kubectl` client sends a request to the API Server, which returns the requested Pod information.

**Request processing**

The API Server processes requests through several stages:

1. Request authentication.
2. Request authorization.
3. Admission control.
4. Resource validation.
5. Persistence and response.

```mermaid
flowchart TD
    A["Incoming API Request"]
    B["Authentication"]
    C["Authorization"]
    D["Admission Control"]
    E["Validation"]
    F["Persist Through Storage Layer"]
    G["API Response"]

    A --> B --> C --> D --> E --> F --> G
```

Authentication verifies the identity of the requester.

Authorization determines whether that identity has permission to perform the requested operation.

Admission controllers can validate or modify requests before persistence.

# 🗁 Inspecting the API Server

Display cluster information:

```bash
kubectl cluster-info
```

List API resources:

```bash
kubectl api-resources
```

List API versions:

```bash
kubectl api-versions
```

Inspect the API Server endpoint from the current kubeconfig context:

```bash
kubectl config view --minify
```

In kubeadm-based clusters, API Server static Pod configuration is commonly located at:

```text
/etc/kubernetes/manifests/kube-apiserver.yaml
```

The actual location and deployment model may differ between Kubernetes distributions and managed services.

# 🗁 etcd

etcd is the persistent key-value database used by Kubernetes to store cluster state.

The API Server communicates with etcd to read and write Kubernetes objects.

Stored information includes:

* Pods.
* Deployments.
* Services.
* ConfigMaps.
* Secrets.
* Namespaces.
* Roles and RoleBindings.
* Cluster configuration metadata.

etcd uses the Raft consensus algorithm to maintain consistency across its members.

**Important etcd characteristics**

* Distributed storage.
* Strong consistency.
* Transaction support.
* Leader-based coordination.
* Replication across cluster members.
* Persistent data storage.

**Why etcd is important**

Kubernetes is largely declarative. The API Server stores the desired configuration, and controllers use that information to reconcile the cluster.

If etcd becomes unavailable, the control plane may be unable to persist or retrieve cluster state.

Existing application containers may continue running on worker nodes, but cluster management and recovery operations can be affected.

# 🗁 etcd High Availability

Production Kubernetes clusters commonly use an etcd cluster with multiple members.

For example, a three-member etcd cluster can tolerate one member failure while retaining quorum.

A five-member cluster can tolerate two member failures.

| Members | Quorum | Tolerated Failures |
|---:|---:|---:|
| 1 | 1 | 0 |
| 3 | 2 | 1 |
| 5 | 3 | 2 |
| 7 | 4 | 3 |

Quorum is required to commit changes.

Adding members increases fault tolerance but also introduces additional network, storage, and operational requirements.

# 🗁 kube-scheduler

The Scheduler determines which worker node should execute an unscheduled Pod.

It continuously watches for Pods that have not yet been assigned to a node.

Its scheduling process broadly includes two phases:

**Filtering**

The scheduler eliminates nodes that do not satisfy the Pod's requirements.

Filtering considerations include:

* Available CPU and memory.
* Node selectors.
* Node affinity.
* Taints and tolerations.
* Pod affinity and anti-affinity.
* Volume constraints.
* Topology requirements.

**Scoring**

The scheduler evaluates eligible nodes and ranks them according to scheduling preferences and configured scoring plugins.

The selected node is then assigned to the Pod through the API Server.

```mermaid
flowchart TD
    A["Unscheduled Pod"]
    B["Find Candidate Nodes"]
    C["Filter Ineligible Nodes"]
    D["Score Eligible Nodes"]
    E["Select Best Node"]
    F["Bind Pod to Node"]

    A --> B --> C --> D --> E --> F
```

The scheduler does not directly start containers. The kubelet on the selected node handles workload execution.

# 🗁 kube-controller-manager

The Controller Manager runs core Kubernetes controllers.

Each controller continuously observes specific resources and reconciles their actual state with the desired state.

Examples include:

| Controller | Responsibility |
|---|---|
| Node Controller | Monitors node availability |
| Deployment Controller | Manages Deployment resources |
| ReplicaSet Controller | Maintains desired Pod replicas |
| Job Controller | Manages Job execution |
| Namespace Controller | Handles namespace lifecycle |
| Service Account Controller | Manages service account resources |
| EndpointSlice Controller | Maintains EndpointSlice resources |

**Controller reconciliation example**

Suppose a Deployment declares three replicas.

The actual cluster currently has only two running Pods.

The ReplicaSet controller detects the difference and works to create another Pod.

```mermaid
flowchart TD
    A["Desired State: 3 Replicas"]
    B["Actual State: 2 Replicas"]
    C["Controller Detects Difference"]
    D["Create Replacement Pod"]
    E["Actual State: 3 Replicas"]

    A --> C
    B --> C
    C --> D
    D --> E
```

This process continues throughout the lifetime of the resource.

Controllers are designed to be continuously reconciliatory rather than executing a single deployment operation and stopping.

# 🗁 cloud-controller-manager

The Cloud Controller Manager connects Kubernetes with supported cloud infrastructure providers.

It handles cloud-specific operations that should not be tightly coupled to the core Kubernetes control plane.

Its responsibilities may include:

* Cloud node lifecycle integration.
* Cloud-specific node information.
* External load balancer management.
* Cloud route management.

For example, a cloud integration may provision an external load balancer when a Service of type `LoadBalancer` is created.

Not every Kubernetes cluster requires a Cloud Controller Manager. Its use depends on the infrastructure and provider integration.

# 🗁 Control Plane Communication Flow

Control plane components coordinate through the API Server.

Consider creating a Deployment with three replicas.

The process generally works as follows:

1. The administrator submits a Deployment manifest.
2. The API Server authenticates and validates the request.
3. The accepted resource is persisted in etcd.
4. The Deployment controller observes the new resource.
5. The controller creates or updates a ReplicaSet.
6. The ReplicaSet controller creates the required Pods.
7. The Scheduler selects nodes for unscheduled Pods.
8. The API Server records the scheduling assignments.
9. Kubelets observe assigned Pods and start their containers.
10. Kubelets report the resulting workload status.

```mermaid
sequenceDiagram
    participant U as User
    participant API as API Server
    participant E as etcd
    participant DC as Deployment Controller
    participant RC as ReplicaSet Controller
    participant S as Scheduler
    participant K as Kubelet

    U->>API: Create Deployment
    API->>E: Persist Deployment
    E-->>API: Confirm
    DC->>API: Observe Deployment
    DC->>API: Create ReplicaSet
    RC->>API: Observe ReplicaSet
    RC->>API: Create Pods
    S->>API: Observe Unscheduled Pods
    S->>API: Assign Nodes
    K->>API: Observe Assigned Pods
    K->>K: Start Containers
    K->>API: Report Pod Status
```

This workflow illustrates how the control plane coordinates workload creation without directly executing application containers.

# 🗁 Control Plane Deployment Models

Kubernetes control planes can be deployed in different ways.

**Stacked control plane**

The control plane components and etcd members run together on the same machines.

This design is commonly used by kubeadm installations.

Advantages:

* Simpler infrastructure.
* Fewer machines.
* Straightforward initial deployment.

Disadvantages:

* Control plane and etcd failures may affect the same machine.
* Resource contention can affect both services.

**External etcd**

The control plane and etcd run on separate machines.

Advantages:

* Separates etcd infrastructure from control plane nodes.
* Allows independent resource planning.
* Provides additional architectural flexibility.

Disadvantages:

* Requires more infrastructure.
* Introduces additional network dependencies.
* Requires separate etcd operations and maintenance.

```mermaid
flowchart TB
    subgraph STACKED["Stacked Control Plane"]
        CP1["Control Plane Node 1"]
        CP2["Control Plane Node 2"]
        CP3["Control Plane Node 3"]

        E1[("etcd 1")]
        E2[("etcd 2")]
        E3[("etcd 3")]

        CP1 --- E1
        CP2 --- E2
        CP3 --- E3
    end

    subgraph EXTERNAL["External etcd Architecture"]
        C1["Control Plane Node 1"]
        C2["Control Plane Node 2"]
        C3["Control Plane Node 3"]

        EE1[("External etcd 1")]
        EE2[("External etcd 2")]
        EE3[("External etcd 3")]

        C1 --> EE1
        C2 --> EE2
        C3 --> EE3
    end
```

# 🗁 Control Plane High Availability

A production control plane should avoid depending on a single machine or endpoint.

Common high-availability components include:

* Multiple API Server instances.
* A load balancer or equivalent highly available API endpoint.
* Multiple control plane nodes.
* A resilient etcd cluster.
* Reliable network connectivity.
* Appropriate backup and recovery procedures.

A simplified high-availability architecture:

```mermaid
flowchart TB
    CLIENT["Kubernetes Clients"]
    LB["Highly Available API Endpoint"]

    subgraph CONTROL["Control Plane Nodes"]
        API1["API Server 1"]
        API2["API Server 2"]
        API3["API Server 3"]
    end

    subgraph STORAGE["etcd Cluster"]
        E1[("etcd 1")]
        E2[("etcd 2")]
        E3[("etcd 3")]
    end

    CLIENT --> LB
    LB --> API1
    LB --> API2
    LB --> API3

    API1 <--> E1
    API2 <--> E2
    API3 <--> E3
```

A highly available API endpoint allows clients and worker nodes to continue communicating with the control plane when an individual API Server instance becomes unavailable.

The actual design must also account for etcd quorum, network failure domains, certificates, and load balancer health checks.

# 🗁 Control Plane Failure Scenarios

Understanding control plane failures helps administrators distinguish management-plane problems from workload execution problems.

| Failure | Potential impact |
|---|---|
| API Server unavailable | Kubernetes API operations fail |
| etcd unavailable | Cluster state cannot be reliably accessed or persisted |
| Scheduler unavailable | New unscheduled Pods cannot be assigned |
| Controller Manager unavailable | Reconciliation and controller operations are delayed |
| Cloud Controller Manager unavailable | Cloud-specific reconciliation may be interrupted |

An existing application container may continue running even when some control plane components become unavailable.

However, new scheduling, resource updates, automated recovery, and other management operations may be affected.

# 🗁 Inspecting Control Plane Components

The following commands are useful when investigating a Kubernetes control plane.

**List control plane and system Pods**

```bash
kubectl get pods -n kube-system -o wide
```

**Filter common control plane component names**

```bash
kubectl get pods -n kube-system | grep -E 'kube-apiserver|kube-scheduler|kube-controller-manager|etcd'
```

**Inspect a control plane Pod**

```bash
kubectl describe pod <pod-name> -n kube-system
```

**Inspect control plane logs**

```bash
kubectl logs -n kube-system <pod-name>
```

**Inspect node conditions**

```bash
kubectl describe nodes
```

**Inspect recent cluster events**

```bash
kubectl get events -A --sort-by=.metadata.creationTimestamp
```

**Inspect component health endpoints**

Some Kubernetes components expose health endpoints, depending on their configuration and distribution.

For example, the API Server exposes health-related endpoints:

```text
/livez
/readyz
/healthz
```

The `/healthz` endpoint is deprecated in favor of `/livez` and `/readyz` for modern Kubernetes health checking.

# 🗁 Control Plane Security

The control plane has access to sensitive cluster information and administrative operations.

Its security is therefore critical.

Important practices include:

* Protect API Server access with authentication.
* Apply least-privilege authorization through RBAC.
* Use TLS for component communication.
* Restrict etcd network access.
* Encrypt Kubernetes Secrets at rest where appropriate.
* Protect control plane certificates and private keys.
* Keep control plane components updated.
* Audit sensitive API operations.
* Restrict administrative access to control plane machines.
* Back up etcd securely.

The API Server should not be treated as an unrestricted administrative endpoint.

# 🗁 Control Plane Best Practices

* Use a highly available control plane for production environments.
* Maintain an appropriate etcd quorum.
* Monitor API Server latency, errors, and availability.
* Monitor scheduler and controller health.
* Back up etcd regularly and test restoration.
* Secure control plane network communication.
* Use RBAC to restrict API access.
* Avoid unnecessary workloads on control plane nodes.
* Maintain compatible Kubernetes component versions.
* Document failure recovery procedures.
* Test control plane failure scenarios.
* Monitor certificate expiration.

# 🗁 Practical Control Plane Inspection

Use a running Kubernetes cluster to inspect its control plane.

**Step 1: Display cluster information**

```bash
kubectl cluster-info
```

**Step 2: List system components**

```bash
kubectl get pods -n kube-system -o wide
```

**Step 3: Identify control plane nodes**

```bash
kubectl get nodes -o wide
```

**Step 4: Inspect API resources**

```bash
kubectl api-resources
```

**Step 5: Inspect recent cluster events**

```bash
kubectl get events -A --sort-by=.metadata.creationTimestamp
```

**Step 6: Inspect control plane Pod details**

```bash
kubectl describe pods -n kube-system
```

**Step 7: Document the architecture**

Record:

* API Server deployment model.
* Number of control plane nodes.
* Scheduler deployment.
* Controller Manager deployment.
* etcd topology, if accessible.
* API endpoint and load balancing.
* High-availability configuration.
* Backup and recovery approach.

Managed Kubernetes services may hide or operate control plane components on behalf of the customer. In such environments, use the provider's documented architecture and available monitoring interfaces.

# 🗁 Summary

The Kubernetes Control Plane manages the cluster's desired state and coordinates the execution of workloads.

Its major components have distinct responsibilities:

* **API Server:** Provides the Kubernetes management interface.
* **etcd:** Stores persistent cluster state.
* **Scheduler:** Assigns Pods to suitable worker nodes.
* **Controller Manager:** Runs controllers that reconcile cluster resources.
* **Cloud Controller Manager:** Integrates Kubernetes with supported cloud infrastructure.

These components work together to maintain cluster consistency, schedule workloads, and automate operational tasks.

A reliable control plane is fundamental to Kubernetes availability, scalability, and production stability.

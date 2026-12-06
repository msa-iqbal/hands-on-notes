# Kubernetes Basics

Kubernetes is a container orchestration platform that automates the deployment, scaling, networking, and management of containerized applications.

It provides a declarative system where users define the desired state of their applications, and Kubernetes continuously works to maintain that state.

Understanding Kubernetes basics requires learning its core concepts, architecture, objects, workloads, networking model, and command-line operations.

# 🗁 What Is Kubernetes?

Kubernetes, commonly abbreviated as K8s, is an open-source platform for managing containerized workloads across clusters of machines.

It provides a unified API for managing applications regardless of the underlying infrastructure.

Kubernetes can operate on:

* Local development machines.
* Virtual machines.
* Physical servers.
* Private data centers.
* Public cloud infrastructure.
* Hybrid infrastructure.

Kubernetes is maintained by the Cloud Native Computing Foundation (CNCF).

# 🗁 Why Kubernetes Is Used

Traditional container management becomes increasingly difficult as applications grow.

Consider an application containing:

* Frontend containers.
* Backend API containers.
* Database containers.
* Background workers.
* Message brokers.
* Caching services.

Managing all these components manually introduces operational complexity.

Kubernetes automates many responsibilities.

| Requirement | Kubernetes capability |
|---|---|
| Application deployment | Deployments and other workload controllers |
| Container scheduling | Scheduler |
| Application scaling | Replica management and autoscaling |
| Service discovery | Services and cluster DNS |
| Load distribution | Services and networking integrations |
| Failure recovery | Controllers and health probes |
| Configuration management | ConfigMaps |
| Sensitive configuration | Secrets |
| Persistent storage | Volumes and storage APIs |
| Application updates | Rolling updates |
| Resource management | Requests, limits, and quotas |

# 🗁 Kubernetes Core Concepts

The most important Kubernetes concepts include:

**Cluster**

A collection of machines that run Kubernetes workloads.

**Node**

A machine participating in a Kubernetes cluster.

**Pod**

The smallest deployable unit in Kubernetes. A Pod contains one or more containers sharing networking and storage resources.

**Deployment**

A resource that manages stateless application Pods and their desired replica count.

**ReplicaSet**

A controller that maintains a specified number of Pod replicas.

**Service**

A resource that provides a stable network endpoint for accessing a group of Pods.

**Namespace**

A logical mechanism for organizing and isolating Kubernetes resources within a cluster.

**ConfigMap**

A resource for storing non-sensitive application configuration.

**Secret**

A resource for storing sensitive configuration data.

**PersistentVolume**

A representation of storage resources available to a cluster.

# 🗁 Kubernetes Cluster

A Kubernetes cluster is the complete environment in which Kubernetes operates.

It consists of:

* Control plane components.
* Worker nodes.
* Cluster networking.
* Storage integrations.
* Container runtime components.

```mermaid id="3v4z1n"
flowchart TD
    U["Administrator"] --> K["kubectl"]
    K --> API["Kubernetes API Server"]

    subgraph Cluster["Kubernetes Cluster"]
        subgraph CP["Control Plane"]
            API
            ETCD["etcd"]
            SCHED["Scheduler"]
            CM["Controller Manager"]
        end

        subgraph W1["Worker Node 1"]
            K1["Kubelet"]
            P1["Application Pods"]
        end

        subgraph W2["Worker Node 2"]
            K2["Kubelet"]
            P2["Application Pods"]
        end

        API --> K1
        API --> K2
        SCHED --> W1
        SCHED --> W2
    end
```

The control plane manages cluster operations, while worker nodes execute application workloads.

# 🗁 Kubernetes Control Plane

The control plane manages the overall state of a Kubernetes cluster.

Its major components include:

* API Server.
* etcd.
* Scheduler.
* Controller Manager.
* Cloud Controller Manager, when required by the infrastructure integration.

The control plane receives configuration changes, stores cluster state, schedules workloads, and manages reconciliation.

Detailed control plane architecture is covered in the dedicated control-plane documentation.

# 🗁 Kubernetes Worker Nodes

Worker nodes provide the computing resources required to run application workloads.

A worker node commonly contains:

* Kubelet.
* Container runtime.
* Kube-proxy or an equivalent networking implementation.

Worker nodes run Pods scheduled by the control plane.

The number of Pods a node can run depends on available resources, networking configuration, cluster limits, and scheduling constraints.

# 🗁 Kubernetes Pods

A Pod is the smallest deployable unit in Kubernetes.

It contains one or more containers that share:

* Network namespace.
* Pod IP address.
* Port space.
* Configured storage volumes.
* Lifecycle context.

Most application Pods contain a single primary application container.

Example Pod manifest:

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: nginx-pod

spec:
  containers:
    - name: nginx
      image: nginx:stable

      ports:
        - containerPort: 80
```

Create the Pod:

```bash
kubectl apply -f pod.yaml
```

List Pods:

```bash
kubectl get pods
```

Inspect a Pod:

```bash
kubectl describe pod nginx-pod
```

Pods are generally ephemeral. For most production applications, use workload controllers such as Deployments rather than creating individual Pods manually.

# 🗁 Kubernetes Deployments

A Deployment manages a set of application Pods through ReplicaSets.

It supports:

* Declarative updates.
* Replica management.
* Rolling updates.
* Rollbacks.
* Application replacement.

Example:

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: nginx-deployment

spec:
  replicas: 3

  selector:
    matchLabels:
      app: nginx

  template:
    metadata:
      labels:
        app: nginx

    spec:
      containers:
        - name: nginx
          image: nginx:stable

          ports:
            - containerPort: 80
```

Create the Deployment:

```bash
kubectl apply -f deployment.yaml
```

Inspect it:

```bash
kubectl get deployments
```

View its Pods:

```bash
kubectl get pods -l app=nginx
```

The Deployment controller works to maintain three replicas.

# 🗁 Kubernetes Services

Pods are replaceable and their IP addresses can change.

A Service provides a stable network endpoint for accessing a group of Pods.

Example:

```yaml
apiVersion: v1
kind: Service

metadata:
  name: nginx-service

spec:
  selector:
    app: nginx

  ports:
    - protocol: TCP
      port: 80
      targetPort: 80

  type: ClusterIP
```

Create the Service:

```bash
kubectl apply -f service.yaml
```

List Services:

```bash
kubectl get services
```

The Service selects Pods using matching labels.

# 🗁 Kubernetes Namespaces

Namespaces organize Kubernetes resources into logical groups.

Common uses include:

* Development environments.
* Testing environments.
* Production workloads.
* Team-based resource organization.
* Administrative separation.

List namespaces:

```bash
kubectl get namespaces
```

Create a namespace:

```bash
kubectl create namespace development
```

Deploy an application into a namespace:

```bash
kubectl apply \
  -f deployment.yaml \
  -n development
```

List Pods in a namespace:

```bash
kubectl get pods -n development
```

Namespaces provide organizational and API-level separation, but they are not a complete security boundary by themselves.

# 🗁 Kubernetes Labels and Selectors

Labels are key-value metadata attached to Kubernetes objects.

They help organize and identify related resources.

Example:

```yaml
metadata:
  labels:
    app: web
    environment: production
    tier: frontend
```

Selectors identify resources based on their labels.

Example:

```bash
kubectl get pods -l app=web
```

A Service can use a selector to identify the Pods receiving traffic.

Labels are fundamental to Kubernetes resource management.

# 🗁 Kubernetes Annotations

Annotations attach additional metadata to Kubernetes objects.

Unlike labels, annotations are not primarily designed for resource selection.

They can store:

* Deployment information.
* Build metadata.
* Documentation links.
* Configuration references.
* Tool-specific metadata.

Example:

```yaml
metadata:
  annotations:
    description: "Production frontend application"
    owner: "platform-team"
```

Annotations are useful for tools and automation that need additional object metadata.

# 🗁 Kubernetes Declarative Configuration

Kubernetes supports declarative configuration through YAML or JSON manifests.

A manifest describes the desired configuration of an API object.

Example:

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: web-app

spec:
  replicas: 2

  selector:
    matchLabels:
      app: web-app

  template:
    metadata:
      labels:
        app: web-app

    spec:
      containers:
        - name: web
          image: nginx:stable
```

Apply the configuration:

```bash
kubectl apply -f deployment.yaml
```

Inspect the configuration:

```bash
kubectl get deployment web-app -o yaml
```

Declarative management makes infrastructure configuration easier to version, review, reproduce, and automate.

# 🗁 Kubernetes Imperative vs Declarative Management

Kubernetes supports both imperative and declarative operations.

**Imperative approach**

You directly execute commands to create or modify resources.

Example:

```bash
kubectl create deployment nginx --image=nginx:stable
```

Scale a Deployment:

```bash
kubectl scale deployment nginx --replicas=3
```

**Declarative approach**

You define the desired state in a manifest.

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: nginx

spec:
  replicas: 3

  selector:
    matchLabels:
      app: nginx

  template:
    metadata:
      labels:
        app: nginx

    spec:
      containers:
        - name: nginx
          image: nginx:stable
```

Apply it:

```bash
kubectl apply -f nginx.yaml
```

| Aspect | Imperative | Declarative |
|---|---|---|
| Method | Direct commands | Configuration manifests |
| State definition | Individual operations | Desired state |
| Version control | Less convenient | Well suited |
| Automation | Possible | Well suited |
| Reproducibility | Requires command history or scripts | Easier through stored manifests |
| Typical usage | Quick operations and troubleshooting | Infrastructure and application management |

Declarative configuration is generally preferred for production infrastructure management.

# 🗁 Kubernetes API

The Kubernetes API is the central interface for managing cluster resources.

The API Server receives requests from:

* kubectl.
* Controllers.
* Scheduler.
* Operators.
* External automation systems.
* Kubernetes clients.

Most Kubernetes resources are represented through API objects.

Inspect available API resources:

```bash
kubectl api-resources
```

Inspect API versions:

```bash
kubectl api-versions
```

View the API Server endpoint:

```bash
kubectl cluster-info
```

The API is also the foundation for Kubernetes automation and integration with external systems.

# 🗁 Kubernetes Container Runtime

Kubernetes requires a container runtime to execute containers.

The runtime is responsible for creating and managing container processes.

Common runtimes include:

* containerd.
* CRI-O.

Kubernetes communicates with compatible runtimes through the Container Runtime Interface (CRI).

Docker Engine can still be used to build container images. However, Kubernetes removed its built-in dockershim integration in Kubernetes 1.24, so Docker Engine is no longer directly supported as a built-in Kubernetes runtime through dockershim.

OCI-compatible images built using Docker or other tools can run through compatible Kubernetes container runtimes.

# 🗁 Kubernetes Desired State

Desired state describes how Kubernetes resources should look and behave.

For example:

```yaml
spec:
  replicas: 3
```

This declares that a Deployment should maintain three replicas.

Actual state represents what currently exists in the cluster.

Kubernetes controllers continuously compare these states.

```mermaid id="8qj1sm"
flowchart TD
    A["Desired State"] --> C["Controller"]
    B["Actual State"] --> C
    C --> D{"States Match?"}
    D -->|No| E["Take Corrective Action"]
    E --> B
    D -->|Yes| F["Continue Observing"]
    F --> C
```

This mechanism is known as reconciliation.

It allows Kubernetes to recover from many failures without requiring administrators to manually recreate every workload.

# 🗁 Kubernetes Resource Management

Kubernetes schedules Pods according to available resources and workload requirements.

Important resource types include:

* CPU.
* Memory.
* Ephemeral storage.
* Extended resources such as GPUs.

Example:

```yaml
resources:
  requests:
    cpu: "250m"
    memory: "128Mi"

  limits:
    cpu: "500m"
    memory: "256Mi"
```

Requests represent the resources Kubernetes uses when making scheduling decisions.

Limits define resource consumption boundaries enforced by the container runtime and operating system.

Correct resource configuration improves scheduling efficiency and helps prevent resource exhaustion.

# 🗁 Kubernetes Health Checks

Kubernetes provides probes to evaluate container health and readiness.

**Liveness probe**

Determines whether a container should be restarted.

**Readiness probe**

Determines whether a container is ready to receive traffic.

**Startup probe**

Allows applications with longer startup times to initialize before liveness and readiness checks become active.

Example:

```yaml
containers:
  - name: web
    image: nginx:stable

    ports:
      - containerPort: 80

    startupProbe:
      httpGet:
        path: /
        port: 80
      failureThreshold: 30
      periodSeconds: 5

    readinessProbe:
      httpGet:
        path: /
        port: 80
      periodSeconds: 10

    livenessProbe:
      httpGet:
        path: /
        port: 80
      periodSeconds: 20
```

Probe endpoints should reflect actual application health rather than simply confirming that a process exists.

# 🗁 Kubernetes Scaling Basics

Scaling changes the capacity of an application by adjusting its replicas or available infrastructure.

Manual scaling:

```bash
kubectl scale deployment nginx --replicas=5
```

Inspect replica status:

```bash
kubectl get deployment nginx
```

Kubernetes also supports automatic scaling through resources such as the Horizontal Pod Autoscaler.

Autoscaling is covered in more detail in dedicated workload and resource-management topics.

# 🗁 Essential kubectl Commands

The `kubectl` command-line tool is used to interact with Kubernetes clusters.

**Cluster information**

```bash
kubectl cluster-info
kubectl get nodes
kubectl version
```

**Workloads**

```bash
kubectl get pods
kubectl get deployments
kubectl get replicasets
```

**Services and networking**

```bash
kubectl get services
kubectl get endpointslices
kubectl get ingress
```

**Resource inspection**

```bash
kubectl describe pod nginx-pod
kubectl get pod nginx-pod -o yaml
kubectl explain deployment
```

**Application logs**

```bash
kubectl logs nginx-pod
```

**Execute commands inside a container**

```bash
kubectl exec -it nginx-pod -- sh
```

**Apply and delete resources**

```bash
kubectl apply -f deployment.yaml
kubectl delete -f deployment.yaml
```

# 🗁 Common Kubernetes Terminology

| Term | Meaning |
|---|---|
| Cluster | Collection of Kubernetes nodes |
| Node | Machine participating in a cluster |
| Control Plane | Components managing cluster state |
| Worker Node | Node that runs application workloads |
| Pod | Smallest deployable Kubernetes unit |
| Container | Application process environment |
| Deployment | Controller for stateless application workloads |
| ReplicaSet | Maintains a desired number of Pods |
| Service | Stable network endpoint |
| Namespace | Logical resource organization |
| Manifest | YAML or JSON resource definition |
| Reconciliation | Process of matching actual and desired states |
| Scheduler | Component that assigns Pods to nodes |
| Kubelet | Node agent responsible for managing Pods |
| Container Runtime | Software that executes containers |
| CRI | Container Runtime Interface |
| CNI | Container Network Interface |
| CSI | Container Storage Interface |

# 🗁 Common Beginner Mistakes

| Mistake | Why it is problematic | Better approach |
|---|---|---|
| Creating standalone Pods for production | Pods are ephemeral | Use Deployments or appropriate controllers |
| Confusing Docker with Kubernetes | They serve different purposes | Understand image building versus orchestration |
| Ignoring resource requests | Scheduling becomes less predictable | Define appropriate requests |
| Exposing every Pod directly | Creates unnecessary network exposure | Use Services and controlled ingress |
| Hardcoding configuration | Makes environment changes difficult | Use ConfigMaps and Secrets |
| Ignoring health probes | Unhealthy applications may receive traffic | Configure appropriate probes |
| Running everything in one namespace | Reduces organizational clarity | Use namespaces appropriately |
| Treating Secrets as automatically encrypted | Default storage behavior may not meet security requirements | Configure encryption and access controls |
| Using mutable image tags without controls | Deployments may become unpredictable | Pin image versions and digests |
| Ignoring cluster monitoring | Problems become difficult to diagnose | Monitor nodes, workloads, and applications |

# 🗁 Kubernetes Best Practices

* Use Deployments for stateless applications.
* Use appropriate workload controllers for stateful and batch workloads.
* Define resource requests and limits.
* Configure health probes.
* Use labels and selectors consistently.
* Organize resources with namespaces.
* Manage infrastructure declaratively.
* Keep container images updated.
* Use least-privilege RBAC permissions.
* Protect sensitive configuration.
* Monitor cluster and application health.
* Use persistent storage for important data.
* Automate application deployments.
* Maintain backups and recovery procedures.

# 🗁 Practical Learning Exercise

Create a simple Kubernetes application using a Deployment and Service.

**Step 1: Create a Deployment**

Save the following as `nginx-deployment.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: nginx

spec:
  replicas: 2

  selector:
    matchLabels:
      app: nginx

  template:
    metadata:
      labels:
        app: nginx

    spec:
      containers:
        - name: nginx
          image: nginx:stable

          ports:
            - containerPort: 80
```

Apply it:

```bash
kubectl apply -f nginx-deployment.yaml
```

**Step 2: Verify the Pods**

```bash
kubectl get pods -o wide
```

**Step 3: Create a Service**

Save the following as `nginx-service.yaml`:

```yaml
apiVersion: v1
kind: Service

metadata:
  name: nginx-service

spec:
  selector:
    app: nginx

  ports:
    - port: 80
      targetPort: 80

  type: ClusterIP
```

Apply it:

```bash
kubectl apply -f nginx-service.yaml
```

**Step 4: Inspect the Service**

```bash
kubectl get service nginx-service
```

**Step 5: Test the Application**

Start a temporary client Pod:

```bash
kubectl run test-client \
  --image=curlimages/curl \
  --restart=Never \
  --command -- sleep 3600
```

Execute a request:

```bash
kubectl exec test-client -- \
  curl -I http://nginx-service
```

**Step 6: Scale the Application**

```bash
kubectl scale deployment nginx --replicas=4
```

Verify the replica count:

```bash
kubectl get pods -l app=nginx
```

**Step 7: Clean Up**

```bash
kubectl delete -f nginx-service.yaml
kubectl delete -f nginx-deployment.yaml
kubectl delete pod test-client
```

# 🗁 Summary

Kubernetes basics provide the foundation for understanding container orchestration.

The most important concepts are:

* Kubernetes clusters and nodes.
* Control plane and worker nodes.
* Pods and Deployments.
* Services and namespaces.
* Labels and selectors.
* Declarative configuration.
* Kubernetes API.
* Container runtimes.
* Desired-state reconciliation.
* Resource management.
* Health probes.
* Scaling and kubectl commands.

Understanding these concepts makes it easier to work with advanced Kubernetes features such as scheduling, networking, persistent storage, security, Helm, and troubleshooting.

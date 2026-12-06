# Kubernetes

Kubernetes is an open-source container orchestration platform used to deploy, manage, scale, and operate containerized applications across clusters of machines.

As applications grow, managing containers manually becomes difficult. Organizations need automated mechanisms for container scheduling, service discovery, load balancing, health monitoring, scaling, configuration management, and application recovery.

Kubernetes provides these capabilities through a declarative orchestration model.

It allows developers and infrastructure engineers to describe the desired state of an application while Kubernetes continuously works to maintain that state.

# 🗁 What Is Kubernetes?

Kubernetes, commonly abbreviated as K8s, is a container orchestration system originally developed at Google and now maintained by the Cloud Native Computing Foundation (CNCF).

It manages containerized workloads across multiple machines called nodes.

Kubernetes automates tasks such as:

* Container deployment.
* Application scaling.
* Container scheduling.
* Service discovery.
* Load balancing.
* Health monitoring.
* Automatic recovery.
* Configuration management.
* Secret management.
* Rolling updates.
* Application rollbacks.
* Storage orchestration.

Kubernetes does not build application containers. It orchestrates containers produced by tools such as Docker and other OCI-compatible image builders.

# 🗁 Why Kubernetes Is Needed

Running a few containers manually is relatively straightforward.

However, production environments may contain hundreds or thousands of containers distributed across multiple servers.

Without orchestration, administrators must manually handle:

* Container placement.
* Failed container recovery.
* Application scaling.
* Network communication.
* Load distribution.
* Deployment updates.
* Configuration consistency.
* Resource allocation.

Kubernetes automates these responsibilities.

# 🗁 Containers Without Kubernetes

Consider an application consisting of three services:

```mermaid id="j8fk2c"
flowchart TD
    A["User"] --> B["Web Server"]
    B --> C["Application Container"]
    C --> D["Database Container"]
```

On a single machine, these containers can be managed using Docker.

However, if the server fails, the application may become unavailable.

As traffic increases, manually starting additional containers and distributing traffic becomes difficult.

# 🗁 Containers With Kubernetes

Kubernetes manages workloads across a cluster of machines.

```mermaid id="m7f2qv"
flowchart TD
    A["Users"] --> B["Load Balancer"]
    B --> C["Kubernetes Cluster"]
    C --> D["Worker Node 1"]
    C --> E["Worker Node 2"]
    C --> F["Worker Node 3"]
    D --> G["Application Pods"]
    E --> H["Application Pods"]
    F --> I["Application Pods"]
```

Kubernetes can:

* Schedule workloads across available nodes.
* Restart failed containers.
* Replace unhealthy Pods.
* Scale application replicas.
* Distribute network traffic.
* Perform controlled application updates.

# 🗁 Kubernetes Architecture Overview

A Kubernetes cluster consists of two major categories of components:

1. Control plane.
2. Worker nodes.

The control plane manages the cluster and makes scheduling and orchestration decisions.

Worker nodes execute application workloads.

```mermaid id="c3k9wa"
flowchart TD
    U["Administrator"] --> K["kubectl"]
    K --> API["API Server"]

    subgraph Cluster["Kubernetes Cluster"]
        subgraph ControlPlane["Control Plane"]
            API --> ETCD["etcd"]
            API --> SCHED["Scheduler"]
            API --> CM["Controller Manager"]
        end

        subgraph Workers["Worker Nodes"]
            N1["Worker Node 1"]
            N2["Worker Node 2"]
            N3["Worker Node 3"]
        end

        SCHED --> N1
        SCHED --> N2
        SCHED --> N3
    end
```

Important components include:

| Component | Responsibility |
|---|---|
| API Server | Exposes the Kubernetes API |
| etcd | Stores cluster state |
| Scheduler | Assigns Pods to suitable nodes |
| Controller Manager | Runs control loops |
| Kubelet | Manages Pods on worker nodes |
| Kube-proxy | Implements Service networking where used |
| Container Runtime | Runs containers |

# 🗁 Kubernetes Declarative Model

Kubernetes uses a declarative configuration model.

Instead of manually starting every container, an administrator describes the desired state.

For example:

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: web-app

spec:
  replicas: 3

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
          ports:
            - containerPort: 80
```

This configuration declares that the application should have three replicas.

Kubernetes continuously reconciles the actual cluster state with the desired state.

If one Pod fails, the Deployment controller works to restore the desired replica count.

# 🗁 Kubernetes Objects

Kubernetes represents cluster resources as API objects.

Common objects include:

| Object | Purpose |
|---|---|
| Pod | Smallest deployable workload unit |
| Deployment | Manages stateless application replicas |
| ReplicaSet | Maintains a specified number of Pod replicas |
| StatefulSet | Manages stateful workloads |
| DaemonSet | Runs Pods on selected nodes |
| Job | Runs a task until completion |
| CronJob | Runs scheduled Jobs |
| Service | Provides stable network access to Pods |
| Ingress | Manages HTTP and HTTPS routing |
| ConfigMap | Stores non-sensitive configuration |
| Secret | Stores sensitive configuration data |
| PersistentVolume | Represents storage resources |
| PersistentVolumeClaim | Requests persistent storage |
| Namespace | Organizes cluster resources |
| ServiceAccount | Provides an identity for workloads |

These objects are typically created and managed through YAML manifests and the Kubernetes API.

# 🗁 Kubernetes Desired State Reconciliation

Kubernetes uses controllers to continuously compare the desired state with the actual state.

For example, a Deployment specifies three replicas.

If one Pod disappears, the controller detects the difference and creates a replacement.

```mermaid id="qf5h7a"
flowchart TD
    A["Desired State: 3 Pods"] --> B["Controller"]
    C["Actual State: 2 Pods"] --> B
    B --> D{"States Match?"}
    D -->|No| E["Create Replacement Pod"]
    E --> F["Actual State: 3 Pods"]
    F --> B
    D -->|Yes| G["Continue Monitoring"]
```

This reconciliation process is fundamental to Kubernetes automation.

# 🗁 Kubernetes Networking

Kubernetes provides a networking model that allows Pods and Services to communicate.

Important networking concepts include:

* Pod networking.
* Service networking.
* Cluster DNS.
* Ingress.
* Network Policies.
* Container Network Interface (CNI).

Each Pod receives its own cluster IP address through the cluster networking implementation.

Services provide stable network identities for groups of Pods.

A DNS system allows workloads to discover services by name.

# 🗁 Kubernetes Storage

Containers are generally ephemeral, meaning their local filesystem can disappear when a container is replaced.

Kubernetes provides storage abstractions for applications that need persistent data.

Important storage resources include:

* Volumes.
* PersistentVolumes.
* PersistentVolumeClaims.
* StorageClasses.

These resources allow applications to use storage independently of the lifecycle of individual containers.

# 🗁 Kubernetes Configuration Management

Applications often require configuration that differs between environments.

For example:

* Development database endpoints.
* Production API URLs.
* Application feature settings.
* Database credentials.
* TLS certificates.

Kubernetes provides:

**ConfigMaps**

Store non-sensitive configuration.

**Secrets**

Store sensitive configuration such as passwords, tokens, and certificates.

Both can be exposed to Pods through environment variables or mounted files.

Kubernetes Secrets are not automatically equivalent to a fully managed external secrets vault. Production deployments should configure appropriate encryption at rest, access control, and secret-management policies.

# 🗁 Kubernetes Self-Healing

Kubernetes can automatically recover from many workload failures.

Examples include:

* Restarting containers that terminate unexpectedly.
* Replacing failed Pods managed by controllers.
* Rescheduling workloads when nodes become unavailable, subject to cluster conditions.
* Removing unhealthy endpoints from Service traffic through readiness checks.

Health probes help Kubernetes understand application health.

| Probe | Purpose |
|---|---|
| Liveness | Determines whether a container should be restarted |
| Readiness | Determines whether a Pod should receive traffic |
| Startup | Determines whether an application has completed startup |

These mechanisms improve application availability but do not eliminate the need for application-level resilience and monitoring.

# 🗁 Kubernetes Scaling

Kubernetes supports multiple scaling mechanisms.

**Manual scaling**

Administrators can change the number of replicas.

```bash
kubectl scale deployment web-app --replicas=5
```

**Horizontal Pod Autoscaler**

Automatically adjusts Pod replica counts based on supported metrics.

**Vertical Pod Autoscaler**

Recommends or adjusts resource requests and limits according to its configuration and operating mode.

**Cluster Autoscaler**

Adjusts cluster node capacity when supported by the infrastructure provider and deployment configuration.

Scaling decisions depend on application resource requirements, metrics availability, and cluster capacity.

# 🗁 Kubernetes Deployment Strategies

Kubernetes supports controlled application updates.

Common deployment approaches include:

* Rolling updates.
* Recreate deployments.
* Blue-green deployments through additional deployment and traffic-management configuration.
* Canary releases through progressive delivery tools or traffic-management integrations.

A rolling update gradually replaces old application Pods with new ones.

This can reduce downtime when the application and deployment configuration support availability during updates.

# 🗁 Kubernetes vs Docker

Docker and Kubernetes solve different problems.

Docker provides container building and runtime tools.

Kubernetes orchestrates containerized workloads across a cluster.

| Feature | Docker Engine | Kubernetes |
|---|---|---|
| Container creation | Yes | No, uses container images |
| Container execution | Yes | Through a container runtime |
| Container orchestration | Limited standalone capabilities | Yes |
| Multi-node scheduling | Not its primary standalone role | Yes |
| Automatic workload recovery | Limited standalone capabilities | Yes |
| Service discovery | Docker networking features | Kubernetes Services and DNS |
| Autoscaling | Not equivalent to Kubernetes workload autoscaling | Yes |
| Rolling updates | Requires additional orchestration | Supported through workload controllers |
| Desired-state management | Limited | Core architectural model |

Docker remains useful for building images and local development.

Kubernetes can run images built with Docker or other compatible image-building tools.

# 🗁 Kubernetes vs Docker Compose

Docker Compose is designed primarily for defining and running multi-container applications.

Kubernetes provides a broader orchestration platform.

| Feature | Docker Compose | Kubernetes |
|---|---|---|
| Main purpose | Multi-container application management | Cluster orchestration |
| Configuration | Compose YAML | Kubernetes manifests |
| Multi-host orchestration | Not its primary purpose | Native cluster model |
| Scaling | Manual service scaling | Manual and automated workload scaling |
| Self-healing | Basic restart policies | Controller-based reconciliation |
| Service discovery | Compose networks and DNS | Services and cluster DNS |
| Storage | Volumes and bind mounts | Volumes and persistent storage APIs |
| Deployment complexity | Relatively simple | More complex |

Compose is useful for local development, integration testing, and smaller deployments.

Kubernetes is designed for managing distributed containerized workloads.

# 🗁 Kubernetes Distribution and Platforms

Kubernetes can be deployed in local environments, private data centers, and public cloud infrastructure.

Popular options include:

| Platform | Description |
|---|---|
| Minikube | Local Kubernetes cluster for learning and development |
| kind | Kubernetes clusters using Docker container nodes |
| K3s | Lightweight Kubernetes distribution |
| MicroK8s | Lightweight Kubernetes distribution |
| kubeadm | Tool for creating Kubernetes clusters |
| Amazon EKS | Managed Kubernetes service on AWS |
| Azure AKS | Managed Kubernetes service on Azure |
| Google GKE | Managed Kubernetes service on Google Cloud |
| OpenShift | Enterprise Kubernetes platform |

The appropriate platform depends on learning goals, infrastructure, operational requirements, and budget.

# 🗁 Kubernetes Command-Line Tool

`kubectl` is the primary command-line tool for interacting with Kubernetes clusters.

It communicates with the Kubernetes API Server.

Common operations include:

```bash
kubectl cluster-info
kubectl get nodes
kubectl get pods
kubectl get deployments
kubectl get services
kubectl describe pod POD_NAME
kubectl logs POD_NAME
kubectl apply -f deployment.yaml
kubectl delete -f deployment.yaml
```

These commands are used to inspect cluster resources, deploy workloads, and troubleshoot applications.

# 🗁 Kubernetes Learning Roadmap

This Kubernetes curriculum covers the major areas required to understand and operate Kubernetes environments.

| Section | Topics |
|---|---|
| Fundamentals | Kubernetes basics, cluster architecture, control plane, nodes, kubectl |
| Workloads | Pods, Deployments, ReplicaSets, StatefulSets, DaemonSets, Jobs |
| Services | Services, ClusterIP, NodePort, LoadBalancer, service discovery |
| Networking | Pod networking, Ingress, Network Policies, DNS |
| Storage | Volumes, PersistentVolumes, PersistentVolumeClaims, StorageClasses |
| Configuration | ConfigMaps, Secrets, environment configuration |
| Security | RBAC, ServiceAccounts, security contexts, Network Policies |
| Helm | Helm basics, charts, values, templates |
| Troubleshooting | Pod, Service, network, and resource debugging |

# 🗁 Kubernetes Best Practices

* Use declarative YAML manifests.
* Keep application images small and secure.
* Define resource requests and limits.
* Configure readiness, liveness, and startup probes appropriately.
* Use namespaces to organize workloads.
* Apply RBAC and least-privilege permissions.
* Use ConfigMaps for non-sensitive configuration.
* Protect Secrets with encryption and access controls.
* Use persistent storage for important application data.
* Monitor cluster and application health.
* Apply network segmentation where appropriate.
* Keep Kubernetes components and workloads updated.
* Automate deployments through CI/CD.
* Maintain backups of critical cluster state and application data.

# 🗁 Summary

Kubernetes is a container orchestration platform that automates the deployment, scaling, networking, and management of containerized applications.

Its most important concepts include:

* Kubernetes clusters.
* Control plane and worker nodes.
* Declarative configuration.
* Kubernetes API objects.
* Desired-state reconciliation.
* Container scheduling.
* Services and networking.
* Persistent storage.
* Configuration and secrets.
* Self-healing.
* Autoscaling.
* Rolling deployments.
* Cluster security and monitoring.

Kubernetes provides a foundation for operating distributed containerized applications reliably across development, testing, and production environments.

# Google Kubernetes Engine (GKE)

Google Kubernetes Engine (GKE) is Google Cloud's managed Kubernetes service. It provides a platform for deploying, managing, scaling, and operating containerized applications using Kubernetes.

GKE manages important parts of the Kubernetes infrastructure, including the control plane, while providing different levels of node management through its Standard and Autopilot operating modes.

GKE integrates with Google Cloud services such as:

* Google Cloud IAM
* Virtual Private Cloud (VPC)
* Artifact Registry
* Cloud Logging
* Cloud Monitoring
* Cloud Load Balancing
* Secret Manager
* Persistent Disk and Filestore

# 🗁 Learning Objectives

By the end of this document, you should understand:

* GKE architecture and core components.
* GKE Standard and Autopilot modes.
* Cluster, node pool, and workload management.
* GKE networking and load balancing.
* Authentication and authorization.
* Container image deployment.
* Persistent storage.
* Autoscaling and monitoring.
* Security and operational best practices.

# 🗁 What Is GKE?

GKE is a managed Kubernetes platform that reduces the operational effort required to run Kubernetes clusters.

Without a managed Kubernetes service, an organization must operate and maintain the Kubernetes control plane and worker infrastructure. GKE manages the control plane and offers managed node capabilities.

GKE supports two primary operating modes:

| Mode | Description |
|---|---|
| Standard | Provides control over node pools, machine types, and node configuration. |
| Autopilot | Google manages more of the infrastructure and node operations based on workload requirements. |

Both modes use Kubernetes APIs and support standard Kubernetes workloads.

# 🗁 GKE Architecture

A GKE cluster consists of a control plane and worker nodes. The control plane manages the cluster state, while worker nodes execute application workloads.

```mermaid
flowchart TB
    U["Developer / CI/CD Pipeline"] --> API["Kubernetes API"]
    API --> CP["GKE Control Plane"]

    subgraph GKE["GKE Cluster"]
        CP --> S["Scheduler"]
        CP --> CM["Controller Manager"]
        CP --> ETCD["Cluster State Store"]

        subgraph NODES["Worker Nodes"]
            N1["Node Pool"]
            N2["Node Pool"]
            P1["Application Pods"]
            P2["Application Pods"]
            N1 --> P1
            N2 --> P2
        end

        S --> P1
        S --> P2
    end

    P1 --> VPC["Google Cloud VPC"]
    P2 --> VPC
    VPC --> LB["Cloud Load Balancing"]
    VPC --> DB["Managed Databases"]
```

# 🗁 GKE Control Plane

The control plane manages the Kubernetes cluster and coordinates workload scheduling.

Important components include:

| Component | Responsibility |
|---|---|
| API Server | Exposes the Kubernetes API. |
| Scheduler | Assigns Pods to suitable nodes. |
| Controller Manager | Reconciles the cluster's desired and actual states. |
| Cluster State Store | Maintains Kubernetes cluster state. |

Google operates the GKE control plane. Users interact with it through Kubernetes APIs, `kubectl`, Google Cloud Console, and automation tools.

# 🗁 Worker Nodes

Worker nodes provide compute resources for running application containers.

A node typically includes:

* Kubelet: communicates with the control plane and manages Pods.
* Container runtime: executes containers.
* Networking components: provide Pod and Service connectivity.
* Operating system: supplies the node environment.

In Standard mode, nodes are organized into node pools. Autopilot manages node provisioning and many node-level operations automatically.

# 🗁 GKE Node Pools

A node pool is a group of nodes with a common configuration.

Node pools can differ by:

* Machine type.
* CPU and memory capacity.
* Operating system image.
* Accelerator configuration.
* Availability configuration.
* Labels and taints.

Example architecture:

```mermaid
flowchart TB
    C["GKE Standard Cluster"]

    C --> NP1["General Purpose Node Pool"]
    C --> NP2["Memory Optimized Node Pool"]
    C --> NP3["GPU Node Pool"]

    NP1 --> P1["API Pods"]
    NP1 --> P2["Frontend Pods"]
    NP2 --> P3["Database Support Workloads"]
    NP3 --> P4["Machine Learning Pods"]
```

Node pools allow different workloads to use appropriate compute resources.

# 🗁 Standard Mode

GKE Standard provides greater control over worker nodes.

You can configure:

* Node pool machine types.
* Minimum and maximum node counts.
* Autoscaling settings.
* Node labels and taints.
* Maintenance settings.
* Node upgrades.
* Specialized hardware.

Standard is useful when workloads require customized infrastructure or detailed node-level control.

# 🗁 Autopilot Mode

GKE Autopilot provides a more managed Kubernetes experience.

Google manages much of the underlying infrastructure, including node provisioning and node maintenance.

Autopilot is useful when teams want to focus on Kubernetes workloads instead of node administration.

Important characteristics:

* Workload-oriented infrastructure management.
* Automatic node provisioning.
* Managed node operations.
* Kubernetes-native deployment workflows.
* Resource-based workload configuration.

Autopilot applies platform policies and supported workload constraints. It does not mean that every Kubernetes configuration or infrastructure customization is available.

# 🗁 Standard vs Autopilot

| Feature | Standard | Autopilot |
|---|---|---|
| Control plane | Google managed | Google managed |
| Node management | More customer control | More Google managed |
| Node pools | Customer managed | Platform managed |
| Machine configuration | More flexible | Workload and policy driven |
| Operational effort | Higher | Lower |
| Infrastructure customization | Greater | More constrained |
| Best suited for | Infrastructure control | Reduced node operations |

Choose the mode based on workload requirements, operational preferences, and infrastructure control.

# 🗁 GKE Cluster Types

GKE supports different cluster configurations.

**Regional clusters**

Regional clusters provide control plane replicas across multiple zones in a region. They are commonly used for production workloads requiring control plane availability.

**Zonal clusters**

Zonal clusters use a control plane in one zone. They can be suitable for development, testing, and workloads with less demanding availability requirements.

Cluster configuration also determines networking, node placement, and availability behavior.

# 🗁 GKE Networking

GKE integrates with Google Cloud VPC networking.

Important networking concepts include:

* VPC networks.
* Subnets.
* Pod IP addresses.
* Service IP addresses.
* Cluster IP ranges.
* Node IP addresses.
* Network policies.
* Ingress and Gateway resources.
* Cloud Load Balancing.

GKE commonly uses VPC-native clusters, where Pod IP addresses are allocated through alias IP ranges associated with the VPC network.

```mermaid
flowchart TB
    Internet["Internet"] --> LB["Google Cloud Load Balancer"]
    LB --> Ingress["GKE Ingress / Gateway"]
    Ingress --> Service["Kubernetes Service"]

    Service --> P1["Frontend Pod"]
    Service --> P2["Frontend Pod"]

    P1 --> API["Backend Service"]
    P2 --> API

    API --> DB["Managed Database"]

    subgraph VPC["Google Cloud VPC"]
        LB
        Ingress
        Service
        P1
        P2
        API
        DB
    end
```

# 🗁 VPC-Native Clusters

VPC-native clusters use alias IP ranges for Pod and Service networking.

Benefits include:

* Integration with VPC networking.
* Better visibility of Pod address ranges.
* Support for VPC firewall controls.
* Simplified communication with other VPC resources.
* Compatibility with several Google Cloud networking features.

Plan Pod and Service IP ranges carefully. Insufficient address capacity can prevent cluster or workload expansion.

# 🗁 Kubernetes Services

Kubernetes Services provide stable network access to application Pods.

Common Service types include:

| Service Type | Purpose |
|---|---|
| ClusterIP | Internal cluster communication. |
| NodePort | Exposes a Service through node ports. |
| LoadBalancer | Provisions an external or internal load balancer, depending on configuration. |
| ExternalName | Maps a Service to an external DNS name. |

Example:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-service
spec:
  type: ClusterIP
  selector:
    app: web
  ports:
    - name: http
      port: 80
      targetPort: 8080
      protocol: TCP
```

Apply the configuration:

```bash
kubectl apply -f service.yaml
```

Inspect the Service:

```bash
kubectl get services
kubectl describe service web-service
```

# 🗁 Ingress and Gateway

Ingress and Gateway resources provide HTTP and HTTPS routing to Kubernetes Services.

GKE can integrate these resources with Google Cloud Load Balancing.

**Ingress** provides an established Kubernetes API for HTTP and HTTPS routing.

**Gateway API** provides a more expressive model for traffic management, including additional routing and infrastructure configuration capabilities.

The available controllers, annotations, and supported features depend on the GKE configuration and chosen implementation.

# 🗁 GKE Authentication and Authorization

GKE integrates with Google Cloud IAM and Kubernetes RBAC.

These mechanisms serve different purposes:

| Mechanism | Purpose |
|---|---|
| Google Cloud IAM | Controls access to Google Cloud resources and GKE operations. |
| Kubernetes RBAC | Controls permissions within the Kubernetes API. |
| Workload Identity Federation for GKE | Provides workload identity for accessing Google Cloud services. |

Use least-privilege permissions and avoid sharing highly privileged identities between unrelated workloads.

# 🗁 Workload Identity Federation for GKE

Workload Identity Federation for GKE allows Kubernetes workloads to authenticate to supported Google Cloud services without distributing long-lived service account keys.

It associates Kubernetes workload identities with Google Cloud IAM permissions.

Typical workflow:

```mermaid
flowchart TB
    P["Application Pod"] --> KSA["Kubernetes Service Account"]
    KSA --> WI["Workload Identity Federation"]
    WI --> IAM["Google Cloud IAM"]
    IAM --> S["Google Cloud Service"]
    S --> R["Authorized Resource"]
```

Benefits include:

* Reduced dependence on service account key files.
* Workload-level identity.
* Fine-grained IAM permissions.
* Better credential management.
* Improved security for cloud-native applications.

# 🗁 Container Image Integration

GKE can pull container images from Google Artifact Registry and other compatible registries.

A common workflow is:

1. Build a container image.
2. Push the image to Artifact Registry.
3. Configure the cluster's image-pull permissions.
4. Deploy the application.
5. Monitor the running workload.

Example image reference:

```text
REGION-docker.pkg.dev/PROJECT_ID/REPOSITORY/IMAGE:TAG
```

Authenticate Docker to Artifact Registry:

```bash
gcloud auth configure-docker REGION-docker.pkg.dev
```

Build and push an image:

```bash
docker build -t REGION-docker.pkg.dev/PROJECT_ID/REPOSITORY/web-app:v1 .
docker push REGION-docker.pkg.dev/PROJECT_ID/REPOSITORY/web-app:v1
```

Use an appropriate identity with permission to access the repository.

# 🗁 Deploying Applications to GKE

Kubernetes Deployments manage replicated application Pods.

Example Deployment:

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
        - name: web-app
          image: REGION-docker.pkg.dev/PROJECT_ID/REPOSITORY/web-app:v1
          ports:
            - containerPort: 8080
          resources:
            requests:
              cpu: 250m
              memory: 256Mi
            limits:
              cpu: "1"
              memory: 512Mi
```

Deploy the application:

```bash
kubectl apply -f deployment.yaml
```

Check the Deployment:

```bash
kubectl get deployments
kubectl get pods
kubectl rollout status deployment/web-app
```

Inspect application logs:

```bash
kubectl logs deployment/web-app
```

# 🗁 Persistent Storage

Containers are generally designed to be replaceable. Application data that must survive Pod replacement should be stored outside the container's writable layer.

GKE supports Kubernetes storage abstractions such as:

* PersistentVolume (PV).
* PersistentVolumeClaim (PVC).
* StorageClass.
* Container Storage Interface (CSI) drivers.

Google Cloud storage options commonly include:

| Storage Service | Typical Use |
|---|---|
| Persistent Disk | Block storage for workloads. |
| Hyperdisk | High-performance block storage options. |
| Filestore | Managed file storage. |
| Cloud Storage | Object storage for files and artifacts. |

Example PersistentVolumeClaim:

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: app-storage
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 10Gi
```

Apply it:

```bash
kubectl apply -f pvc.yaml
```

Check its status:

```bash
kubectl get pvc
kubectl describe pvc app-storage
```

The available storage classes, access modes, performance characteristics, and topology behavior depend on the selected storage service and cluster configuration.

# 🗁 Autoscaling

GKE supports multiple scaling mechanisms.

**Horizontal Pod Autoscaler (HPA)**

HPA adjusts the number of Pod replicas based on observed metrics.

**Vertical Pod Autoscaler (VPA)**

VPA can recommend or adjust CPU and memory resource requests, depending on its configuration and operating mode.

**Cluster Autoscaler**

In Standard clusters, Cluster Autoscaler can adjust node pool size when workload scheduling requirements change.

**Autopilot resource management**

Autopilot manages node provisioning based on workload requirements and platform policies.

```mermaid
flowchart TB
    M["Workload Metrics"] --> HPA["Horizontal Pod Autoscaler"]
    HPA --> R["Pod Replica Count"]
    R --> S["Scheduling Requirements"]
    S --> CA["Cluster Autoscaler"]
    CA --> N["Node Pool Capacity"]
    N --> P["Running Pods"]
```

Autoscaling requires suitable resource requests, metrics availability, and configuration. Scaling behavior and supported features differ between Standard and Autopilot.

# 🗁 Monitoring and Logging

GKE integrates with Google Cloud Observability.

Common capabilities include:

* Cloud Logging.
* Cloud Monitoring.
* Kubernetes workload metrics.
* Node and cluster metrics.
* Container logs.
* Alerting policies.
* Dashboards.
* Audit logs.

Useful commands:

```bash
kubectl get nodes
kubectl get pods -A
kubectl top nodes
kubectl top pods -A
kubectl describe pod POD_NAME
kubectl logs POD_NAME
```

The `kubectl top` commands require a functioning metrics pipeline, such as Metrics Server or the relevant managed integration.

# 🗁 GKE Security

Secure GKE clusters through multiple layers.

**Identity and access**

* Apply least-privilege IAM roles.
* Use Kubernetes RBAC.
* Use Workload Identity Federation for GKE.
* Avoid distributing long-lived service account keys.

**Network security**

* Restrict network exposure.
* Use VPC firewall rules.
* Apply Kubernetes NetworkPolicies where supported.
* Separate workloads when isolation is required.
* Use private cluster configurations when appropriate.

**Workload security**

* Run containers as non-root users.
* Use minimal and maintained images.
* Scan images for known vulnerabilities.
* Set CPU and memory requests and limits.
* Avoid privileged containers unless necessary.
* Store secrets in an appropriate secret-management service.

**Cluster security**

* Enable and review audit logging.
* Apply security updates.
* Configure authorized access to the control plane.
* Review Kubernetes API permissions.
* Use supported security posture and policy capabilities.

# 🗁 Private Clusters

Private GKE clusters provide private networking options for cluster nodes and control plane access.

A private cluster can reduce direct exposure of infrastructure to the public internet.

Consider the following when designing one:

* Private node addresses.
* Control plane endpoint access.
* Authorized network configuration.
* Cloud NAT for required outbound connectivity.
* Private Google Access where appropriate.
* DNS and routing requirements.
* Administrative access paths.

Private cluster configuration does not automatically make every workload or application endpoint private. Review each network path independently.

# 🗁 High Availability

Production GKE environments should be designed for availability.

Consider:

* Regional clusters where appropriate.
* Multiple node zones.
* Pod replicas.
* Pod anti-affinity or topology spread constraints.
* Readiness and liveness probes.
* Pod disruption budgets.
* Load balancing.
* Application-level health checks.
* Backup and recovery procedures.

Example Pod Disruption Budget:

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: web-app-pdb
spec:
  minAvailable: 2
  selector:
    matchLabels:
      app: web-app
```

A Pod Disruption Budget helps limit voluntary disruptions. It does not protect against every failure, including sudden infrastructure or application failures.

# 🗁 Cluster Upgrades

Kubernetes clusters require regular maintenance and version upgrades.

GKE provides managed upgrade capabilities, but administrators should still plan and validate upgrades.

Recommended practices:

* Review supported Kubernetes versions.
* Test application compatibility.
* Review deprecated APIs.
* Maintain sufficient workload capacity.
* Configure maintenance windows where appropriate.
* Monitor node and control plane upgrade status.
* Validate critical workloads after upgrades.

Useful commands:

```bash
gcloud container clusters list
gcloud container clusters describe CLUSTER_NAME --location LOCATION
```

Available upgrade behavior and configuration depend on the cluster release channel and GKE features in use.

# 🗁 Creating a GKE Cluster

The following example demonstrates a basic GKE Standard cluster workflow.

Prerequisites:

* A Google Cloud project.
* Billing enabled.
* Google Cloud CLI installed.
* Required IAM permissions.
* Kubernetes command-line tool installed.
* Appropriate network and API permissions.

Set project configuration:

```bash
gcloud config set project PROJECT_ID
```

Enable the GKE API:

```bash
gcloud services enable container.googleapis.com
```

Create a regional Standard cluster:

```bash
gcloud container clusters create-auto CLUSTER_NAME \
  --region REGION
```

The command above creates an Autopilot cluster despite the example's broader GKE context. For a Standard cluster, use:

```bash
gcloud container clusters create CLUSTER_NAME \
  --region REGION \
  --num-nodes 1
```

The node count behavior and resulting capacity depend on the regional cluster configuration and command options.

Retrieve cluster credentials:

```bash
gcloud container clusters get-credentials CLUSTER_NAME \
  --region REGION
```

Verify cluster access:

```bash
kubectl get nodes
kubectl get namespaces
```

# 🗁 Deploying a Sample Application

Create a Deployment:

```bash
kubectl create deployment hello-app \
  --image=us-docker.pkg.dev/google-samples/containers/gke/hello-app:1.0
```

Expose the application:

```bash
kubectl expose deployment hello-app \
  --type=LoadBalancer \
  --port=80 \
  --target-port=8080
```

Check the Service:

```bash
kubectl get services
```

Wait for an external IP address when using an external LoadBalancer Service. Provisioning can take some time.

Access the application using the assigned external IP address:

```text
http://EXTERNAL_IP
```

# 🗁 Managing GKE with Google Cloud CLI

Common commands:

List clusters:

```bash
gcloud container clusters list
```

Describe a cluster:

```bash
gcloud container clusters describe CLUSTER_NAME \
  --region REGION
```

List node pools:

```bash
gcloud container node-pools list \
  --cluster CLUSTER_NAME \
  --region REGION
```

Describe a node pool:

```bash
gcloud container node-pools describe NODE_POOL_NAME \
  --cluster CLUSTER_NAME \
  --region REGION
```

Delete a cluster:

```bash
gcloud container clusters delete CLUSTER_NAME \
  --region REGION
```

Always verify the target project, cluster, and location before running destructive commands.

# 🗁 GKE Cost Management

GKE costs depend on cluster mode, compute resources, storage, networking, and supporting services.

Common cost factors include:

* GKE cluster management pricing.
* Compute Engine resources.
* Node pool capacity.
* Persistent storage.
* Load balancers.
* Network egress.
* Logging and monitoring ingestion.
* Container image storage.
* Additional security and management features.

Cost optimization practices:

* Select appropriate machine types.
* Right-size Pod resource requests.
* Configure autoscaling.
* Remove unused resources.
* Use appropriate cluster operating modes.
* Review persistent disk allocation.
* Control unnecessary log ingestion.
* Monitor network egress.
* Use budgets and cost alerts.

Pricing and included allowances vary by configuration and current Google Cloud pricing.

# 🗁 Common GKE Problems

**Pod remains in Pending state**

Possible causes:

* Insufficient cluster capacity.
* CPU or memory requests cannot be satisfied.
* Persistent volume provisioning problems.
* Node selectors or taints prevent scheduling.

Investigate:

```bash
kubectl describe pod POD_NAME
kubectl get nodes
kubectl get events --sort-by=.metadata.creationTimestamp
```

**ImagePullBackOff**

Possible causes:

* Incorrect image reference.
* Missing image.
* Registry authentication failure.
* Insufficient Artifact Registry permissions.

Investigate:

```bash
kubectl describe pod POD_NAME
kubectl get events
```

**CrashLoopBackOff**

Possible causes:

* Application startup failure.
* Incorrect configuration.
* Missing environment variables.
* Dependency connection failures.
* Incorrect container command.

Investigate:

```bash
kubectl logs POD_NAME
kubectl logs POD_NAME --previous
kubectl describe pod POD_NAME
```

**Service has no external IP**

Possible causes:

* Load balancer provisioning is still in progress.
* Missing permissions.
* Invalid Service configuration.
* Network or quota constraints.

Investigate:

```bash
kubectl get services
kubectl describe service SERVICE_NAME
kubectl get events
```

**Insufficient node capacity**

Possible causes:

* Resource requests exceed available capacity.
* Node pool limits have been reached.
* Autoscaling cannot provision suitable nodes.
* Pod scheduling constraints are too restrictive.

Investigate:

```bash
kubectl describe pod POD_NAME
kubectl get nodes
kubectl top nodes
```

# 🗁 GKE Best Practices

* Choose Standard or Autopilot according to operational requirements.
* Use regional clusters for suitable production availability requirements.
* Deploy workloads across failure domains.
* Use Workload Identity Federation for GKE.
* Apply least-privilege IAM and RBAC.
* Store images in a controlled registry.
* Pin production image versions or digests.
* Use resource requests and limits appropriately.
* Configure health probes.
* Use autoscaling based on workload characteristics.
* Protect workloads with network policies where appropriate.
* Monitor cluster, node, and application health.
* Plan Kubernetes upgrades.
* Use persistent storage for stateful workloads.
* Establish backup and disaster recovery procedures.
* Review resource consumption and costs regularly.

# 🗁 Practical Lab: Deploy an Application on GKE

**Objective**

Create a GKE Standard cluster, deploy a containerized application, expose it through a LoadBalancer Service, and inspect the workload.

**Step 1: Configure the project**

```bash
gcloud config set project PROJECT_ID
gcloud services enable container.googleapis.com
```

**Step 2: Create a cluster**

```bash
gcloud container clusters create hands-on-cluster \
  --region REGION \
  --num-nodes 1
```

**Step 3: Configure kubectl**

```bash
gcloud container clusters get-credentials hands-on-cluster \
  --region REGION
```

**Step 4: Deploy the application**

```bash
kubectl create deployment hands-on-app \
  --image=us-docker.pkg.dev/google-samples/containers/gke/hello-app:1.0
```

**Step 5: Expose the application**

```bash
kubectl expose deployment hands-on-app \
  --type=LoadBalancer \
  --port=80 \
  --target-port=8080
```

**Step 6: Verify the deployment**

```bash
kubectl get deployments
kubectl get pods
kubectl get services
```

**Step 7: Inspect application logs**

```bash
kubectl logs deployment/hands-on-app
```

**Step 8: Scale the application**

```bash
kubectl scale deployment hands-on-app --replicas=3
```

Verify the replicas:

```bash
kubectl get pods
```

**Step 9: Clean up the application**

```bash
kubectl delete service hands-on-app
kubectl delete deployment hands-on-app
```

**Step 10: Delete the cluster**

```bash
gcloud container clusters delete hands-on-cluster \
  --region REGION
```

# 🗁 Knowledge Check

1. What is Google Kubernetes Engine?
2. What responsibilities does the GKE control plane handle?
3. What is the difference between Standard and Autopilot?
4. What is a GKE node pool?
5. How does a VPC-native cluster allocate Pod IP addresses?
6. What is the purpose of Workload Identity Federation for GKE?
7. How does Artifact Registry integrate with GKE?
8. What is the difference between HPA and Cluster Autoscaler?
9. How can a Kubernetes Service expose an application?
10. Why should production workloads use persistent storage?
11. What is the purpose of a regional cluster?
12. Which commands help diagnose a Pod in CrashLoopBackOff?

# 🗁 Summary

Google Kubernetes Engine provides managed Kubernetes infrastructure for deploying and operating containerized applications on Google Cloud.

Its main capabilities include:

* Managed Kubernetes control plane.
* Standard and Autopilot operating modes.
* Node pools and workload scheduling.
* VPC-native networking.
* Artifact Registry integration.
* Workload Identity Federation.
* Persistent storage.
* Autoscaling.
* Monitoring and logging.
* Managed cluster maintenance.

Understanding GKE provides practical experience with Kubernetes operations and Google Cloud's container infrastructure.

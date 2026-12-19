# Azure Kubernetes Service (AKS)

Azure Kubernetes Service (AKS) is Microsoft's managed Kubernetes service for deploying, managing, and scaling containerized applications on Microsoft Azure.

AKS provides a managed Kubernetes control plane and integrates Kubernetes workloads with Azure infrastructure and services.

Organizations can use AKS to run microservices, APIs, enterprise applications, distributed systems, and cloud-native workloads without independently operating the entire Kubernetes control plane.

Important Azure integrations include:

* Azure Virtual Network.
* Microsoft Entra ID.
* Azure Container Registry (ACR).
* Azure Load Balancer.
* Azure Application Gateway.
* Azure Managed Disks.
* Azure Files.
* Azure Monitor.
* Azure Key Vault.

# 🗁 Learning Objectives

By the end of this document, you should understand:

* Azure Kubernetes Service architecture.
* AKS clusters and node pools.
* Managed control-plane responsibilities.
* Cluster creation and configuration.
* Azure networking integration.
* Container registry integration.
* Persistent storage.
* Identity and access management.
* Application deployment.
* Autoscaling and monitoring.
* Security, upgrades, and troubleshooting.

# 🗁 AKS Architecture

An AKS cluster consists of a managed Kubernetes control plane and worker-node infrastructure.

The control plane coordinates cluster operations, while worker nodes execute application workloads.

```mermaid
flowchart TD
    A["Administrator or CI/CD Pipeline"] --> B["Microsoft Entra ID"]
    B --> C["AKS API Server"]
    C --> D["Managed Control Plane"]
    D --> E["Scheduler"]
    D --> F["Controller Manager"]
    D --> G["etcd"]
    D --> H["Kubernetes API"]
    H --> I["Node Pools"]
    I --> J["Virtual Machine Nodes"]
    J --> K["Kubernetes Pods"]
    K --> L["Azure Virtual Network"]
    K --> M["Azure Container Registry"]
    K --> N["Azure Storage"]
    K --> O["Azure Load Balancer"]
    K --> P["Azure Monitor"]
```

Azure operates the managed control plane. Customers configure and manage workloads, node pools, networking, identities, and other cluster resources according to their chosen AKS configuration.

# 🗁 AKS Core Components

**AKS Cluster**

The Kubernetes environment that provides orchestration for containerized applications.

**Managed Control Plane**

Azure operates the Kubernetes control-plane infrastructure and provides the Kubernetes API.

**Node Pools**

Node pools group worker nodes with shared configuration, such as virtual machine size, operating system, and scaling settings.

**Kubernetes Pods**

Pods execute application containers on available worker nodes.

**Azure Virtual Network**

Provides network connectivity for cluster nodes and, depending on the networking model, Pod addresses.

**Azure Container Registry**

Stores container images used by Kubernetes workloads.

**Azure Monitor**

Provides monitoring and logging capabilities for supported AKS configurations.

# 🗁 AKS Shared Responsibility Model

AKS reduces control-plane management responsibilities, but it does not eliminate customer operational responsibilities.

| Area | Typical Azure Responsibility | Typical Customer Responsibility |
|---|---|---|
| Control Plane | Managed infrastructure and availability | Cluster configuration and API access |
| Worker Nodes | Azure infrastructure | Node-pool configuration and workload capacity |
| Application | Cloud infrastructure | Application code and deployment |
| Networking | Azure networking infrastructure | Network design and workload connectivity |
| Storage | Managed storage infrastructure | Storage classes and application data |
| Identity | Azure identity infrastructure | Identity assignments and authorization |
| Security | Platform security | RBAC, workload security, and access policies |
| Monitoring | Monitoring service infrastructure | Workload monitoring and alerting |
| Upgrades | Managed upgrade capabilities | Upgrade planning and workload compatibility |

Exact responsibilities depend on AKS features, cluster configuration, and selected management options.

# 🗁 AKS Node Pools

A node pool is a group of Kubernetes worker nodes with a shared configuration.

AKS supports different node-pool configurations for application requirements.

Common node-pool characteristics include:

* Virtual machine size.
* Operating system.
* Node count.
* Autoscaling settings.
* Availability Zone configuration.
* Labels and taints.
* Maximum Pod capacity.
* Upgrade configuration.

Typical node-pool architecture:

```mermaid
flowchart TD
    A["AKS Cluster"] --> B["System Node Pool"]
    A --> C["User Node Pool"]
    B --> D["System Workloads"]
    C --> E["Application Workloads"]
    C --> F["Background Workers"]
    C --> G["Specialized Workloads"]
    D --> H["Kubernetes Pods"]
    E --> H
    F --> H
    G --> H
```

System node pools are intended for critical Kubernetes system workloads. User node pools are generally used for application workloads.

# 🗁 AKS Networking Models

AKS supports multiple networking approaches.

The networking model affects Pod IP allocation, routing, connectivity, and network policy implementation.

**Azure CNI**

Azure CNI integrates Kubernetes networking with Azure virtual networking. Depending on the selected mode, Pod addresses can be allocated from VNet address space or managed through alternative address-allocation approaches.

**Azure CNI Overlay**

Azure CNI Overlay uses a separate Pod address space while integrating node connectivity with the Azure VNet.

**Kubenet**

Kubenet is a legacy networking option with additional routing requirements. Its availability depends on AKS support and migration timelines.

Choose the networking model based on IP capacity, network integration, security requirements, and current AKS capabilities.

# 🗁 AKS Network Architecture

A common architecture places AKS nodes in private subnets and exposes application traffic through an Azure load-balancing or application-routing solution.

```mermaid
flowchart TD
    A["Internet Client"] --> B["Azure Load Balancer or Application Gateway"]
    B --> C["AKS Ingress"]
    C --> D["Kubernetes Service"]
    D --> E["Pod 1"]
    D --> F["Pod 2"]
    D --> G["Pod 3"]
    E --> H["Azure Virtual Network"]
    F --> H
    G --> H
    H --> I["Azure Private Services"]
```

Networking configuration should account for:

* VNet address planning.
* Subnet capacity.
* Pod IP allocation.
* DNS resolution.
* Outbound connectivity.
* Network security groups.
* User-defined routes where applicable.
* Private cluster connectivity.
* Network policies.
* Load-balancer integration.

# 🗁 AKS Cluster Types and Access

AKS supports different API server access configurations.

**Public Cluster**

The Kubernetes API server has a public endpoint. Access restrictions can be configured to limit permitted source IP addresses.

**Private Cluster**

The Kubernetes API server is accessed through private networking.

Private clusters require suitable DNS resolution and network connectivity from administration systems and deployment pipelines.

**Authorized IP Ranges**

For supported public endpoint configurations, authorized IP ranges restrict which public source addresses can access the API server.

Production environments should choose endpoint access according to security and operational requirements.

# 🗁 Prerequisites

Before creating an AKS cluster, prepare:

* An Azure subscription.
* Azure CLI.
* kubectl.
* Appropriate Azure RBAC permissions.
* A resource group.
* A supported Azure region.
* Suitable networking configuration.
* A supported Kubernetes version.

Verify Azure CLI:

```bash
az version
```

Sign in:

```bash
az login
```

List subscriptions:

```bash
az account list --output table
```

Select a subscription:

```bash
az account set --subscription "SUBSCRIPTION_ID"
```

Verify the active subscription:

```bash
az account show
```

# 🗁 Create an AKS Resource Group

Create a resource group:

```bash
az group create \
  --name rg-aks-lab \
  --location eastus
```

Inspect the resource group:

```bash
az group show \
  --name rg-aks-lab
```

The resource group provides a logical management boundary for related Azure resources.

# 🗁 Create an AKS Cluster

Create a basic AKS cluster:

```bash
az aks create \
  --resource-group rg-aks-lab \
  --name aks-lab \
  --node-count 2 \
  --node-vm-size Standard_D2s_v5 \
  --generate-ssh-keys
```

The command creates an AKS cluster using supported defaults and the specified node configuration.

The selected VM size and Kubernetes version must be available in the chosen region and subscription.

For production environments, explicitly configure identity, networking, availability, monitoring, security, and upgrade settings.

# 🗁 Configure kubectl Access

Retrieve cluster credentials:

```bash
az aks get-credentials \
  --resource-group rg-aks-lab \
  --name aks-lab
```

Inspect the current Kubernetes context:

```bash
kubectl config current-context
```

Verify cluster nodes:

```bash
kubectl get nodes
```

Inspect cluster information:

```bash
kubectl cluster-info
```

The authenticated Azure identity must also have the necessary AKS access and Kubernetes authorization.

# 🗁 Inspect the AKS Cluster

List AKS clusters:

```bash
az aks list \
  --output table
```

Show cluster details:

```bash
az aks show \
  --resource-group rg-aks-lab \
  --name aks-lab
```

Check cluster provisioning state:

```bash
az aks show \
  --resource-group rg-aks-lab \
  --name aks-lab \
  --query provisioningState \
  --output tsv
```

List node pools:

```bash
az aks nodepool list \
  --resource-group rg-aks-lab \
  --cluster-name aks-lab \
  --output table
```

# 🗁 Managing Node Pools

AKS allows multiple node pools in a cluster.

Create an additional user node pool:

```bash
az aks nodepool add \
  --resource-group rg-aks-lab \
  --cluster-name aks-lab \
  --name userpool \
  --node-count 2 \
  --node-vm-size Standard_D2s_v5
```

Inspect a node pool:

```bash
az aks nodepool show \
  --resource-group rg-aks-lab \
  --cluster-name aks-lab \
  --name userpool
```

Scale a node pool:

```bash
az aks nodepool scale \
  --resource-group rg-aks-lab \
  --cluster-name aks-lab \
  --name userpool \
  --node-count 3
```

For production clusters, configure node-pool autoscaling and appropriate availability settings instead of relying exclusively on fixed node counts.

# 🗁 Azure Container Registry Integration

Azure Container Registry (ACR) stores private container images for AKS workloads.

Create a registry:

```bash
az acr create \
  --resource-group rg-aks-lab \
  --name myaksregistry \
  --sku Basic
```

Sign in to the registry:

```bash
az acr login \
  --name myaksregistry
```

Build an image:

```bash
docker build \
  -t backend-api:1.0.0 .
```

Tag the image:

```bash
docker tag backend-api:1.0.0 \
  myaksregistry.azurecr.io/backend-api:1.0.0
```

Push the image:

```bash
docker push \
  myaksregistry.azurecr.io/backend-api:1.0.0
```

Grant the AKS cluster access to ACR using an appropriate identity-based integration.

For supported configurations, the Azure CLI can configure the integration:

```bash
az aks update \
  --resource-group rg-aks-lab \
  --name aks-lab \
  --attach-acr myaksregistry
```

The identity permissions required for this integration depend on the cluster's managed identity configuration and the registry's authorization mode.

# 🗁 Deploying an Application

Create a Kubernetes Deployment:

```bash
kubectl create deployment nginx \
  --image=nginx:stable
```

Inspect the Deployment:

```bash
kubectl get deployments
```

Inspect Pods:

```bash
kubectl get pods
```

Expose the application:

```bash
kubectl expose deployment nginx \
  --name nginx-service \
  --port 80 \
  --target-port 80 \
  --type LoadBalancer
```

Inspect the Service:

```bash
kubectl get services
```

The external IP address may take time to become available while Azure provisions the required load-balancing infrastructure.

# 🗁 Application Routing

AKS supports application traffic routing through Kubernetes networking integrations.

Common options include:

* Azure Load Balancer.
* Application Gateway integrations.
* Application routing add-on.
* Kubernetes Ingress controllers.
* Kubernetes Gateway API implementations.

The selected routing solution should match application requirements, TLS termination, traffic policies, and operational responsibilities.

# 🗁 Persistent Storage

AKS integrates Kubernetes persistent storage with Azure storage services.

Common options include:

**Azure Managed Disks**

Provides persistent block storage for workloads with suitable attachment requirements.

**Azure Files**

Provides shared file storage that can be mounted by multiple workloads where supported.

**Azure Blob Storage**

Provides object storage for application data through application integrations. It is not a direct replacement for a normal Kubernetes filesystem volume.

AKS uses Container Storage Interface (CSI) drivers to integrate supported storage services.

Example PersistentVolumeClaim:

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: application-data
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: managed-csi
  resources:
    requests:
      storage: 10Gi
```

Apply the configuration:

```bash
kubectl apply -f pvc.yaml
```

Inspect the claim:

```bash
kubectl get pvc
```

StorageClass availability and access modes depend on the cluster configuration and installed CSI drivers.

# 🗁 Microsoft Entra ID Integration

Microsoft Entra ID provides identity management for AKS administration and access.

It can be integrated with Azure RBAC and Kubernetes RBAC.

Important concepts include:

* Microsoft Entra users.
* Microsoft Entra groups.
* Managed identities.
* Azure role assignments.
* Kubernetes Roles.
* Kubernetes ClusterRoles.
* RoleBindings.
* ClusterRoleBindings.
* Kubernetes ServiceAccounts.

Authentication determines who can access the cluster. Authorization determines what an authenticated identity can do.

Azure RBAC for Kubernetes authorization can be used to manage Kubernetes permissions through Azure role assignments.

# 🗁 Workload Identity

Applications running in AKS may need to access Azure services.

Microsoft Entra Workload ID allows Kubernetes workloads to use federated identity rather than storing long-lived credentials inside containers.

A typical authentication flow:

```mermaid
flowchart TD
    A["Application Pod"] --> B["Kubernetes ServiceAccount"]
    B --> C["Federated Identity Credential"]
    C --> D["Microsoft Entra ID"]
    D --> E["Access Token"]
    E --> F["Azure Resource"]
    F --> G["Key Vault or Storage"]
```

This approach supports secure application access to Azure resources using managed identity integration.

# 🗁 Azure Key Vault Integration

Azure Key Vault provides secure storage for secrets, keys, and certificates.

AKS workloads can integrate with Key Vault using supported identity and CSI integration options.

Benefits include:

* Centralized secret management.
* Controlled access.
* Key and certificate management.
* Identity-based authentication.
* Secret rotation workflows.

Avoid storing sensitive credentials directly in container images or source repositories.

# 🗁 Autoscaling in AKS

AKS supports workload and infrastructure scaling.

**Horizontal Pod Autoscaler**

Changes the number of Pod replicas based on configured metrics.

**Vertical Pod Autoscaler**

Provides recommendations and can adjust resource requests according to its configuration.

**Cluster Autoscaler**

Changes node-pool capacity based on workload scheduling requirements.

**Node Auto-Provisioning**

AKS supports additional automated compute-provisioning capabilities in supported configurations.

Typical scaling workflow:

```mermaid
flowchart TD
    A["Incoming Application Traffic"] --> B["Pod Resource Utilization"]
    B --> C["Horizontal Pod Autoscaler"]
    C --> D["Adjust Pod Replicas"]
    D --> E["Available Node Capacity"]
    E --> F["Cluster Autoscaler"]
    F --> G["Scale Node Pool"]
```

Scaling requires suitable resource requests, metrics, node capacity, and scheduling configuration.

# 🗁 Monitoring and Logging

Azure Monitor provides observability integrations for AKS.

Important monitoring areas include:

* Node health.
* Pod status.
* CPU and memory utilization.
* Application performance.
* Container logs.
* Kubernetes events.
* Network performance.
* Deployment status.

Common tools include:

* Azure Monitor.
* Container Insights.
* Log Analytics.
* Managed Prometheus.
* Azure Managed Grafana.

Example: inspect Pod logs.

```bash
kubectl logs POD_NAME
```

Inspect events:

```bash
kubectl get events --sort-by=.metadata.creationTimestamp
```

Inspect node resource utilization when the Metrics Server is available:

```bash
kubectl top nodes
```

Inspect Pod utilization:

```bash
kubectl top pods -A
```

# 🗁 AKS Security Best Practices

* Use private clusters where appropriate.
* Restrict Kubernetes API access.
* Integrate Microsoft Entra ID.
* Apply least-privilege Azure RBAC.
* Configure Kubernetes RBAC.
* Use workload identity.
* Store secrets in Azure Key Vault.
* Use private networking for sensitive workloads.
* Scan container images.
* Use trusted and maintained base images.
* Run containers as non-root where possible.
* Configure network policies.
* Apply resource requests and limits.
* Enable appropriate monitoring and audit logging.
* Patch worker nodes and application dependencies.
* Review identity permissions regularly.

# 🗁 AKS High Availability

Production AKS environments should be designed to tolerate infrastructure and workload failures.

Important practices include:

* Use Availability Zones where supported.
* Distribute worker nodes across failure domains.
* Maintain multiple application replicas.
* Configure Pod disruption budgets.
* Use readiness and liveness probes.
* Configure suitable autoscaling.
* Use persistent storage with appropriate resilience.
* Avoid concentrating all replicas on one node.
* Monitor node and application health.
* Test recovery procedures.

Managed control-plane availability alone does not guarantee application availability.

# 🗁 AKS Upgrade Management

AKS requires regular Kubernetes and node-image maintenance.

Important upgrade activities include:

1. Review supported Kubernetes versions.
2. Check deprecated API usage.
3. Validate add-on compatibility.
4. Review workload resource requirements.
5. Plan the upgrade window.
6. Upgrade the control plane.
7. Upgrade node pools.
8. Validate application workloads.
9. Monitor cluster health.

Check available Kubernetes versions:

```bash
az aks get-versions \
  --location eastus \
  --output table
```

Check the current cluster version:

```bash
az aks show \
  --resource-group rg-aks-lab \
  --name aks-lab \
  --query kubernetesVersion \
  --output tsv
```

Upgrade the cluster control plane:

```bash
az aks upgrade \
  --resource-group rg-aks-lab \
  --name aks-lab \
  --kubernetes-version SUPPORTED_VERSION
```

Use an actual supported version available for the cluster's upgrade path.

# 🗁 AKS Cost Factors

AKS cost depends on the cluster configuration and the Azure resources consumed.

| Cost Component | Description |
|---|---|
| AKS Management | Applicable cluster management tier or pricing |
| Virtual Machines | Worker-node compute |
| Managed Disks | Persistent block storage |
| Azure Files | Shared file storage |
| Load Balancers | Application traffic distribution |
| Application Gateway | Advanced application routing where used |
| Networking | NAT, bandwidth, and related resources |
| Azure Container Registry | Image storage and transfer |
| Azure Monitor | Logs, metrics, and retention |
| Key Vault | Secret and key operations |

Cost optimization practices include:

* Select appropriate VM sizes.
* Use autoscaling.
* Remove unused node pools.
* Review idle compute resources.
* Optimize container images.
* Configure log retention.
* Monitor network transfer.
* Select suitable AKS pricing and management options.

# 🗁 AKS Troubleshooting

| Problem | Possible Cause | Investigation |
|---|---|---|
| Cluster creation fails | Subscription permissions or quota limits | Review Azure deployment errors |
| kubectl access denied | Entra authentication or authorization configuration | Check identity and RBAC |
| Node pool is unhealthy | VM, network, or capacity issue | Inspect node-pool status |
| Pods remain Pending | Insufficient compute or scheduling constraints | Run `kubectl describe pod` |
| Image pull fails | ACR permissions or incorrect image reference | Verify registry access |
| LoadBalancer has no external IP | Azure load-balancer provisioning issue | Inspect Service events |
| Persistent volume fails | CSI driver or storage configuration issue | Inspect PVC and Pod events |
| Workload cannot access Azure services | Workload identity configuration issue | Check federated credentials and ServiceAccount |
| Upgrade fails | Unsupported version or incompatible configuration | Review AKS upgrade details |

Useful commands:

```bash
kubectl get nodes
kubectl get pods -A
kubectl get services -A
kubectl get events -A
kubectl describe pod POD_NAME
kubectl logs POD_NAME
```

Inspect AKS operations:

```bash
az aks operation list \
  --resource-group rg-aks-lab \
  --name aks-lab
```

# 🗁 Hands-On Lab: Deploy an Application on AKS

**Objective:** Create an AKS cluster, deploy an application, and expose it through Azure networking.

**Prerequisites:**

* Azure subscription.
* Azure CLI.
* kubectl.
* Appropriate Azure permissions.
* Docker or another compatible image builder.

**Tasks:**

1. Sign in to Azure.
2. Select the appropriate subscription.
3. Create a resource group.
4. Create an AKS cluster.
5. Retrieve cluster credentials.
6. Inspect cluster nodes.
7. Deploy an NGINX application.
8. Create a Kubernetes Service.
9. Expose the application using a LoadBalancer Service.
10. Inspect application logs.
11. Create an additional node pool.
12. Explore node-pool scaling.
13. Create an Azure Container Registry.
14. Push a container image.
15. Configure AKS access to ACR.
16. Deploy the image from ACR.
17. Review monitoring and cost information.

**Expected Result:**

A working AKS cluster running an application and exposing it through Azure networking.

# 🗁 Cleanup

Delete the AKS cluster:

```bash
az aks delete \
  --resource-group rg-aks-lab \
  --name aks-lab \
  --yes
```

Delete the lab resource group after confirming that it contains no resources that need to be retained:

```bash
az group delete \
  --name rg-aks-lab \
  --yes \
  --no-wait
```

Review separately managed resources and persistent data before cleanup.

# 🗁 Knowledge Check

1. What is Azure Kubernetes Service?
2. Which Kubernetes components are managed by Azure?
3. What is the purpose of an AKS node pool?
4. What is the difference between system and user node pools?
5. What are the major AKS networking models?
6. How does AKS integrate with Azure Container Registry?
7. What is the purpose of Microsoft Entra ID integration?
8. How does Workload Identity improve security?
9. Which Azure services provide persistent storage for AKS?
10. What is the difference between Horizontal Pod Autoscaler and Cluster Autoscaler?
11. How can AKS workloads be monitored?
12. Which maintenance responsibilities remain with the customer?

# 🗁 Summary

Azure Kubernetes Service provides managed Kubernetes infrastructure integrated with Azure networking, identity, storage, container registry, and monitoring services.

Its node-pool architecture supports different workload and infrastructure requirements, while Kubernetes provides declarative application management, service discovery, scheduling, and scaling.

Effective AKS operations require knowledge of cluster networking, identity, storage, security, monitoring, autoscaling, upgrades, and cost management.

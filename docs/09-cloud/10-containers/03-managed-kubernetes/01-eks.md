# Amazon Elastic Kubernetes Service (EKS)

Amazon Elastic Kubernetes Service (Amazon EKS) is AWS's managed Kubernetes service for deploying, managing, and scaling containerized applications.

EKS provides a Kubernetes-compatible control plane hosted and operated by AWS. It integrates with AWS infrastructure and services, including:

* Amazon VPC.
* AWS Identity and Access Management (IAM).
* Amazon Elastic Container Registry (ECR).
* Elastic Load Balancing.
* Amazon Elastic Block Store (EBS).
* Amazon Elastic File System (EFS).
* Amazon CloudWatch.

EKS allows organizations to use Kubernetes without independently operating the entire control-plane infrastructure.

Customers still configure workloads, cluster access, networking, worker capacity, security, and application operations according to their selected EKS architecture.

# 🗁 Learning Objectives

By the end of this document, you should understand:

* Amazon EKS architecture.
* EKS clusters and managed control planes.
* Managed node groups and self-managed nodes.
* AWS Fargate integration.
* EKS networking and storage.
* IAM authentication and Kubernetes RBAC.
* Cluster creation and configuration.
* Application deployment.
* Autoscaling and monitoring.
* Security and operational best practices.

# 🗁 Amazon EKS Architecture

An EKS cluster consists of an AWS-managed Kubernetes control plane and the compute infrastructure used to run application workloads.

```mermaid
flowchart TD
    A["Administrator or CI/CD"] --> B["AWS IAM Authentication"]
    B --> C["Amazon EKS API Endpoint"]
    C --> D["Managed Kubernetes Control Plane"]
    D --> E["API Server"]
    D --> F["Scheduler"]
    D --> G["Controller Manager"]
    D --> H["etcd"]
    D --> I["Worker Compute"]
    I --> J["Managed Node Groups"]
    I --> K["Self-Managed Nodes"]
    I --> L["AWS Fargate"]
    J --> M["Kubernetes Pods"]
    K --> M
    L --> M
    M --> N["Amazon VPC"]
    M --> O["Amazon ECR"]
    M --> P["AWS Storage Services"]
    M --> Q["Elastic Load Balancing"]
```

The control plane is managed by AWS, while the application workloads execute on the selected worker compute infrastructure.

# 🗁 EKS Core Components

**EKS Cluster**

An EKS cluster represents the Kubernetes environment and its associated control-plane configuration.

**Managed Control Plane**

AWS operates the Kubernetes control-plane infrastructure, including the API server and etcd.

**Worker Nodes**

Worker nodes provide compute resources for Kubernetes Pods.

**Kubernetes Pods**

Pods contain one or more application containers and represent the smallest deployable Kubernetes workload unit.

**Amazon VPC**

The VPC provides network connectivity for the EKS cluster and its workloads.

**Amazon ECR**

ECR stores container images that can be pulled by EKS workloads.

**Elastic Load Balancing**

AWS load-balancing services can expose applications running inside the cluster.

# 🗁 EKS Cluster Components

The following components are important when designing an EKS environment.

| Component | Responsibility |
|---|---|
| EKS Cluster | Kubernetes cluster management |
| Control Plane | Kubernetes API and cluster coordination |
| Managed Node Group | AWS-managed worker-node lifecycle |
| Self-Managed Node | Customer-managed worker infrastructure |
| Fargate Profile | Selects Pods for Fargate execution |
| VPC | Network isolation and connectivity |
| Subnet | Network address allocation |
| Security Group | Network traffic filtering |
| ECR | Container image storage |
| EBS CSI Driver | Persistent block storage integration |
| EFS CSI Driver | Shared file storage integration |
| AWS Load Balancer Controller | Kubernetes load-balancer integration |

# 🗁 EKS Cluster Deployment Models

EKS supports multiple ways to run application workloads.

**Managed Node Groups**

AWS manages important aspects of EC2 worker-node provisioning and lifecycle operations.

Customers configure node-group capacity, instance types, scaling settings, and other infrastructure requirements.

**Self-Managed Nodes**

Customers provision and manage their worker-node infrastructure while connecting it to the EKS cluster.

This model provides greater control but requires more operational responsibility.

**AWS Fargate**

Fargate provides serverless compute for supported Kubernetes Pods.

Customers do not manage the underlying EC2 worker instances for those Pods.

A Fargate profile determines which Pods are eligible to run on Fargate.

```mermaid
flowchart TD
    A["Amazon EKS Cluster"] --> B["Workload Scheduling"]
    B --> C["Managed Node Groups"]
    B --> D["Self-Managed Nodes"]
    B --> E["Fargate Profiles"]
    C --> F["EC2 Worker Nodes"]
    D --> G["Customer-Managed EC2 Nodes"]
    E --> H["AWS Fargate"]
    F --> I["Kubernetes Pods"]
    G --> I
    H --> I
```

Fargate and EC2-based nodes have different configuration and workload capabilities. Not every Kubernetes workload or infrastructure feature is supported on Fargate.

# 🗁 EKS Networking

EKS integrates with Amazon VPC networking.

The Amazon VPC CNI plugin is commonly used to provide Pod networking by assigning VPC IP addresses to Pods.

Important networking components include:

* VPC.
* Public and private subnets.
* Route tables.
* Internet gateways.
* NAT gateways.
* Security groups.
* Network interfaces.
* Pod IP addresses.
* Kubernetes Services.
* Load balancers.

Typical networking architecture:

```mermaid
flowchart TD
    A["Internet"] --> B["Internet Gateway"]
    B --> C["Public Subnet"]
    C --> D["Application Load Balancer"]
    D --> E["Private Subnet"]
    E --> F["EKS Worker Node"]
    F --> G["Pod 1"]
    F --> H["Pod 2"]
    E --> I["NAT Gateway"]
    I --> A
```

A common production design places worker nodes in private subnets and exposes applications through appropriately configured load balancers.

The actual design depends on ingress requirements, outbound connectivity, IP capacity, and security policies.

# 🗁 EKS Subnet Requirements

EKS cluster networking requires suitable VPC subnets and IP address capacity.

Consider:

* Availability Zone distribution.
* Available subnet addresses.
* Public or private endpoint access.
* Worker-node placement.
* Pod IP allocation.
* Load-balancer subnet discovery.
* Routing requirements.
* Network security controls.

EKS control-plane networking and worker-node networking have separate configuration considerations.

For production environments, plan subnet capacity before creating clusters.

# 🗁 EKS Cluster Endpoint Access

The Kubernetes API endpoint provides access to the EKS control plane.

EKS supports different endpoint access configurations:

**Public Endpoint**

The Kubernetes API endpoint can be accessed through the public network, subject to configured access restrictions.

**Private Endpoint**

The Kubernetes API endpoint can be accessed through the cluster VPC's private networking.

**Public and Private Endpoints**

Both access paths can be enabled.

Restrict public endpoint access to trusted network ranges where public access is required.

# 🗁 Creating an EKS Cluster

EKS clusters can be created through:

* AWS Management Console.
* AWS CLI.
* eksctl.
* AWS CloudFormation.
* Terraform.
* Other infrastructure-as-code tools.

`eksctl` is a command-line utility designed to simplify EKS cluster creation and management.

# 🗁 Prerequisites

Before creating an EKS cluster, prepare:

* An AWS account.
* AWS CLI.
* eksctl.
* kubectl.
* Appropriate IAM permissions.
* A supported AWS Region.
* VPC and subnet configuration.
* A suitable Kubernetes version.

Verify AWS CLI installation:

```bash
aws --version
```

Verify eksctl:

```bash
eksctl version
```

Verify kubectl:

```bash
kubectl version --client
```

Configure AWS credentials:

```bash
aws configure
```

Verify the active AWS identity:

```bash
aws sts get-caller-identity
```

# 🗁 Create an EKS Cluster Using eksctl

A basic cluster can be created using:

```bash
eksctl create cluster \
  --name production-cluster \
  --region us-east-1 \
  --version 1.33 \
  --nodes 2 \
  --node-type t3.medium
```

The Kubernetes version must be supported by EKS in the selected Region at deployment time. Select a currently supported version rather than assuming a version remains available indefinitely.

The command creates the required EKS resources and worker infrastructure using eksctl's defaults and selected options.

For production environments, define networking, node capacity, access, logging, and security settings explicitly.

# 🗁 Verify the EKS Cluster

List EKS clusters:

```bash
aws eks list-clusters \
  --region us-east-1
```

Describe a cluster:

```bash
aws eks describe-cluster \
  --name production-cluster \
  --region us-east-1
```

Check cluster status:

```bash
aws eks describe-cluster \
  --name production-cluster \
  --region us-east-1 \
  --query "cluster.status"
```

A cluster must reach the `ACTIVE` state before normal cluster operations can proceed.

# 🗁 Configure kubectl Access

Update the local kubeconfig file:

```bash
aws eks update-kubeconfig \
  --region us-east-1 \
  --name production-cluster
```

Verify the current context:

```bash
kubectl config current-context
```

Inspect cluster nodes:

```bash
kubectl get nodes
```

Inspect cluster information:

```bash
kubectl cluster-info
```

The AWS identity must be authorized to authenticate and perform the requested Kubernetes operations.

# 🗁 Managed Node Groups

Managed node groups simplify worker-node provisioning and lifecycle management.

Create a node group:

```bash
eksctl create nodegroup \
  --cluster production-cluster \
  --name application-nodes \
  --region us-east-1 \
  --node-type t3.medium \
  --nodes 2 \
  --nodes-min 2 \
  --nodes-max 5
```

List node groups:

```bash
aws eks list-nodegroups \
  --cluster-name production-cluster \
  --region us-east-1
```

Describe a node group:

```bash
aws eks describe-nodegroup \
  --cluster-name production-cluster \
  --nodegroup-name application-nodes \
  --region us-east-1
```

Managed node groups support controlled scaling and update operations.

# 🗁 AWS Fargate Integration

AWS Fargate allows supported Kubernetes Pods to run without customers provisioning or managing EC2 worker nodes for those Pods.

Create a Fargate profile:

```bash
eksctl create fargateprofile \
  --cluster production-cluster \
  --name application-profile \
  --namespace application
```

Create the namespace:

```bash
kubectl create namespace application
```

Deploy a workload into the matching namespace.

Fargate profiles use namespace and optional label selectors to determine Pod eligibility.

Fargate does not eliminate all cluster-management responsibilities. Customers still configure Kubernetes resources, identity, networking, and application operations.

# 🗁 Deploying an Application to EKS

Kubernetes Deployments manage application replicas and rollout behavior.

Create a Deployment:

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

Expose the application internally:

```bash
kubectl expose deployment nginx \
  --port=80 \
  --target-port=80 \
  --type=ClusterIP
```

Inspect Services:

```bash
kubectl get services
```

For production workloads, use maintained image versions and immutable image digests instead of relying on mutable tags.

# 🗁 Exposing Applications Through Load Balancers

EKS can integrate Kubernetes Services and Ingress resources with AWS load-balancing infrastructure.

A Service of type `LoadBalancer` can provision an appropriate cloud load balancer through the configured integration.

Example:

```bash
kubectl expose deployment nginx \
  --name nginx-public \
  --port=80 \
  --target-port=80 \
  --type=LoadBalancer
```

Inspect the Service:

```bash
kubectl get service nginx-public
```

The external address may take time to become available.

For advanced application routing, the AWS Load Balancer Controller supports integration with Application Load Balancers and Network Load Balancers through supported Kubernetes resources and configurations.

# 🗁 EKS Storage Integration

EKS supports persistent storage through Kubernetes storage abstractions and AWS storage services.

Common options include:

**Amazon EBS**

Provides persistent block storage for workloads with appropriate attachment and access requirements.

**Amazon EFS**

Provides shared network file storage for workloads that require shared filesystem access.

**Amazon S3**

Provides object storage through application integrations, SDKs, or supported storage access mechanisms. It is not a native Kubernetes PersistentVolume replacement.

The Amazon EBS CSI driver and Amazon EFS CSI driver provide Kubernetes integration with their respective storage services.

Example PersistentVolumeClaim:

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: application-data
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: gp3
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

The referenced StorageClass and CSI driver must be configured and available in the cluster.

# 🗁 IAM and EKS Authentication

EKS integrates AWS IAM with Kubernetes access management.

IAM identities can authenticate to the Kubernetes API through AWS-generated authentication tokens.

Kubernetes RBAC controls what authenticated identities can do inside the cluster.

Important concepts include:

* IAM users.
* IAM roles.
* EKS access entries.
* EKS access policies.
* Kubernetes Roles.
* Kubernetes ClusterRoles.
* RoleBindings.
* ClusterRoleBindings.
* Kubernetes ServiceAccounts.

Modern EKS clusters can use access entries to associate IAM identities with cluster access permissions.

The authentication mechanism and authorization configuration should be designed separately.

# 🗁 EKS Workload Identity

Applications running in EKS may need access to AWS services.

Avoid distributing long-lived AWS access keys inside containers.

Common workload identity approaches include:

**IAM Roles for Service Accounts (IRSA)**

IRSA associates Kubernetes ServiceAccounts with IAM roles through the cluster's OpenID Connect identity provider.

**EKS Pod Identity**

EKS Pod Identity provides a mechanism to associate IAM roles with Kubernetes ServiceAccounts using the EKS Pod Identity Agent and associated AWS configuration.

Both approaches provide temporary credentials to supported workloads and help apply least-privilege permissions.

# 🗁 EKS Autoscaling

EKS supports multiple workload and infrastructure scaling mechanisms.

**Horizontal Pod Autoscaler**

Adjusts the number of Pod replicas based on configured metrics.

**Vertical Pod Autoscaler**

Provides resource recommendations and can adjust resource requests depending on its configuration.

**Cluster Autoscaler**

Adjusts node-group capacity according to scheduling requirements and node availability.

**Karpenter**

Karpenter provisions and consolidates compute capacity based on pending Pod requirements and configured node constraints.

The choice of scaling solution depends on workload requirements, node management strategy, and operational complexity.

# 🗁 Monitoring and Logging

EKS supports several monitoring and logging integrations.

Important monitoring areas include:

* Kubernetes API activity.
* Node health.
* Pod health.
* CPU and memory utilization.
* Application performance.
* Network traffic.
* Scheduling failures.
* Deployment events.

CloudWatch Container Insights can provide observability for supported EKS configurations.

EKS control-plane logging can publish selected control-plane logs to CloudWatch Logs.

Enable cluster control-plane logging:

```bash
aws eks update-cluster-config \
  --name production-cluster \
  --region us-east-1 \
  --logging '{"clusterLogging":[{"types":["api","audit","authenticator","controllerManager","scheduler"],"enabled":true}]}'
```

Available log types and costs should be reviewed before enabling extensive logging.

# 🗁 EKS Security Best Practices

* Use private worker-node subnets where appropriate.
* Restrict public Kubernetes API endpoint access.
* Apply least-privilege IAM policies.
* Configure Kubernetes RBAC.
* Use EKS access entries where appropriate.
* Use IRSA or EKS Pod Identity for workload access.
* Avoid static credentials inside containers.
* Keep Kubernetes and worker-node versions supported.
* Patch node operating systems.
* Use trusted container images.
* Scan images for vulnerabilities.
* Apply network policies where supported by the networking implementation.
* Restrict privileged containers.
* Configure resource requests and limits.
* Enable relevant audit and control-plane logging.
* Protect Kubernetes Secrets and encryption keys.
* Regularly review cluster access.

# 🗁 EKS High Availability

EKS control-plane infrastructure is designed for high availability across multiple Availability Zones.

Production worker infrastructure should also be designed for resilience.

Recommended practices include:

* Deploy worker capacity across multiple Availability Zones.
* Use suitable subnet capacity.
* Maintain sufficient replicas.
* Configure Pod disruption budgets.
* Use readiness and liveness probes.
* Distribute workloads across failure domains.
* Configure appropriate autoscaling.
* Use persistent storage with suitable availability characteristics.
* Test recovery procedures.

A highly available control plane does not automatically make application workloads highly available. Application replicas, storage, networking, and dependencies must also be designed for resilience.

# 🗁 EKS Upgrade Management

Kubernetes versions have defined support lifecycles.

EKS cluster upgrades require coordination between control-plane versions, worker nodes, and cluster add-ons.

A typical upgrade sequence includes:

1. Review the target Kubernetes version.
2. Check deprecated and removed APIs.
3. Validate add-on compatibility.
4. Back up critical application data and configuration.
5. Upgrade the EKS control plane.
6. Upgrade managed add-ons.
7. Update worker nodes.
8. Validate application health.
9. Monitor cluster events and workloads.

Check available EKS versions:

```bash
aws eks describe-cluster-versions \
  --region us-east-1
```

The exact upgrade options and supported version transitions should be checked against current EKS documentation.

# 🗁 EKS Cost Factors

EKS costs depend on cluster configuration and workload consumption.

| Cost Component | Description |
|---|---|
| EKS Cluster | Cluster management charges based on applicable pricing |
| EC2 Instances | Worker-node compute |
| Fargate | Serverless Pod compute |
| EBS | Persistent block storage |
| EFS | Shared file storage |
| Load Balancers | Application and network traffic distribution |
| NAT Gateway | Network address translation and data processing |
| Data Transfer | Network traffic charges |
| CloudWatch | Logs, metrics, and monitoring |
| ECR | Container image storage and transfer |

Cost optimization techniques include:

* Right-size worker instances.
* Use appropriate capacity types.
* Scale node groups according to demand.
* Review idle resources.
* Optimize image sizes.
* Configure log retention.
* Monitor network transfer.
* Evaluate Fargate and EC2 economics for the workload.

# 🗁 EKS Troubleshooting

| Problem | Possible Cause | Investigation |
|---|---|---|
| Cluster creation fails | IAM, VPC, subnet, or quota issue | Review EKS and CloudFormation events |
| kubectl access denied | IAM authentication or Kubernetes authorization | Review access entries and RBAC |
| Worker nodes fail to join | Networking, IAM, or bootstrap issue | Inspect node-group and node logs |
| Pods remain Pending | Insufficient resources or scheduling constraints | Run `kubectl describe pod` |
| Image pull fails | Registry access or image reference problem | Inspect Pod events and image permissions |
| Service has no external address | Load-balancer provisioning issue | Inspect Service events and controller logs |
| Pods cannot access AWS services | Workload identity configuration issue | Check ServiceAccount and IAM role |
| Persistent volume fails to attach | CSI driver, topology, or permissions issue | Inspect PVC, PV, and CSI events |
| Cluster upgrade fails | Unsupported configuration or compatibility issue | Review upgrade and add-on status |

Useful commands:

```bash
kubectl get nodes
kubectl get pods -A
kubectl get services -A
kubectl get events -A
kubectl describe pod POD_NAME
kubectl logs POD_NAME
```

# 🗁 Hands-On Lab: Deploy an Application on EKS

**Objective:** Create an EKS cluster, deploy an application, and expose it through AWS networking.

**Prerequisites:**

* AWS account.
* AWS CLI.
* eksctl.
* kubectl.
* IAM permissions for EKS and supporting infrastructure.

**Tasks:**

1. Configure AWS CLI credentials.
2. Verify the active AWS identity.
3. Create an EKS cluster.
4. Configure kubectl.
5. Inspect cluster nodes.
6. Create a Kubernetes namespace.
7. Deploy an NGINX application.
8. Create an internal Kubernetes Service.
9. Expose the application through a load balancer.
10. Inspect application logs.
11. Configure resource requests and limits.
12. Explore node-group scaling.
13. Review cluster networking.
14. Inspect AWS resource costs.
15. Delete the lab resources when finished.

**Expected Result:**

A working EKS cluster running a containerized application that can be accessed through the configured AWS networking infrastructure.

# 🗁 Cleanup

Delete the lab cluster after verifying that required resources and data are no longer needed.

```bash
eksctl delete cluster \
  --name production-cluster \
  --region us-east-1
```

Review separately managed resources that may remain after cluster deletion, including storage volumes, snapshots, load balancers, registry images, and other AWS resources.

# 🗁 Knowledge Check

1. What is Amazon EKS?
2. Which Kubernetes components are managed by AWS?
3. What is the difference between managed node groups and self-managed nodes?
4. How does AWS Fargate execute Kubernetes Pods?
5. What is the role of the Amazon VPC CNI?
6. How does EKS integrate with IAM?
7. What is the difference between IRSA and EKS Pod Identity?
8. How can an application be exposed through an AWS load balancer?
9. Which AWS services provide persistent storage for EKS workloads?
10. What is the purpose of EKS control-plane logging?
11. How do Kubernetes workload scaling and node scaling differ?
12. Which operational tasks remain the customer's responsibility?

# 🗁 Summary

Amazon EKS provides managed Kubernetes control-plane infrastructure with integration into AWS networking, identity, storage, compute, and monitoring services.

Its deployment models include managed node groups, self-managed nodes, and Fargate-based execution for supported workloads.

Operating EKS effectively requires understanding Kubernetes architecture, VPC networking, IAM, workload identity, storage, autoscaling, security, monitoring, and upgrades.

These capabilities make EKS a flexible platform for running production containerized applications on AWS.

# Multi-Zone Architecture

Multi-zone architecture is a cloud infrastructure design that distributes application components across multiple availability zones within a cloud region.

An availability zone is an isolated location containing independent infrastructure such as power, cooling, networking, and computing resources. Multiple zones within a region are connected through high-speed private networks, allowing applications to operate across them.

The primary goal of a multi-zone architecture is to maintain application availability when an individual zone experiences an outage or infrastructure failure.

# 🗁 Learning Objectives

By the end of this document, you will be able to:

* Explain availability zones and multi-zone architecture.
* Understand how multi-zone deployments improve resilience.
* Design application architectures across multiple zones.
* Understand compute, networking, storage, and database distribution.
* Configure load balancing across availability zones.
* Understand synchronous and asynchronous replication considerations.
* Identify zone-level failure scenarios.
* Plan and test multi-zone disaster scenarios.

# 🗁 What Is an Availability Zone?

An availability zone is an isolated deployment location within a cloud region.

A cloud region may contain multiple availability zones. Each zone is designed to reduce the likelihood that a localized infrastructure failure affects every zone in the region.

A simplified regional structure:

```mermaid
flowchart TD
    R[Cloud Region]
    R --> Z1[Availability Zone A]
    R --> Z2[Availability Zone B]
    R --> Z3[Availability Zone C]

    Z1 --> A[Compute and Storage]
    Z2 --> B[Compute and Storage]
    Z3 --> C[Compute and Storage]
```

Availability zones are connected through provider-managed networking, but they are designed to provide separate failure domains.

The exact number of zones, isolation properties, service availability, and naming conventions depend on the cloud provider and region.

# 🗁 What Is Multi-Zone Architecture?

Multi-zone architecture deploys application resources across two or more availability zones.

Instead of running an entire application in one zone, components are distributed so that another zone can continue serving traffic if one zone becomes unavailable.

Single-zone architecture:

```mermaid
flowchart TD
    U[Users] --> LB[Load Balancer]
    LB --> APP[Application Servers]
    APP --> DB[(Database)]
    subgraph Z1[Availability Zone A]
        LB
        APP
        DB
    end
```

Multi-zone architecture:

```mermaid
flowchart TD
    U[Users] --> LB[Regional Load Balancer]

    LB --> A[Application Zone A]
    LB --> B[Application Zone B]

    A --> DB[(Replicated Database)]
    B --> DB

    subgraph Z1[Availability Zone A]
        A
    end

    subgraph Z2[Availability Zone B]
        B
    end
```

A multi-zone design aims to ensure that the application can continue operating when resources in one zone fail.

# 🗁 Why Multi-Zone Architecture Matters

Multi-zone deployment provides several benefits:

* Reduces dependence on a single availability zone.
* Improves infrastructure resilience.
* Supports application continuity during localized outages.
* Enables distribution of application traffic.
* Supports maintenance with reduced service interruption.
* Improves recovery options for zone-level failures.
* Helps meet availability objectives.
* Provides a foundation for larger regional resilience strategies.

Multi-zone architecture does not automatically eliminate every single point of failure. Shared services, network dependencies, credentials, application state, and databases must also be considered.

# 🗁 Failure Domains

A failure domain is a group of infrastructure components that may be affected by the same failure event.

Common failure domains include:

* Hardware failure domain.
* Rack failure domain.
* Network failure domain.
* Availability zone failure domain.
* Regional failure domain.
* Cloud provider failure domain.

Multi-zone architecture separates important application components across availability-zone failure domains.

```mermaid
flowchart TD
    APP[Application]
    APP --> Z1[Zone A Failure Domain]
    APP --> Z2[Zone B Failure Domain]
    APP --> Z3[Zone C Failure Domain]

    Z1 --> A[Application Instance A]
    Z2 --> B[Application Instance B]
    Z3 --> C[Application Instance C]
```

The purpose is to prevent a localized infrastructure failure from disabling the entire application.

# 🗁 Multi-Zone Application Architecture

A typical multi-zone application contains:

* A regional or otherwise highly available entry point.
* Application instances in multiple zones.
* Health checks and traffic distribution.
* Shared or replicated application data.
* Centralized logging and monitoring.
* Automated deployment and recovery processes.

Example:

```mermaid
flowchart TD
    U[Users] --> DNS[DNS]
    DNS --> LB[Regional Load Balancer]

    LB --> APP1[Application Instance A]
    LB --> APP2[Application Instance B]
    LB --> APP3[Application Instance C]
    LB --> APP4[Application Instance D]

    APP1 --> CACHE[(Distributed Cache)]
    APP2 --> CACHE
    APP3 --> CACHE
    APP4 --> CACHE

    APP1 --> DB[(Multi-Zone Database)]
    APP2 --> DB
    APP3 --> DB
    APP4 --> DB

    subgraph Z1[Availability Zone A]
        APP1
        APP2
    end

    subgraph Z2[Availability Zone B]
        APP3
        APP4
    end
```

The database and cache must provide suitable cross-zone availability characteristics. Merely connecting multiple application instances to one single-zone database would leave a critical dependency.

# 🗁 Compute Distribution

Application compute resources should be distributed across independent zones.

For example:

| Zone | Application instances |
|---|---|
| Zone A | app-01, app-02 |
| Zone B | app-03, app-04 |
| Zone C | app-05, app-06 |

A deployment should consider:

* Instance count per zone.
* Available compute capacity.
* Application startup time.
* Autoscaling behavior.
* Deployment strategy.
* Resource limits.
* Failure capacity.

If one zone fails, the remaining zones must have enough capacity to handle the redirected workload.

# 🗁 Load Balancing Across Zones

A multi-zone load balancer distributes traffic among healthy application instances in different zones.

```mermaid
flowchart TD
    U[Users] --> LB[Regional Load Balancer]

    LB --> A1[App A1]
    LB --> A2[App A2]
    LB --> B1[App B1]
    LB --> B2[App B2]

    subgraph ZA[Availability Zone A]
        A1
        A2
    end

    subgraph ZB[Availability Zone B]
        B1
        B2
    end
```

Important considerations include:

* Cross-zone load balancing support.
* Backend health checks.
* Traffic distribution policy.
* Zone-aware routing.
* Connection draining.
* Failover behavior.
* Remaining-zone capacity.

Some cloud load balancers distribute traffic across zones by default, while others require explicit configuration or have service-specific behavior.

# 🗁 Database Multi-Zone Architecture

Databases are among the most important components in a multi-zone design because application availability depends on data availability and consistency.

Common database approaches include:

**Synchronous Replication**

A transaction is acknowledged after the required replica synchronization conditions are met.

Benefits:

* Stronger protection against acknowledged-write data loss within the replication design.
* Useful for database systems requiring tightly coordinated failover.

Trade-offs:

* Increased write latency.
* Dependence on network communication.
* Potential reduction in write availability during certain failures.

**Asynchronous Replication**

The primary database sends changes to replicas without waiting for every replica to acknowledge each transaction.

Benefits:

* Lower write latency in many architectures.
* Greater flexibility across distance.
* Useful for read replicas and some recovery designs.

Trade-offs:

* Replicas may lag behind the primary.
* Some recently acknowledged writes may not have reached a replica during failure.

**Managed Multi-Zone Database**

Cloud database services may provide automated replication, standby instances, monitoring, and failover.

The actual guarantees differ by service and configuration. Understand the service's replication mode, failover behavior, recovery objectives, and supported topology.

# 🗁 Storage Across Availability Zones

Storage architecture must support the application's required availability and durability.

Possible approaches include:

* Provider-managed replicated block storage.
* Object storage with provider-defined durability and availability.
* Distributed file systems.
* Database replication.
* Application-level replication.
* Backup copies in separate failure domains.

Consider these properties:

| Property | Meaning |
|---|---|
| Availability | Whether storage can be accessed |
| Durability | Probability that stored data remains intact |
| Replication | Maintaining copies of data |
| Consistency | Rules governing visibility of updates |
| Recovery | Ability to restore access after failure |

A storage service may replicate data internally without exposing the underlying replicas to the application. Verify the service's documented failure behavior rather than assuming that every storage resource is automatically multi-zone.

# 🗁 Network Architecture Across Zones

Multi-zone systems require reliable communication between components.

A typical network design includes:

* Separate subnets for each availability zone.
* Regional routing.
* Load-balancer subnets.
* Private application subnets.
* Database subnets.
* Firewall and security-group rules.
* DNS resolution.
* Cross-zone communication paths.

Example:

```mermaid
flowchart TD
    U[Internet Users] --> LB[Public Load Balancer]

    LB --> RT[Regional Routing]

    RT --> A[Private Subnet A]
    RT --> B[Private Subnet B]

    A --> APP1[Application A]
    B --> APP2[Application B]

    APP1 --> DB[(Database)]
    APP2 --> DB

    subgraph ZA[Availability Zone A]
        A
        APP1
    end

    subgraph ZB[Availability Zone B]
        B
        APP2
    end
```

Network design should avoid placing a critical routing, firewall, or connectivity dependency exclusively in one zone.

# 🗁 Zone Failure Scenario

Consider an application deployed across two availability zones.

Under normal conditions, both zones serve traffic.

```mermaid
flowchart TD
    U[Users] --> LB[Load Balancer]

    LB --> A[Zone A: Healthy]
    LB --> B[Zone B: Healthy]

    A --> APP1[Application Instances]
    B --> APP2[Application Instances]
```

If Zone A becomes unavailable:

```mermaid
flowchart TD
    U[Users] --> LB[Load Balancer]

    LB -. Unavailable .-> A[Zone A]
    LB --> B[Zone B: Healthy]

    B --> APP[Remaining Application Instances]
```

The load balancer should stop routing traffic to unhealthy resources in Zone A.

The application continues operating through Zone B if its capacity, dependencies, and data access remain sufficient.

# 🗁 Capacity Planning for Zone Failure

A multi-zone architecture must be sized for failure conditions, not only normal operation.

Suppose an application normally receives 1,000 requests per second.

| Zone | Normal capacity | Normal traffic |
|---|---:|---:|
| Zone A | 600 RPS | 500 RPS |
| Zone B | 600 RPS | 500 RPS |
| Total | 1,200 RPS | 1,000 RPS |

If Zone A fails, Zone B must handle the full 1,000 RPS.

However, its capacity is only 600 RPS.

The application may become overloaded even though Zone B remains healthy.

Possible solutions:

* Increase per-zone capacity.
* Add a third availability zone.
* Configure autoscaling with sufficient limits.
* Reduce nonessential workload during an outage.
* Use graceful degradation.
* Apply admission control and rate limiting.

A useful planning principle is to ensure that the remaining healthy zones can handle the required failure workload.

# 🗁 Multi-Zone Deployment Strategies

Several deployment strategies can be used.

**Balanced Deployment**

Distribute resources evenly across zones.

**Active-Active Deployment**

All zones serve production traffic simultaneously.

**Active-Standby Deployment**

One zone serves most or all production traffic while another maintains standby capacity.

**Rolling Deployment**

Update instances incrementally across zones while maintaining sufficient healthy capacity.

**Blue-Green Deployment**

Deploy a new application environment and shift traffic after validation.

The selected strategy depends on application architecture, deployment requirements, cost, and recovery objectives.

# 🗁 Autoscaling Across Zones

Autoscaling adjusts the number of application instances according to workload demand.

A multi-zone autoscaling configuration should:

* Distribute instances across multiple zones.
* Maintain minimum capacity per zone.
* Avoid concentrating all new instances in one zone.
* Respect regional quota and capacity constraints.
* Support replacement of failed instances.
* Use meaningful scaling metrics.

Common scaling metrics include:

* CPU utilization.
* Memory utilization.
* Request rate.
* Request latency.
* Queue depth.
* Active connections.

Autoscaling is not an immediate replacement for pre-provisioned failure capacity. New instances may take time to launch and become healthy.

# 🗁 Multi-Zone Architecture in AWS

AWS provides Availability Zones within each region.

Common building blocks include:

* Amazon EC2 Auto Scaling groups.
* Elastic Load Balancing.
* Application Load Balancer.
* Network Load Balancer.
* Amazon RDS Multi-AZ deployments.
* Amazon EFS.
* Amazon S3.
* Amazon VPC subnets.

A simplified architecture:

```mermaid
flowchart TD
    U[Users] --> ALB[Application Load Balancer]

    ALB --> A[EC2 Instances Zone A]
    ALB --> B[EC2 Instances Zone B]

    A --> RDS[(RDS Multi-AZ)]
    B --> RDS

    subgraph Z1[Availability Zone A]
        A
    end

    subgraph Z2[Availability Zone B]
        B
    end
```

Useful AWS CLI commands:

```bash
aws ec2 describe-availability-zones \
  --region us-east-1

aws ec2 describe-subnets \
  --region us-east-1

aws autoscaling describe-auto-scaling-groups

aws elbv2 describe-load-balancers
```

# 🗁 Multi-Zone Architecture in Azure

Azure provides Availability Zones in supported regions.

Common services include:

* Virtual Machine Scale Sets.
* Azure Load Balancer.
* Application Gateway.
* Azure Database services with zone redundancy.
* Azure Storage.
* Azure Virtual Network.

A zonal architecture can distribute virtual machines and supporting services across zones.

Useful Azure CLI commands:

```bash
az account list-locations -o table

az vm list \
  --show-details \
  -o table

az network lb list -o table

az network vnet subnet list \
  --resource-group my-resource-group \
  --vnet-name my-vnet \
  -o table
```

The availability-zone capabilities of each service depend on the region, SKU, and service configuration.

# 🗁 Multi-Zone Architecture in Google Cloud

Google Cloud provides zones within regions.

Common services include:

* Compute Engine managed instance groups.
* Regional managed instance groups.
* Cloud Load Balancing.
* Regional persistent disks.
* Cloud SQL high availability configurations.
* Google Kubernetes Engine regional clusters.

A regional managed instance group can distribute VM instances across zones.

Useful commands:

```bash
gcloud compute zones list

gcloud compute regions list

gcloud compute instances list

gcloud compute instance-groups managed list
```

Always verify the regional and zonal support of the selected services.

# 🗁 Kubernetes Multi-Zone Deployment

Kubernetes clusters can distribute worker nodes and application pods across multiple availability zones.

Common mechanisms include:

* Regional clusters.
* Node pools distributed across zones.
* Pod topology spread constraints.
* Pod anti-affinity.
* Multiple replicas.
* Pod disruption budgets.
* Readiness probes.
* Cluster autoscaling.

Example topology spread constraint:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-app
spec:
  replicas: 6
  selector:
    matchLabels:
      app: web-app
  template:
    metadata:
      labels:
        app: web-app
    spec:
      topologySpreadConstraints:
        - maxSkew: 1
          topologyKey: topology.kubernetes.io/zone
          whenUnsatisfiable: DoNotSchedule
          labelSelector:
            matchLabels:
              app: web-app
      containers:
        - name: web
          image: nginx:stable
          ports:
            - containerPort: 80
```

This constraint encourages an even distribution of matching pods across eligible zones.

Example PodDisruptionBudget:

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: web-app-pdb
spec:
  minAvailable: 4
  selector:
    matchLabels:
      app: web-app
```

A PodDisruptionBudget helps limit voluntary disruptions. It does not prevent involuntary failures such as a complete zone outage.

# 🗁 Multi-Zone Monitoring

Monitoring should cover the health and performance of every zone.

Important metrics include:

| Metric | Purpose |
|---|---|
| Healthy instances per zone | Measures available compute resources |
| Requests per zone | Identifies traffic distribution |
| CPU and memory utilization | Measures resource pressure |
| Cross-zone latency | Measures inter-zone communication |
| Database replication lag | Measures replica synchronization |
| Load-balancer health | Measures traffic-routing availability |
| Error rate per zone | Identifies localized application failures |
| Network packet loss | Identifies connectivity issues |
| Storage latency | Measures data-access performance |

Use centralized dashboards and alerts that identify which zone is affected.

# 🗁 Common Multi-Zone Problems

| Problem | Possible cause | Troubleshooting |
|---|---|---|
| Traffic remains in failed zone | Health-check or routing issue | Inspect load-balancer health |
| Application unavailable after zone failure | Remaining capacity insufficient | Review failure capacity |
| Database failover is delayed | Replication or promotion process | Inspect database failover events |
| High cross-zone latency | Network path or application design | Measure inter-zone latency |
| Uneven instance distribution | Scaling or placement configuration | Inspect zone placement |
| Session loss after failover | Local application state | Use shared session storage |
| Data inconsistency | Replication lag or conflict | Review consistency and replication design |
| Deployment reduces availability | Too many instances updated together | Use controlled rollout strategies |

# 🗁 Cost Considerations

Multi-zone architecture may increase infrastructure costs.

Potential additional expenses include:

* Additional compute instances.
* Replicated database capacity.
* Cross-zone data transfer.
* Load-balancing services.
* Additional storage.
* Monitoring and logging.
* Reserved failure capacity.

Cost optimization should not remove the capacity or redundancy required to meet availability objectives.

Evaluate the total cost against the business impact of downtime.

# 🗁 Practical Lab: Design a Two-Zone Application

Scenario:

Deploy a web application across two availability zones.

Requirements:

* Two private application subnets.
* At least two application instances in each zone.
* A highly available traffic entry point.
* A database with an appropriate multi-zone availability configuration.
* Health checks.
* Centralized logging and monitoring.

Tasks:

1. Draw the architecture using Mermaid.
2. Define the subnet layout.
3. Deploy application instances in both zones.
4. Configure the load balancer.
5. Test normal traffic distribution.
6. Simulate an application instance failure.
7. Verify traffic continues through healthy instances.
8. Simulate or model a zone-level outage using a safe test environment.
9. Verify the remaining zone can handle the workload.
10. Record recovery time and observed errors.

# 🗁 Practical Lab: Kubernetes Multi-Zone Scheduling

Tasks:

1. Create or use a regional Kubernetes cluster.
2. Inspect node zone labels.
3. Deploy an application with multiple replicas.
4. Configure topology spread constraints.
5. Verify pod distribution across zones.
6. Add a PodDisruptionBudget.
7. Perform a controlled node maintenance operation.
8. Observe rescheduling and service availability.

Useful commands:

```bash
kubectl get nodes \
  -L topology.kubernetes.io/zone

kubectl get pods -o wide

kubectl get deployments

kubectl get pdb

kubectl describe deployment web-app
```

# 🗁 Best Practices

* Deploy critical workloads across multiple availability zones.
* Use independent failure domains for application components.
* Distribute compute instances and replicas across zones.
* Use highly available load-balancing endpoints.
* Ensure databases support the required zone-failure behavior.
* Understand storage replication and durability guarantees.
* Plan enough capacity to survive a zone outage.
* Avoid application dependencies on local instance state.
* Use topology-aware scheduling where appropriate.
* Monitor health and performance per zone.
* Test zone-failure scenarios regularly.
* Document recovery procedures and ownership.
* Review service-specific availability-zone limitations.

# 🗁 Knowledge Check

1. What is an availability zone?
2. How does multi-zone architecture improve availability?
3. What is a failure domain?
4. Why should application instances be distributed across zones?
5. What is the difference between synchronous and asynchronous replication?
6. Why must database availability be included in multi-zone planning?
7. How does a load balancer handle an unhealthy zone?
8. What is failure capacity?
9. How can Kubernetes distribute pods across availability zones?
10. Does multi-zone architecture protect against an entire regional outage?

# 🗁 Summary

Multi-zone architecture distributes application resources across independent availability zones within a cloud region.

It improves resilience against localized infrastructure failures by combining distributed compute, highly available traffic routing, appropriate data replication, and zone-aware capacity planning.

A successful multi-zone design must account for the entire application dependency chain, including networking, storage, databases, monitoring, and recovery procedures. It should also be tested to verify that the remaining zones can sustain the required workload during an outage.

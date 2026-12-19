# Multi-Site Disaster Recovery Strategy

Multi-site is a disaster recovery strategy in which an application is deployed across multiple geographically separated locations, such as cloud regions or data centers.

Unlike pilot light and warm standby, which maintain a reduced-capacity recovery environment, multi-site architectures maintain multiple environments capable of serving production workloads.

Depending on the architecture, multiple sites may operate simultaneously or one site may remain available as a fully provisioned standby.

Multi-site disaster recovery is designed to minimize service interruption and improve resilience against regional failures, infrastructure outages, and other large-scale disruptions.

# 🗁 Learning Objectives

By the end of this document, you will be able to:

* Understand the multi-site disaster recovery strategy.
* Identify active-active and active-passive architectures.
* Design geographically distributed application environments.
* Understand global traffic management.
* Implement cross-region data replication.
* Manage consistency and split-brain risks.
* Plan automated failover and failback.
* Evaluate multi-site costs and operational complexity.
* Test disaster recovery across multiple regions.

# 🗁 What Is Multi-Site Disaster Recovery?

Multi-site disaster recovery distributes application infrastructure across multiple independent locations.

Each location contains the infrastructure required to run the application. Depending on the selected architecture, sites may serve traffic simultaneously or operate as primary and standby environments.

A multi-site architecture can include:

* Multiple cloud regions.
* Independent virtual networks.
* Application compute resources.
* Database clusters or replicas.
* Distributed storage.
* Global load balancing.
* DNS-based traffic management.
* Centralized monitoring.
* Cross-region security controls.
* Automated recovery procedures.

The primary objective is to maintain application availability when one site becomes unavailable.

# 🗁 Multi-Site Architecture

```mermaid
flowchart TD
    U[Users] --> G[Global Traffic Manager]

    subgraph R1["Region A"]
        A[Regional Load Balancer]
        B[Application Instances]
        C[Database Node A]
        A --> B
        B --> C
    end

    subgraph R2["Region B"]
        D[Regional Load Balancer]
        E[Application Instances]
        F[Database Node B]
        D --> E
        E --> F
    end

    G --> A
    G --> D

    C <-->|Data Replication| F

    M[Central Monitoring] --> A
    M --> D
    M --> C
    M --> F
```

Both regions have the infrastructure needed to serve application requests. The global traffic manager distributes or redirects traffic according to the selected availability strategy.

# 🗁 Multi-Site Architecture Models

Multi-site architectures commonly use two operating models.

**Active-Active**

Multiple sites actively serve production traffic at the same time.

Characteristics:

* Traffic is distributed across locations.
* Application services run simultaneously.
* Capacity is shared between sites.
* Failure of one site shifts traffic to remaining sites.
* Data consistency requires careful design.

**Active-Passive**

One site serves production traffic while another site remains available for recovery.

Characteristics:

* Primary site handles normal traffic.
* Secondary site remains ready for failover.
* Secondary infrastructure may run at full or reduced capacity.
* Traffic is redirected after a disaster.
* Database promotion may be required.

# 🗁 Active-Active Architecture

In active-active architecture, multiple sites serve production traffic simultaneously.

```mermaid
flowchart TD
    U[Users] --> G[Global Load Balancer]

    G --> A[Region A]
    G --> B[Region B]

    A --> C[Application A]
    B --> D[Application B]

    C --> E[Database Service]
    D --> E

    E --> F[Distributed Data Layer]
```

Advantages:

* High availability.
* Traffic distribution across regions.
* Better utilization of deployed infrastructure.
* Reduced dependency on a single site.
* Potentially lower user latency through geographic routing.

Challenges:

* Data consistency.
* Distributed transaction management.
* Cross-region communication.
* Conflict resolution.
* Global session management.
* Higher operational complexity.

Active-active is most effective when the application can tolerate distributed execution and has a well-designed data consistency model.

# 🗁 Active-Passive Architecture

In active-passive architecture, one site handles production traffic while another site is maintained for recovery.

```mermaid
flowchart TD
    U[Users] --> G[Global Traffic Manager]

    G --> A[Primary Region]
    G -. Standby .-> B[Secondary Region]

    A --> C[Production Application]
    B --> D[Standby Application]

    C --> E[Primary Database]
    E -->|Replication| F[Secondary Database]

    X[Primary Failure] --> Y[Failover Process]
    Y --> Z[Promote Secondary Region]
    Z --> W[Redirect Traffic]
    W --> B
```

Advantages:

* Simpler traffic management than active-active.
* Easier control over database write authority.
* Secondary environment is available for recovery.
* Suitable for applications that are not designed for multi-writer operation.

Challenges:

* Standby infrastructure costs.
* Recovery time during promotion.
* Possible data loss with asynchronous replication.
* Failover and failback complexity.

# 🗁 Multi-Site vs Multi-Region

The terms multi-site and multi-region are related but not identical.

A site is an independent deployment location. A region is a geographic cloud infrastructure location containing one or more availability zones.

A multi-site architecture may use:

* Multiple cloud regions.
* Multiple data centers.
* Hybrid cloud and on-premises locations.
* Multiple infrastructure providers.
* Different geographic deployment environments.

A multi-region architecture specifically distributes workloads across multiple cloud regions.

# 🗁 Global Traffic Management

Global traffic management directs user requests to suitable application sites.

Common routing methods include:

**Geographic Routing**

Routes users according to their geographic location.

**Latency-Based Routing**

Selects a destination based on measured or estimated network latency.

**Weighted Routing**

Distributes traffic according to configured percentages.

**Health-Based Routing**

Avoids destinations that fail configured health checks.

**Failover Routing**

Directs traffic to an alternate site when the primary site becomes unavailable.

A production architecture may combine several routing policies.

# 🗁 Global Traffic Flow

```mermaid
flowchart TD
    A[User Request] --> B[Global Traffic Manager]
    B --> C{Evaluate Routing Policy}
    C --> D[Check Region A Health]
    C --> E[Check Region B Health]
    D --> F{Region A Healthy?}
    F -->|Yes| G[Route to Region A]
    F -->|No| H[Evaluate Region B]
    E --> I{Region B Healthy?}
    I -->|Yes| J[Route to Region B]
    I -->|No| K[Return Failure or Alternate Destination]
    H --> I
```

Traffic management health checks should test meaningful application functionality rather than only checking whether a server responds to a network request.

# 🗁 Cross-Region Networking

Multi-site systems require secure communication between locations.

Common networking components include:

* Virtual networks.
* VPC or VNet peering.
* Transit gateways.
* VPN connections.
* Dedicated private connectivity.
* Inter-region routing.
* Firewalls.
* Network security groups.
* Private DNS.
* Service endpoints.

Important design considerations include:

* Network latency.
* Bandwidth.
* Routing convergence.
* Network isolation.
* Encryption.
* Address-space planning.
* Cross-region transfer costs.
* Failure isolation.

Applications should avoid unnecessary synchronous communication between regions because geographic latency can significantly affect response times.

# 🗁 Cross-Region Data Replication

Data replication keeps information available across sites.

Common approaches include:

**Synchronous Replication**

The primary operation waits for confirmation from the required replicas.

Advantages:

* Can provide very low data loss.
* Supports strong consistency requirements.

Limitations:

* Increased latency.
* Geographic distance constraints.
* Potential availability trade-offs.

**Asynchronous Replication**

Data changes are transferred after the primary operation commits.

Advantages:

* Lower write latency.
* Suitable for geographically distant sites.
* Common in cross-region architectures.

Limitations:

* Replication lag.
* Possible data loss during failover.
* More complex recovery-point management.

# 🗁 Single-Writer and Multi-Writer Models

**Single-Writer**

Only one site accepts authoritative writes for a database or dataset.

Other sites receive replicated changes.

Advantages:

* Easier conflict management.
* Simpler transaction ownership.
* Reduced risk of concurrent write conflicts.

**Multi-Writer**

Multiple sites can accept writes simultaneously.

Advantages:

* Local write availability.
* Geographic distribution of write operations.
* Potentially lower write latency for users in different regions.

Challenges:

* Conflict resolution.
* Concurrent updates.
* Distributed consistency.
* Transaction coordination.
* Duplicate event handling.

Multi-writer systems require an explicit consistency and conflict-resolution strategy.

# 🗁 Split-Brain Prevention

Split-brain occurs when multiple sites independently believe they are authoritative for the same data or service.

For example, during a network partition, both database sites may accept writes.

This can create conflicting records and inconsistent application state.

Prevention techniques include:

* Quorum-based decisions.
* Fencing mechanisms.
* Single-writer ownership.
* Distributed consensus.
* Lease-based leadership.
* Controlled database promotion.
* Network isolation of failed primary sites.

A recovery procedure must verify that the old primary cannot continue accepting writes before promoting a replacement primary.

# 🗁 Session and Application State

Multi-site applications must handle user sessions and application state carefully.

Common strategies include:

**Stateless Applications**

Store session state outside individual application instances.

Examples include:

* Distributed session stores.
* Managed caches.
* Signed tokens.
* External identity providers.

**Shared State**

Use a shared or replicated data service that multiple application sites can access.

**Session Affinity**

Direct a user to a consistent application location when required.

Session affinity alone does not provide disaster recovery. Session data and application dependencies must remain available if the original site fails.

# 🗁 Multi-Site Storage

Storage design depends on the application's consistency, latency, and recovery requirements.

Common options include:

* Cross-region object storage replication.
* Replicated block storage.
* Distributed file systems.
* Database replication.
* Shared storage services.
* Backup repositories.

Object storage replication is useful for distributing files and static assets, but replication behavior, deletion handling, versioning, and consistency guarantees vary by service.

Storage recovery procedures should verify that the destination contains the required versions and that applications can access them.

# 🗁 Infrastructure as Code

Infrastructure as Code helps maintain consistent environments across multiple sites.

Terraform can define:

* Regional networks.
* Compute resources.
* Database infrastructure.
* Security policies.
* Load balancers.
* Storage.
* Monitoring.
* IAM configuration.

A reusable module can deploy similar infrastructure to multiple regions.

Example:

```hcl
variable "regions" {
  type = map(string)

  default = {
    primary   = "us-east-1"
    secondary = "us-west-2"
  }
}

module "regional_application" {
  for_each = var.regions

  source = "./modules/application"

  region      = each.value
  environment = each.key
}
```

The example illustrates a reusable regional deployment pattern. The module must define provider configuration, networking, security, state handling, and resource-specific settings.

# 🗁 Kubernetes Multi-Site Deployment

Kubernetes workloads can be deployed across independent clusters in different regions.

A multi-site design may include:

* Separate regional Kubernetes clusters.
* Replicated container images.
* Consistent deployment manifests.
* External secrets management.
* Regional ingress controllers.
* Global load balancing.
* Cross-region data services.
* Centralized observability.

Example deployment:

```bash
kubectl --context=region-a \
  apply -f application.yaml

kubectl --context=region-b \
  apply -f application.yaml
```

Check deployment status:

```bash
kubectl --context=region-a \
  rollout status deployment/application

kubectl --context=region-b \
  rollout status deployment/application
```

Independent clusters provide failure isolation, but application configuration, secrets, database access, and deployment versions must remain consistent.

# 🗁 Multi-Site Security

Security must be applied consistently across all sites.

Important controls include:

* Identity federation.
* Least-privilege access.
* Multi-factor authentication.
* Network segmentation.
* Encryption in transit.
* Encryption at rest.
* Centralized secrets management.
* Certificate lifecycle management.
* Security monitoring.
* Audit logging.
* Image vulnerability scanning.
* Configuration compliance.

Each site should remain secure even if another site is compromised.

Centralized identity and security services should also have recovery arrangements so that a regional outage does not prevent administrators from accessing the recovery environment.

# 🗁 Monitoring and Observability

Multi-site systems require visibility across regions.

Monitor the following:

| Metric | Purpose |
|---|---|
| Regional availability | Measures site health |
| Request latency | Identifies regional performance differences |
| Error rate | Detects application failures |
| Traffic distribution | Verifies routing behavior |
| Database replication lag | Measures potential data loss |
| Network latency | Identifies cross-region delays |
| Network throughput | Measures connectivity capacity |
| Resource utilization | Tracks regional capacity |
| Failover events | Records recovery activity |
| Data consistency | Identifies replication or synchronization problems |

Use centralized logging, metrics, traces, and alerting while ensuring that observability itself does not depend on a single region.

# 🗁 Failover Process

Multi-site failover transfers application operations from an unhealthy site to another site.

A controlled failover procedure includes:

1. Detect the site failure.
2. Assess the scope of the incident.
3. Determine whether the primary site is isolated.
4. Verify the health of the remaining sites.
5. Check database replication and consistency.
6. Establish authoritative write ownership.
7. Promote the recovery database if required.
8. Scale resources to handle expected traffic.
9. Validate application functionality.
10. Update global traffic routing.
11. Monitor application performance.
12. Record recovery results.

Active-active systems may continue operating without a full promotion process, but traffic distribution and data consistency still need verification.

# 🗁 Failback Process

Failback returns workloads to their preferred locations after the original site has recovered.

Typical steps include:

1. Repair the original site.
2. Validate infrastructure and network connectivity.
3. Synchronize data from the active site.
4. Verify consistency.
5. Confirm application compatibility.
6. Establish a failback window.
7. Coordinate database write ownership.
8. Redirect traffic gradually.
9. Monitor application health.
10. Confirm normal multi-site operation.

Failback must avoid overwriting newer data with stale copies.

# 🗁 Cost Considerations

Multi-site architectures generally have higher operating costs than backup and restore, pilot light, and warm standby.

Major cost categories include:

* Compute resources across regions.
* Database replicas.
* Storage replication.
* Cross-region network traffic.
* Global load balancing.
* Security services.
* Monitoring and logging.
* Backup storage.
* Data transfer.
* Operational engineering.

Active-active architectures may require full production capacity across multiple sites. Active-passive architectures can reduce cost by keeping one site in standby, although the standby capacity must still satisfy recovery objectives.

# 🗁 Common Multi-Site Problems

| Problem | Cause | Improvement |
|---|---|---|
| Data conflicts | Multiple sites accept conflicting writes | Define a consistency and ownership model |
| Split-brain | Network partition or incorrect failover | Use quorum and fencing |
| High latency | Excessive cross-region communication | Keep latency-sensitive operations regional |
| Traffic imbalance | Incorrect global routing policy | Test and tune routing |
| Replication lag | Network or database bottlenecks | Monitor replication performance |
| Regional capacity shortage | Insufficient provisioned resources | Test regional capacity |
| Configuration drift | Sites deployed independently | Use reusable Infrastructure as Code |
| Session loss | State stored only in one region | Externalize or replicate session state |
| Failback inconsistency | Incorrect synchronization direction | Use controlled data reconciliation |
| Monitoring blind spots | Incomplete regional observability | Centralize and test monitoring |

# 🗁 Practical Lab: Design a Multi-Site Architecture

Scenario:

An organization operates a business-critical web application and needs production availability across two geographically separated cloud regions.

Tasks:

1. Identify application dependencies.
2. Select two regions.
3. Design independent regional networks.
4. Deploy application services in both regions.
5. Configure global traffic management.
6. Select a database replication model.
7. Define write ownership.
8. Configure storage replication.
9. Implement identity and access controls.
10. Configure centralized monitoring.
11. Define failover and failback procedures.
12. Document RPO and RTO targets.

Expected outcome:

A multi-site architecture with documented data consistency, traffic management, security, and recovery behavior.

# 🗁 Practical Lab: Simulate Regional Failure

Scenario:

Region A becomes unavailable during a controlled disaster recovery exercise.

Tasks:

1. Confirm the regional failure.
2. Check Region B health.
3. Verify data replication status.
4. Confirm write ownership.
5. Promote Region B if required.
6. Validate application services.
7. Redirect test traffic.
8. Execute critical business transactions.
9. Monitor errors and latency.
10. Measure actual RTO and RPO.
11. Restore Region A.
12. Execute a controlled failback exercise.

Expected outcome:

A documented demonstration that the application can continue operating after the loss of one site.

# 🗁 Best Practices

* Select sites with independent failure domains.
* Design application services for geographic distribution.
* Use global traffic management.
* Define active-active or active-passive behavior explicitly.
* Establish a clear database consistency model.
* Prevent split-brain with fencing and controlled write ownership.
* Monitor replication lag continuously.
* Keep application artifacts available across sites.
* Use Infrastructure as Code for consistency.
* Test regional capacity and service quotas.
* Maintain independent security and administrative access.
* Centralize monitoring without creating a single point of failure.
* Test failover and failback regularly.
* Measure actual recovery objectives.
* Document all operational procedures.
* Review cost and complexity as the system evolves.

# 🗁 Knowledge Check

1. What is a multi-site disaster recovery strategy?
2. How does active-active differ from active-passive?
3. What is the difference between multi-site and multi-region?
4. What is the role of global traffic management?
5. How does asynchronous replication affect RPO?
6. What is a single-writer database architecture?
7. What challenges are introduced by multi-writer systems?
8. What causes split-brain?
9. How can fencing prevent conflicting writes?
10. Why should application sessions be externalized?
11. How does Infrastructure as Code support multiple regions?
12. What should be monitored across sites?
13. Why is failback more complex than traffic redirection?
14. What factors make multi-site architectures expensive?

# 🗁 Summary

Multi-site disaster recovery distributes application infrastructure across multiple geographically separated locations.

It can use active-active or active-passive architectures, depending on availability requirements, application design, data consistency, and operating costs.

A reliable multi-site design requires independent failure domains, secure cross-region networking, controlled data replication, global traffic management, consistent deployment practices, and carefully tested failover and failback procedures.

Multi-site architecture can provide excellent resilience, but it introduces significant distributed-systems complexity. Its success depends on designing for regional failures rather than simply deploying identical infrastructure in multiple locations.

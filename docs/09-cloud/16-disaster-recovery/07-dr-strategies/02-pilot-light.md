# Pilot Light Disaster Recovery Strategy

Pilot light is a cloud disaster recovery strategy in which a minimal version of the production environment remains available in a secondary region or recovery location. Critical foundational components and data replication are maintained continuously, while most application and compute resources are started or provisioned only when a disaster occurs.

The concept comes from the idea of keeping a small flame burning so that a larger system can be activated quickly when needed.

Pilot light provides a balance between recovery speed and infrastructure cost. It is generally less expensive than maintaining a complete warm standby or active-active environment, but recovery requires additional provisioning, scaling, configuration, and validation.

# 🗁 Learning Objectives

By the end of this document, you will be able to:

* Explain the pilot light disaster recovery model.
* Identify its essential infrastructure components.
* Understand how data replication supports recovery.
* Distinguish pilot light from backup and restore and warm standby.
* Design a pilot light cloud architecture.
* Automate infrastructure activation.
* Plan failover and failback.
* Identify security and operational requirements.
* Test recovery procedures and measure RTO and RPO.

# 🗁 What Is Pilot Light?

Pilot light is a disaster recovery approach that keeps the minimum infrastructure required to support recovery continuously available.

Typically, the secondary environment contains:

* Replicated databases or critical data.
* Essential network infrastructure.
* Identity and access configuration.
* Backup repositories.
* Infrastructure as Code definitions.
* Container images or application artifacts.
* Minimal supporting services.

Compute resources for the complete application are usually not running continuously. When the primary environment fails, the recovery process provisions or activates the remaining infrastructure.

For example, an organization may run its production application in one cloud region while continuously replicating its database to another region. The secondary region contains the required network, security configuration, and recovery automation. Application servers are launched only when disaster recovery is declared.

# 🗁 Pilot Light Architecture

```mermaid
flowchart TD
    subgraph Primary["Primary Cloud Region"]
        A[Production Load Balancer]
        B[Application Compute]
        C[Production Database]
        A --> B
        B --> C
    end

    subgraph Secondary["Secondary Recovery Region"]
        D[Recovery Network]
        E[Replicated Database]
        F[Backup Repository]
        G[Infrastructure Definitions]
        H[Application Images]
        I[Application Compute - Not Running]
        D --> E
        F --> E
        G --> I
        H --> I
    end

    C -->|Continuous or Scheduled Replication| E
    J[Disaster Declaration] --> K[Activate Recovery]
    K --> L[Provision Compute]
    D --> L
    E --> L
    G --> L
    H --> L
    L --> M[Deploy and Validate Application]
    M --> N[Redirect Traffic]
```

The recovery region is not necessarily a complete production environment before activation. It contains the essential foundation required to reconstruct the application environment.

# 🗁 Core Components

**1. Data Replication**

Critical data must be available in the recovery region.

Common mechanisms include:

* Database replication.
* Storage replication.
* Object storage replication.
* Transaction log shipping.
* Scheduled backup copying.
* Managed database cross-region replication.

Replication configuration should match the application's RPO requirements.

**2. Network Infrastructure**

The recovery environment should have the network foundation required to host production workloads.

Examples include:

* Virtual networks.
* Subnets.
* Route tables.
* Network security rules.
* Firewall configuration.
* Private connectivity.
* DNS configuration.

Network resources may remain provisioned even when application compute resources are stopped or absent.

**3. Identity and Access Management**

The recovery environment needs appropriate identities and permissions.

Important components include:

* IAM roles.
* Service accounts.
* Workload identities.
* Administrative access.
* Secrets management.
* Encryption key access.
* Cross-account or cross-subscription permissions.

**4. Application Artifacts**

Application artifacts must be available independently of the primary production environment.

Examples include:

* Container images.
* Machine images.
* Deployment packages.
* Application binaries.
* Configuration templates.
* Infrastructure as Code modules.

**5. Recovery Automation**

Automation provisions the remaining infrastructure and coordinates restoration.

It may use:

* Terraform.
* Ansible.
* Cloud-native deployment templates.
* CI/CD pipelines.
* Shell scripts.
* Cloud automation services.
* Runbook orchestration.

# 🗁 Pilot Light Recovery Workflow

The recovery process begins when the primary environment becomes unavailable or is declared unrecoverable.

```mermaid
flowchart TD
    A[Primary Region Failure] --> B[Detect and Assess Incident]
    B --> C{Declare Disaster?}
    C -->|No| D[Continue Normal Operations]
    C -->|Yes| E[Activate Recovery Plan]
    E --> F[Verify Secondary Region]
    F --> G[Check Replicated Data]
    G --> H[Provision Compute Resources]
    H --> I[Deploy Application]
    I --> J[Configure Dependencies]
    J --> K[Validate Database and Services]
    K --> L{Recovery Successful?}
    L -->|No| M[Troubleshoot and Retry]
    M --> H
    L -->|Yes| N[Redirect User Traffic]
    N --> O[Monitor Recovered Environment]
```

A controlled disaster declaration prevents unnecessary activation and reduces the risk of two environments accepting conflicting writes.

# 🗁 Pilot Light vs Backup and Restore

Both strategies rely on protected data, but their recovery environments differ.

| Characteristic | Backup and Restore | Pilot Light |
|---|---|---|
| Secondary infrastructure | Usually provisioned during recovery | Minimal foundation remains available |
| Data protection | Backups and snapshots | Replication and/or backups |
| Recovery compute | Created after disaster | Activated or created after disaster |
| Recovery complexity | Rebuild and restore | Activate and scale |
| Recovery speed | Generally slower | Generally faster |
| Ongoing cost | Usually lower | Higher than backup-only |
| Operational preparation | Backup and infrastructure procedures | Continuously maintained recovery foundation |

Pilot light can reduce the amount of infrastructure that must be created during a disaster, but it still requires application provisioning and validation.

# 🗁 Pilot Light vs Warm Standby

Pilot light and warm standby both maintain a secondary recovery environment.

The main distinction is the amount of infrastructure that remains running.

| Characteristic | Pilot Light | Warm Standby |
|---|---|---|
| Compute | Mostly inactive | Running at reduced capacity |
| Database | Replicated or continuously protected | Usually running with replicated data |
| Application services | Usually inactive | Running |
| Recovery action | Provision and activate services | Scale existing services |
| Recovery speed | Moderate | Faster |
| Ongoing cost | Lower | Higher |
| Operational readiness | Requires activation | More immediately ready |

The appropriate model depends on business recovery requirements and acceptable operating costs.

# 🗁 Data Replication Strategies

Data replication is central to a pilot light architecture.

**Asynchronous Replication**

Changes are transferred to the secondary region after they are committed in the primary environment.

Advantages:

* Lower impact on primary application latency.
* Suitable for many cross-region deployments.
* Often easier to implement over long distances.

Limitations:

* Replication lag may cause data loss.
* Secondary data may not contain the latest transactions.

**Synchronous Replication**

A write is acknowledged only after the required replicas have confirmed it.

Advantages:

* Can provide very low data loss.
* Supports strong consistency requirements when correctly implemented.

Limitations:

* Adds latency.
* Requires suitable network connectivity.
* May reduce availability during network failures.
* Not supported across all geographic distances or services.

**Scheduled Backup Copying**

Backups are periodically copied to the recovery region.

Advantages:

* Simple operational model.
* Can provide isolated recovery points.
* Useful for workloads with less demanding RPO requirements.

Limitations:

* Recovery points may be older.
* Data restoration adds recovery time.

# 🗁 RPO and RTO in Pilot Light

Pilot light can support different RPO and RTO targets depending on replication, infrastructure automation, and application complexity.

**Recovery Point Objective**

RPO represents the maximum acceptable data loss measured in time.

For example, if the RPO is 15 minutes, the recovery process must restore data to a point no more than 15 minutes before the disruption, subject to the organization's precise measurement policy.

Factors affecting RPO include:

* Replication frequency.
* Replication lag.
* Database recovery configuration.
* Backup schedules.
* Network reliability.
* Transaction volume.

**Recovery Time Objective**

RTO represents the target maximum time for restoring a service after a disruption.

Factors affecting RTO include:

* Disaster detection.
* Approval and declaration.
* Infrastructure provisioning.
* Compute startup.
* Database promotion.
* Application deployment.
* Configuration retrieval.
* DNS or traffic changes.
* Service validation.

A pilot light environment does not automatically guarantee a short RTO. Recovery must be measured through realistic tests.

# 🗁 Infrastructure Activation

Infrastructure activation provisions the resources that are not continuously running.

A typical activation sequence includes:

1. Confirm the recovery region is available.
2. Verify replicated data.
3. Activate required database services.
4. Provision application compute.
5. Configure load balancers.
6. Deploy application artifacts.
7. Retrieve secrets and configuration.
8. Validate service dependencies.
9. Perform functional tests.
10. Redirect traffic.

The sequence should be automated where possible and documented for manual intervention when automation fails.

# 🗁 Terraform for Pilot Light Infrastructure

Terraform can maintain the recovery environment's foundational resources and define the compute resources required during activation.

Example conceptual configuration:

```hcl
variable "recovery_enabled" {
  type    = bool
  default = false
}

resource "aws_instance" "recovery_app" {
  count = var.recovery_enabled ? 2 : 0

  ami           = var.recovery_ami
  instance_type = "t3.medium"

  subnet_id = var.recovery_subnet_id

  tags = {
    Name        = "recovery-app"
    Environment = "disaster-recovery"
  }
}
```

The example illustrates conditional provisioning. A production implementation must also define the required variables, security groups, IAM permissions, networking, state management, monitoring, and application deployment.

Activation can be performed by changing the recovery variable in a controlled deployment:

```bash
terraform plan \
  -var="recovery_enabled=true"

terraform apply \
  -var="recovery_enabled=true"
```

Terraform state and deployment credentials must remain accessible during a regional disaster. Recovery procedures should account for the availability of remote state backends and provider APIs.

# 🗁 Application Deployment During Recovery

After compute infrastructure is provisioned, application services must be deployed.

A deployment process may include:

* Pulling approved container images.
* Applying Kubernetes manifests.
* Configuring environment variables.
* Retrieving secrets.
* Connecting to the recovered database.
* Registering service endpoints.
* Configuring health checks.
* Running smoke tests.

Example Kubernetes deployment command:

```bash
kubectl apply \
  -f recovery-deployment.yaml

kubectl rollout status \
  deployment/application \
  --timeout=180s
```

The recovery deployment should use the intended recovery cluster and namespace, not an accidentally selected production context.

# 🗁 Database Promotion

When the primary database becomes unavailable, a replicated secondary database may need to be promoted to accept writes.

A database promotion procedure should verify:

* Primary database failure.
* Replica health.
* Replication lag.
* Last successfully replicated transaction.
* Database consistency.
* Application connection configuration.
* Write authority.
* Backup availability.

Promotion should be coordinated to prevent split-brain behavior, where both primary and secondary databases accept independent writes.

The recovery team should also document whether the promotion is reversible and what reconciliation is required before failback.

# 🗁 DNS and Traffic Management

After the recovery environment is ready, traffic must be directed to the recovered application.

Common approaches include:

* DNS record changes.
* Global traffic management.
* Health-based routing.
* Load balancer configuration.
* CDN origin updates.
* API gateway endpoint changes.

DNS-based failover can be affected by caching and TTL values. Some clients and resolvers may continue using previously cached records after a change.

Traffic should only be redirected after the application and its dependencies have passed recovery validation.

# 🗁 Security Considerations

A pilot light environment must be protected even when most of its application infrastructure is inactive.

Important controls include:

* Separate recovery-region administrative access.
* Least-privilege IAM policies.
* Multi-factor authentication.
* Encryption at rest and in transit.
* Protected secrets and encryption keys.
* Restricted management endpoints.
* Immutable backup copies.
* Audit logging.
* Image and artifact integrity verification.
* Continuous configuration monitoring.

Recovery credentials should not depend exclusively on a primary region that may be unavailable during a disaster.

# 🗁 Monitoring the Pilot Light Environment

The secondary environment must be monitored continuously.

Useful monitoring indicators include:

| Metric | Purpose |
|---|---|
| Replication lag | Measures data replication delay |
| Last successful backup | Confirms backup freshness |
| Recovery resource health | Checks foundational infrastructure |
| Recovery region availability | Detects regional service problems |
| Image availability | Confirms application artifacts are accessible |
| Secret accessibility | Verifies recovery credentials |
| Recovery automation status | Identifies deployment failures |
| Configuration drift | Detects differences from the approved design |

Monitoring should alert the operations team when the recovery environment becomes unable to meet its recovery objectives.

# 🗁 Failover and Failback

**Failover**

Failover moves production operations from the primary environment to the recovery environment.

The process typically involves:

1. Confirming the incident.
2. Declaring the disaster.
3. Activating recovery infrastructure.
4. Promoting replicated data where necessary.
5. Deploying applications.
6. Validating services.
7. Redirecting traffic.
8. Monitoring the recovered environment.

**Failback**

Failback returns production operations to the original environment or another designated primary environment after the incident has been resolved.

A failback plan should include:

* Repairing the original environment.
* Establishing replication from the active recovery environment.
* Synchronizing data.
* Validating consistency.
* Planning the traffic transition.
* Confirming application readiness.
* Executing controlled failback.
* Monitoring the restored primary environment.

Failback should not simply reverse DNS records. Database write authority and data consistency must be handled explicitly.

# 🗁 Cost Optimization

Pilot light reduces costs by avoiding continuous operation of the entire secondary production environment.

Cost considerations include:

* Minimal recovery compute.
* Replicated database capacity.
* Backup storage.
* Cross-region data transfer.
* Recovery networking.
* Monitoring.
* Artifact storage.
* Recovery testing.
* Automation services.

Compute savings should not compromise the ability to provision the required capacity during a disaster.

Capacity limits, service quotas, regional availability, and instance-family availability should be checked before relying on a recovery design.

# 🗁 Common Pilot Light Problems

| Problem | Cause | Improvement |
|---|---|---|
| Recovery takes too long | Excessive manual provisioning | Automate activation |
| Database is outdated | Replication lag | Monitor replication and review RPO |
| Recovery compute cannot start | Quota or capacity limitations | Validate regional capacity |
| Application deployment fails | Missing images or artifacts | Replicate and verify artifacts |
| Secrets are unavailable | Recovery depends on primary region | Establish independent secret access |
| DNS transition is delayed | Caching and TTL behavior | Test traffic management |
| Database split-brain | Both environments accept writes | Enforce single-writer control |
| Terraform deployment fails | Inaccessible state backend | Protect and test state recovery |
| Recovery network is incomplete | Missing routes or firewall rules | Maintain tested network definitions |
| Recovery process is undocumented | No operational runbook | Maintain and exercise procedures |

# 🗁 Practical Lab: Design a Pilot Light Architecture

Scenario:

An organization operates a web application in one cloud region. Its database contains customer information, and the business requires a secondary recovery environment.

Tasks:

1. Identify critical application components.
2. Select a secondary cloud region.
3. Design the recovery network.
4. Configure database replication.
5. Define backup retention.
6. Store application images in an accessible registry.
7. Prepare infrastructure definitions.
8. Configure IAM and secrets access.
9. Define infrastructure activation steps.
10. Establish monitoring and alerts.
11. Define RPO and RTO.
12. Document failover and failback.

Expected outcome:

A secondary environment that maintains essential recovery components and can activate the application when required.

# 🗁 Practical Lab: Simulate Pilot Light Activation

Scenario:

The primary application region is declared unavailable during a controlled recovery exercise.

Tasks:

1. Verify that the recovery region is available.
2. Check database replication status.
3. Record the latest available recovery point.
4. Activate the database.
5. Provision application compute.
6. Deploy application containers.
7. Configure load balancing.
8. Run application health checks.
9. Validate critical business operations.
10. Redirect test traffic.
11. Record actual recovery duration.
12. Compare results with RTO and RPO.

Expected outcome:

A working recovery application deployed from the pilot light environment with documented recovery measurements.

# 🗁 Best Practices

* Maintain only the minimum essential recovery infrastructure.
* Continuously protect critical data.
* Monitor replication lag.
* Maintain independent backup copies.
* Keep application artifacts available in the recovery region.
* Use Infrastructure as Code for repeatable provisioning.
* Protect Terraform state and recovery credentials.
* Validate service quotas and regional capacity.
* Automate database promotion carefully.
* Prevent split-brain database writes.
* Test DNS and traffic transitions.
* Monitor recovery infrastructure continuously.
* Maintain independent access to secrets and encryption keys.
* Test complete failover and failback procedures.
* Measure actual RTO and RPO.
* Update recovery runbooks after every exercise.

# 🗁 Knowledge Check

1. What is a pilot light disaster recovery strategy?
2. Why does pilot light keep only a minimal recovery environment active?
3. Which infrastructure components should remain available?
4. How does pilot light differ from backup and restore?
5. How does pilot light differ from warm standby?
6. Why is database replication important?
7. What is the difference between synchronous and asynchronous replication?
8. Which activities contribute to pilot light recovery time?
9. Why should application images be available in the recovery region?
10. How can Terraform support infrastructure activation?
11. What causes database split-brain?
12. Why must DNS changes be tested?
13. Which metrics help monitor recovery readiness?
14. Why is failback more than simply reversing traffic routing?

# 🗁 Summary

Pilot light is a cloud disaster recovery strategy that maintains essential infrastructure and protected data in a secondary location while leaving most application compute resources inactive.

When a disaster occurs, the organization activates the recovery environment by provisioning compute, deploying applications, promoting data services, and redirecting traffic.

It offers a useful balance between recovery speed and operating cost. Its effectiveness depends on continuous data protection, tested automation, regional capacity, secure recovery access, and well-defined operational procedures.

A pilot light environment is only valuable when it can be activated successfully within the organization's recovery objectives.

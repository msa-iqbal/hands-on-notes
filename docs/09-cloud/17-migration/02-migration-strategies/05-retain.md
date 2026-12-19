# Retaining Applications (Retain)

Retaining is a cloud migration strategy in which an organization keeps an existing application in its current environment instead of migrating or replacing it immediately.

The application may remain on-premises, in an existing hosting environment, or in another established infrastructure platform while the organization migrates other workloads.

Retaining is one of the strategies in the **Six Rs of cloud migration**. It is also known as *revisit*, because an organization may decide to migrate the application at a later date when technical, financial, regulatory, or business conditions become more favorable.

### 🖆 Learning Objectives

By the end of this document, you should be able to:

* Explain the retain migration strategy.
* Identify applications that should remain in their existing environment.
* Understand technical, financial, and regulatory reasons for retaining workloads.
* Evaluate application dependencies and migration constraints.
* Manage retained applications alongside cloud workloads.
* Plan hybrid connectivity and security.
* Establish a future migration review process.
* Monitor and optimize retained infrastructure.

# 🗁 Understanding the Retain Strategy

### 🖆 Definition

Retaining means deliberately keeping an application in its existing environment rather than migrating it as part of the current cloud migration program.

This is an intentional architectural decision, not necessarily a failure to migrate.

For example, an organization may migrate its web application, reporting platform, and development environments to the cloud while retaining a legacy financial application in its existing data center.

### 🖆 Retain Strategy Architecture

```mermaid
flowchart TB
    USERS[Organization Users]

    subgraph Cloud["Cloud Environment"]
        WEB[Web Application]
        API[Cloud API]
        DB[(Cloud Database)]
        WEB --> API
        API --> DB
    end

    subgraph Existing["Existing Data Center"]
        LEGACY[Retained Legacy Application]
        LEGACYDB[(Legacy Database)]
        LEGACY --> LEGACYDB
    end

    USERS --> WEB
    USERS --> LEGACY
    API <-->|Secure Hybrid Connectivity| LEGACY
```

This architecture allows cloud-based and retained applications to coexist.

### 🖆 Retain vs. Other Migration Strategies

| Strategy | Action | Typical Reason |
|---|---|---|
| Rehost | Move without major changes | Rapid infrastructure migration |
| Replatform | Move with limited optimization | Improve managed infrastructure |
| Refactor | Redesign the application | Achieve cloud-native capabilities |
| Repurchase | Replace with another product | Adopt a suitable commercial solution |
| Retain | Keep the existing application | Migration is not currently justified |
| Retire | Decommission the application | No longer needed |

# 🗁 Reasons for Retaining Applications

### 🖆 Regulatory Requirements

Some applications process information subject to strict regulatory, contractual, or data residency requirements.

Migration may require additional legal review, certification, or infrastructure changes.

Examples include:

* Government information systems.
* Financial transaction platforms.
* Healthcare records.
* Applications with contractual hosting restrictions.
* Systems subject to specific data sovereignty requirements.

Retaining an application may be appropriate until the organization can demonstrate that a proposed cloud environment satisfies all applicable obligations.

### 🖆 Technical Limitations

An application may depend on technologies that are difficult to migrate.

Examples include:

* Unsupported operating systems.
* Legacy hardware interfaces.
* Specialized devices.
* Proprietary database engines.
* Hard-coded infrastructure dependencies.
* Applications requiring specialized network protocols.
* Software that cannot run in a supported cloud environment.

### 🖆 Business Constraints

Migration may conflict with current business priorities.

Examples include:

* Critical business operations cannot tolerate downtime.
* A major product release is in progress.
* The application is scheduled for replacement.
* A merger or restructuring is underway.
* The application is used only during specific business periods.

### 🖆 Financial Considerations

Migration may not provide sufficient financial value.

Potential reasons include:

* High application modernization costs.
* Expensive data transfer.
* Significant licensing changes.
* Large integration redevelopment requirements.
* Short remaining application lifespan.
* Limited expected cloud utilization benefits.

Compare the cost of retaining the application with the full cost of migrating or replacing it.

### 🖆 Operational Dependencies

Applications may depend on physical infrastructure or systems that cannot be moved immediately.

Examples include:

* Industrial control systems.
* Manufacturing equipment.
* Specialized laboratory systems.
* Local network appliances.
* Hardware-based authentication systems.

These dependencies may require the application to remain in its current environment.

# 🗁 Identifying Retain Candidates

### 🖆 Application Assessment

Evaluate each application before deciding to retain it.

| Assessment Area | Questions |
|---|---|
| Business criticality | How important is the application? |
| Technical compatibility | Can it run in a supported cloud environment? |
| Compliance | Are there restrictions on migration? |
| Dependencies | Does it rely on local systems or hardware? |
| Availability | Can it tolerate migration downtime? |
| Cost | Is migration financially justified? |
| Lifecycle | How long will the application remain in use? |
| Security | Can the existing environment remain secure? |
| Modernization | Is a replacement or upgrade planned? |

### 🖆 Application Dependency Mapping

Identify all systems and services connected to the retained application.

Dependencies may include:

* Databases.
* Authentication systems.
* File servers.
* DNS services.
* Network appliances.
* External APIs.
* Reporting systems.
* Backup platforms.
* Monitoring systems.

```mermaid
flowchart TB
    APP[Retained Business Application]

    APP --> DB[(Database)]
    APP --> AUTH[Identity Provider]
    APP --> FILE[File Storage]
    APP --> API[External API]
    APP --> REPORT[Reporting System]

    DB --> BACKUP[Backup Platform]
    APP --> MONITOR[Monitoring Platform]
```

Dependency mapping helps prevent unexpected failures when other systems are migrated.

### 🖆 Retention Decision Matrix

A simple assessment can help determine whether an application should remain in its current environment.

| Condition | Possible Decision |
|---|---|
| Cloud migration is prohibited | Retain |
| Application has unsupported hardware dependencies | Retain temporarily |
| Migration cost exceeds expected benefit | Retain or reconsider later |
| Application is scheduled for retirement | Retain until retirement |
| Replacement product is not ready | Retain temporarily |
| Cloud migration provides clear business value | Evaluate migration |
| Application is no longer required | Evaluate retirement |

Retention decisions should have documented reasons and an accountable owner.

# 🗁 Managing Retained Applications

### 🖆 Operational Ownership

A retained application still requires operational management.

Define responsibility for:

* Application maintenance.
* Infrastructure management.
* Operating system updates.
* Database administration.
* Security patching.
* Backup and recovery.
* Monitoring.
* Incident response.
* License management.

Retaining an application does not mean leaving it unmanaged.

### 🖆 Infrastructure Maintenance

Maintain the underlying environment with appropriate operational controls.

Examples include:

* Hardware lifecycle management.
* Operating system patching.
* Storage capacity monitoring.
* Network configuration reviews.
* Database maintenance.
* Backup verification.
* Disaster recovery testing.

### 🖆 Software Lifecycle Management

Document:

* Application version.
* Runtime version.
* Operating system version.
* Database version.
* Vendor support status.
* License expiration.
* Upgrade requirements.
* End-of-life dates.

Unsupported software can increase operational and security risk. Include its remediation or replacement in the application lifecycle plan.

# 🗁 Hybrid Cloud Connectivity

### 🖆 Understanding Hybrid Architecture

When retained applications need to communicate with cloud workloads, the organization requires secure connectivity between environments.

Common connectivity options include:

* Site-to-site VPN.
* Dedicated private network connections.
* Private service endpoints.
* Secure application gateways.
* API-based integration.

### 🖆 Hybrid Network Architecture

```mermaid
flowchart TB
    subgraph Cloud["Cloud Environment"]
        CLOUDAPP[Cloud Application]
        CLOUDDB[(Cloud Database)]
        CLOUDAPP --> CLOUDDB
    end

    subgraph OnPrem["On-Premises Environment"]
        LEGACY[Retained Application]
        LEGACYDB[(Local Database)]
        LEGACY --> LEGACYDB
    end

    CLOUDAPP <-->|Encrypted VPN or Private Link| LEGACY
```

### 🖆 Network Planning

Plan the following:

* IP address ranges.
* Routing.
* DNS resolution.
* Firewall rules.
* Network segmentation.
* Bandwidth.
* Latency.
* Redundant connectivity.
* Access control.
* Monitoring.

Avoid unnecessary network access between retained and cloud workloads. Allow only required communication paths.

### 🖆 Connectivity Reliability

For business-critical systems, consider:

* Redundant VPN tunnels.
* Secondary network connections.
* Failover routing.
* Connectivity monitoring.
* Bandwidth capacity planning.
* Recovery procedures.

Document what happens when the cloud environment or retained data center becomes unavailable.

# 🗁 Security for Retained Workloads

### 🖆 Identity and Access Management

Apply centralized identity and access management where practical.

Use:

* Role-based access control.
* Multi-factor authentication.
* Privileged access management.
* Service account restrictions.
* Periodic access reviews.
* Centralized authentication.
* Auditable administrative access.

### 🖆 Network Security

Protect retained systems using:

* Firewalls.
* Network segmentation.
* Intrusion detection.
* Restricted administrative access.
* Secure remote connectivity.
* Network traffic monitoring.

### 🖆 Vulnerability Management

Establish a process to:

1. Discover assets.
2. Identify software versions.
3. Scan for vulnerabilities.
4. Prioritize findings.
5. Apply patches where supported.
6. Document exceptions.
7. Implement compensating controls.
8. Reassess periodically.

### 🖆 Security Monitoring

Collect and review:

* Authentication events.
* Administrative activity.
* Firewall logs.
* Application logs.
* Database access logs.
* System events.
* Vulnerability findings.

Where possible, integrate retained application logs with centralized monitoring and security operations platforms.

# 🗁 Data Protection and Disaster Recovery

### 🖆 Backup Strategy

Define backup requirements for retained workloads.

Include:

* Full backups.
* Incremental backups.
* Database backups.
* Configuration backups.
* Application file backups.
* Off-site backup copies.
* Backup encryption.
* Retention policies.

### 🖆 Recovery Objectives

Define:

**Recovery Time Objective (RTO):** The maximum acceptable time to restore a service after disruption.

**Recovery Point Objective (RPO):** The maximum acceptable amount of data loss measured in time.

For example:

| Metric | Target |
|---|---|
| RTO | 4 hours |
| RPO | 30 minutes |

These are example targets. Actual objectives should reflect business requirements.

### 🖆 Disaster Recovery Architecture

```mermaid
flowchart TB
    PRIMARY[Primary Data Center]
    APP[Retained Application]
    DB[(Primary Database)]

    BACKUP[Backup Platform]
    DR[Disaster Recovery Site]

    PRIMARY --> APP
    APP --> DB
    DB -->|Scheduled Backup or Replication| BACKUP
    BACKUP --> DR
    DR --> RECOVERY[Recovery Environment]
```

### 🖆 Recovery Testing

Test:

* Backup restoration.
* Database recovery.
* Application startup.
* Network connectivity.
* Authentication.
* Data integrity.
* Business workflows.
* Recovery time.

A backup is only useful when the organization can restore it successfully.

# 🗁 Hybrid Operations and Governance

### 🖆 Centralized Monitoring

Monitor retained and cloud environments through a consistent operational framework.

Important metrics include:

* CPU and memory usage.
* Disk utilization.
* Network latency.
* Application availability.
* Database performance.
* Backup success.
* Security events.
* Incident volume.

### 🖆 Configuration Management

Maintain accurate records of:

* Servers.
* Operating systems.
* Application versions.
* Network dependencies.
* Database instances.
* Software licenses.
* Security controls.
* Support contracts.

A configuration management database (CMDB) can help track relationships and ownership.

### 🖆 Cost Management

Retained environments still incur costs.

Track:

* Hardware depreciation.
* Data center space.
* Power and cooling.
* Network connectivity.
* Software licenses.
* Support contracts.
* Maintenance.
* IT staffing.
* Backup and disaster recovery.

Compare these costs with the estimated cost of future migration or replacement.

### 🖆 Governance and Ownership

Each retained application should have:

* A business owner.
* A technical owner.
* A documented retention reason.
* A security classification.
* A support model.
* A maintenance plan.
* A review date.
* A future disposition decision.

# 🗁 Future Migration Planning

### 🖆 Retention Is Not Always Permanent

Retention decisions should be reviewed when circumstances change.

Examples of review triggers:

* Vendor support becomes unavailable.
* Hardware approaches end of life.
* Regulatory requirements change.
* Cloud services gain required capabilities.
* Application modernization becomes affordable.
* Business processes change.
* A replacement product becomes available.

### 🖆 Retention Review Lifecycle

```mermaid
flowchart TD
    ASSESS[Assess Application]
    DECISION{Retention Justified?}

    RETAIN[Keep Existing Environment]
    REVIEW[Schedule Periodic Review]
    MIGRATE[Plan Migration]
    REPLACE[Evaluate Replacement]
    RETIRE[Retire Application]

    ASSESS --> DECISION
    DECISION -->|Yes| RETAIN
    RETAIN --> REVIEW
    REVIEW --> ASSESS
    DECISION -->|No| MIGRATE
    MIGRATE --> REPLACE
    MIGRATE --> RETIRE
```

### 🖆 Review Schedule

A review should evaluate:

* Business relevance.
* Security posture.
* Vendor support.
* Infrastructure lifecycle.
* Operational cost.
* Compliance.
* Technical compatibility.
* Modernization opportunities.

The review frequency should be based on business criticality and risk.

# 🗁 Retain Strategy Challenges

### 🖆 Technical Debt

Legacy applications may continue accumulating technical debt.

Mitigation:

* Document known limitations.
* Maintain supported dependencies.
* Prioritize critical upgrades.
* Plan modernization.
* Track technical risks.

### 🖆 Hybrid Complexity

Operating cloud and on-premises systems simultaneously introduces additional complexity.

Mitigation:

* Standardize network connectivity.
* Centralize monitoring.
* Define clear ownership.
* Automate operational tasks.
* Document dependencies.

### 🖆 Security Gaps

Retained applications may have outdated security controls.

Mitigation:

* Perform regular security assessments.
* Apply supported patches.
* Restrict access.
* Monitor activity.
* Implement compensating controls where necessary.

### 🖆 Increasing Operational Costs

Maintaining aging infrastructure may become more expensive over time.

Mitigation:

* Track total operating costs.
* Review hardware lifecycle.
* Optimize capacity.
* Compare replacement alternatives.
* Reassess retention periodically.

### 🖆 Skills and Vendor Support

Legacy systems may depend on specialized knowledge or vendors with limited support.

Mitigation:

* Document operational procedures.
* Maintain knowledge transfer.
* Identify replacement expertise.
* Review support contracts.
* Develop a transition plan.

# 🗁 Practical Labs

### 🖆 Lab: Identify Retained Applications

Create an inventory of five applications in a sample organization.

For each application, record:

* Business purpose.
* Technical dependencies.
* Hosting environment.
* Compliance requirements.
* Migration constraints.
* Operating costs.
* Retention justification.

### 🖆 Lab: Design a Hybrid Architecture

Design an environment containing:

* Two cloud applications.
* One retained legacy application.
* A cloud database.
* An on-premises database.
* Secure network connectivity.

Use a Mermaid diagram to represent the architecture.

### 🖆 Lab: Create a Retention Risk Register

Document at least five risks associated with retaining an application.

For each risk, record:

* Risk description.
* Likelihood.
* Business impact.
* Mitigation.
* Responsible owner.

### 🖆 Lab: Build a Disaster Recovery Plan

Define RTO and RPO for a retained application.

Create a recovery workflow covering:

* Backup selection.
* Infrastructure restoration.
* Database recovery.
* Application startup.
* Validation.
* Business approval.

### 🖆 Lab: Create a Retention Review Plan

Prepare a review schedule for retained workloads.

Include technical support status, security posture, operating costs, business relevance, and future migration options.

# 🗁 Best Practices

* Retain applications for documented business or technical reasons.
* Assign an accountable owner to every retained workload.
* Maintain accurate dependency documentation.
* Keep operating systems and applications supported.
* Monitor security vulnerabilities.
* Protect retained workloads with appropriate network controls.
* Maintain tested backups and recovery procedures.
* Integrate monitoring across cloud and on-premises environments.
* Track infrastructure and operational costs.
* Review retention decisions periodically.
* Define future migration, replacement, or retirement options.

# 🗁 Knowledge Check

### 🖆 Questions

1. What is the retain migration strategy?
2. Why might an organization intentionally retain an application?
3. How does retaining differ from retiring?
4. What technical dependencies can prevent cloud migration?
5. Why is dependency mapping important?
6. What is a hybrid cloud architecture?
7. What are RTO and RPO?
8. Why should retained applications remain under active security monitoring?
9. What events should trigger a retention review?
10. Why should every retained application have an accountable owner?

### 🖆 Practical Assignment

Design a retention strategy for an organization that is migrating most of its infrastructure to the cloud but must keep a legacy financial application in its existing data center.

Your strategy must include:

* Application assessment.
* Retention justification.
* Dependency mapping.
* Hybrid network architecture.
* Identity and access controls.
* Security monitoring.
* Backup and disaster recovery.
* Operational ownership.
* Cost management.
* Periodic review criteria.
* Future migration or retirement plan.

Use Mermaid diagrams for all architecture and process diagrams.

# 🗁 Summary

Retaining is a deliberate cloud migration strategy in which an application remains in its existing environment because migration is not currently justified or feasible.

Reasons include regulatory requirements, technical limitations, business constraints, financial considerations, and infrastructure dependencies.

Retained workloads must continue to receive proper maintenance, security, monitoring, backup, and operational support.

The retain decision should be documented and reviewed periodically so that applications can be migrated, replaced, or retired when business and technical conditions change.

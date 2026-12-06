# Database Migration Strategies

Database migration strategies define how an organization moves database workloads from a source environment to a target environment while controlling downtime, data consistency, application compatibility, cost, and operational risk.

Selecting the right strategy depends on database size, workload characteristics, source and target compatibility, business continuity requirements, available migration tools, and acceptable downtime.

A migration strategy should describe not only how data is transferred, but also how applications are transitioned, how failures are handled, and how the organization verifies successful completion.

# 🗁 Learning Objectives

By the end of this document, you should be able to:

* Compare common database migration strategies.
* Understand the 6 Rs of migration in a database context.
* Select appropriate migration strategies for different workloads.
* Understand one-time, phased, and continuous migration.
* Design offline and online migration workflows.
* Plan database cutover and rollback.
* Evaluate migration tools and synchronization methods.
* Build a migration strategy based on business requirements.

# 🗁 Database Migration Strategy Fundamentals

A migration strategy is a high-level approach that determines how the source database will transition to the target environment.

It answers important questions:

* Will the database engine remain the same?
* Will the schema be redesigned?
* Will the application need modification?
* Can the source database remain online during migration?
* How will ongoing changes be synchronized?
* When will the target become authoritative?
* How will rollback work?
* How will success be measured?

A migration strategy should be selected before implementation begins.

# 🗁 The 6 Rs of Database Migration

The 6 Rs describe common approaches for modernizing or moving workloads.

| Strategy | Description | Database example |
|---|---|---|
| Rehost | Move with minimal changes | Move PostgreSQL from a server to a cloud VM |
| Replatform | Move to a managed platform with limited changes | Move PostgreSQL to a managed PostgreSQL service |
| Refactor | Redesign the workload or architecture | Split a monolithic database into service-owned databases |
| Repurchase | Replace the existing system with a different product | Replace a self-hosted database-backed application with a SaaS platform |
| Retain | Keep the database in its current environment | Retain a legacy database due to dependencies |
| Retire | Decommission an unnecessary database | Remove an unused reporting database |

These strategies are useful for portfolio planning. They do not prescribe a specific data transfer or synchronization technique.

# 🗁 Rehost Strategy

Rehosting moves the database to new infrastructure while keeping its database engine and architecture largely unchanged.

Example:

```mermaid id="n4y6t2"
flowchart LR
    A["On-Premises PostgreSQL"] --> B["Database Backup or Replication"]
    B --> C["Cloud Virtual Machine"]
    C --> D["Application Reconnection"]
```

**Characteristics**

* Minimal database redesign.
* Existing database engine remains in use.
* Existing application queries usually remain compatible.
* Infrastructure and network configuration change.
* Operational responsibilities may remain with the organization.

**Advantages**

* Relatively straightforward migration.
* Limited application modification.
* Useful for time-constrained infrastructure moves.
* Preserves familiar database operations.

**Disadvantages**

* Existing operational problems may remain.
* Database patching and maintenance may still be customer-managed.
* Cloud-native capabilities may not be fully utilized.
* Infrastructure sizing and licensing require review.

**Suitable scenarios**

* Legacy applications with strict database dependencies.
* Rapid data center exits.
* Applications requiring minimal modification.
* Temporary migration to cloud infrastructure.

# 🗁 Replatform Strategy

Replatforming moves the database to a managed or optimized database service while preserving the database engine or most of its application-facing behavior.

Example:

```mermaid id="4l2j3a"
flowchart LR
    A["Self-Managed PostgreSQL"] --> B["Schema and Data Migration"]
    B --> C["Managed PostgreSQL"]
    C --> D["Managed Backups and Monitoring"]
```

**Characteristics**

* Database engine usually remains the same.
* Infrastructure management changes.
* Managed backup and monitoring capabilities may become available.
* Some configuration and extension changes may be necessary.

**Advantages**

* Reduced infrastructure administration.
* Managed maintenance and backup features.
* Easier integration with cloud monitoring and security.
* Potentially improved availability options.

**Disadvantages**

* Service-specific limitations.
* Potential licensing or service costs.
* Some extensions and administrative operations may be unavailable.
* Application connectivity may require changes.

**Suitable scenarios**

* Organizations adopting managed databases.
* Teams seeking reduced operational overhead.
* Applications with compatible database engines.
* Workloads requiring managed backup and HA capabilities.

# 🗁 Refactor Strategy

Refactoring changes the database architecture or application data access model to take advantage of a different technology or design.

Example:

```mermaid id="a6s8v3"
flowchart TD
    A["Legacy Monolithic Database"] --> B["Architecture Assessment"]
    B --> C["Domain and Data Separation"]
    C --> D["New Database Design"]
    D --> E["Data Transformation"]
    E --> F["Application Modernization"]
```

**Characteristics**

* Database schema may change significantly.
* Data models may be redesigned.
* Application code may need substantial changes.
* Service boundaries and ownership may be introduced.

**Advantages**

* Supports architectural modernization.
* Can improve scalability and maintainability.
* Removes some legacy constraints.
* Enables technology selection based on workload requirements.

**Disadvantages**

* Higher development effort.
* More complex data consistency requirements.
* Requires extensive testing.
* May involve significant application redesign.

**Suitable scenarios**

* Legacy database modernization.
* Monolithic application decomposition.
* Relational-to-NoSQL transformations.
* Workloads with fundamentally changing access patterns.

# 🗁 Repurchase Strategy

Repurchasing replaces an existing database-backed solution with a different commercial or managed product.

Example:

```text
Self-Hosted CRM
      |
      v
Managed SaaS CRM
```

The database may no longer be directly managed by the organization.

Migration may involve:

* Exporting existing business records.
* Transforming data into the new product's import format.
* Mapping users and permissions.
* Rebuilding integrations.
* Validating historical records.

This approach can reduce infrastructure management but may introduce vendor dependency and customization limitations.

# 🗁 Retain Strategy

Retaining means keeping a database in its current environment.

Reasons may include:

* Unsupported migration paths.
* Regulatory restrictions.
* Specialized hardware dependencies.
* High migration cost.
* Vendor limitations.
* Temporary business constraints.

Retaining should be an intentional decision with documented risks, ownership, support arrangements, and a future review date.

# 🗁 Retire Strategy

Retiring removes a database that is no longer required.

Before retirement:

1. Identify database owners.
2. Review application and reporting dependencies.
3. Confirm that the data is no longer operationally required.
4. Export or archive records when necessary.
5. Obtain business approval.
6. Disable access.
7. Monitor for unexpected dependencies.
8. Decommission infrastructure according to retention policies.

Retiring unused databases can reduce infrastructure costs, attack surface, and administrative overhead.

# 🗁 Offline Migration Strategy

Offline migration moves the database while application writes are stopped.

It is appropriate when the workload can tolerate a planned maintenance window.

**Workflow**

```mermaid id="d8c4x9"
flowchart TD
    A["Prepare Target"] --> B["Test Migration"]
    B --> C["Schedule Maintenance"]
    C --> D["Stop Application Writes"]
    D --> E["Create Final Backup"]
    E --> F["Transfer and Restore"]
    F --> G["Validate Target"]
    G --> H["Update Application"]
    H --> I["Resume Application"]
```

**Advantages**

* Simple synchronization model.
* No ongoing source changes during transfer.
* Easier final data validation.
* Fewer moving components.

**Limitations**

* Requires downtime.
* Transfer duration depends on data volume.
* Long-running migrations may exceed maintenance windows.

# 🗁 Online Migration Strategy

Online migration keeps the source database operational while data is copied to the target.

It generally uses an initial load followed by continuous change synchronization.

**Workflow**

```mermaid id="x5q2m7"
flowchart TD
    A["Prepare Target Database"] --> B["Initial Data Load"]
    B --> C["Enable Change Capture"]
    C --> D["Apply Changes to Target"]
    D --> E["Monitor Replication Lag"]
    E --> F["Prepare Cutover"]
    F --> G["Briefly Stop Source Writes"]
    G --> H["Apply Remaining Changes"]
    H --> I["Validate Consistency"]
    I --> J["Switch Application to Target"]
```

**Advantages**

* Reduces planned downtime.
* Suitable for large databases.
* Supports extensive target testing before cutover.
* Can synchronize changes during the initial load.

**Limitations**

* Requires more complex tooling.
* Replication lag must be controlled.
* Schema compatibility must be maintained.
* Cutover still requires coordination.
* Rollback becomes difficult after target-side writes begin.

# 🗁 One-Time Migration Strategy

A one-time migration transfers the database in a single planned operation.

It is often used for small databases or systems that can tolerate downtime.

```mermaid id="q8f4k2"
flowchart LR
    A["Source Database"] --> B["Export"]
    B --> C["Transfer"]
    C --> D["Import"]
    D --> E["Target Database"]
```

Typical steps:

1. Prepare the target.
2. Stop application writes.
3. Export the source database.
4. Transfer the export.
5. Import the data.
6. Validate the target.
7. Redirect applications.
8. Resume operations.

This approach is simple but may be unsuitable for large databases with strict availability requirements.

# 🗁 Phased Migration Strategy

A phased migration moves database workloads in multiple stages rather than transferring everything at once.

It is useful when an organization has multiple databases, applications, or business domains.

Example:

```mermaid id="t5x8n3"
flowchart TD
    A["Migration Program"] --> B["Phase 1: Development"]
    B --> C["Phase 2: Testing"]
    C --> D["Phase 3: Reporting"]
    D --> E["Phase 4: Internal Applications"]
    E --> F["Phase 5: Production Systems"]
```

**Advantages**

* Reduces the scope of each migration.
* Allows teams to learn from earlier migrations.
* Limits the impact of failures.
* Supports gradual modernization.

**Disadvantages**

* Requires temporary coexistence of environments.
* Data synchronization can become complicated.
* Dependencies between databases may delay migration.
* Operational complexity can increase during transition.

# 🗁 Database-by-Database Migration

In this strategy, databases are migrated individually according to priority and dependency.

Example:

| Database | Priority | Migration sequence |
|---|---|---:|
| Development | Low | 1 |
| Reporting | Medium | 2 |
| Customer | High | 3 |
| Payment | Critical | 4 |

The sequence should consider dependencies, business impact, technical complexity, and recovery requirements rather than priority alone.

# 🗁 Application-by-Application Migration

Some environments have multiple applications sharing a database.

Application-by-application migration requires careful coordination because different application versions may interact with the same data.

A migration plan should identify:

* Which applications use the database.
* Whether they can support the target engine.
* Whether they can coexist during migration.
* Whether database schemas are shared.
* How connection endpoints will change.
* Whether all applications can be cut over together.

A shared database may require a coordinated migration even when individual applications are deployed separately.

# 🗁 Database Migration With Replication

Replication can keep a target database synchronized while the source remains active.

A common pattern uses an initial snapshot followed by ongoing change replication.

```mermaid id="b3y7m5"
flowchart LR
    A["Source Database"] --> B["Initial Snapshot"]
    B --> C["Target Database"]
    A --> D["Change Stream"]
    D --> E["Replication Engine"]
    E --> C
    C --> F["Cutover"]
```

This strategy is useful when downtime must be minimized.

Before selecting it, verify:

* Source and target compatibility.
* Supported data types.
* Transaction ordering.
* Replication retention.
* Handling of deletes and updates.
* DDL and schema change behavior.
* Target write restrictions.
* Final synchronization requirements.

# 🗁 Database Migration With Change Data Capture

CDC-based migration captures source changes and applies them to the target.

A common sequence is:

1. Establish a consistent initial snapshot.
2. Record the corresponding source log position.
3. Transfer the initial dataset.
4. Start applying changes from the recorded position.
5. Monitor lag and errors.
6. Stop source writes during cutover.
7. Apply remaining changes.
8. Validate the target.
9. Redirect applications.

The initial snapshot and change stream must be coordinated correctly. Otherwise, records can be missed or applied more than once.

CDC tools differ in their guarantees and supported database features.

# 🗁 Database Migration Strategy Selection

Strategy selection should be based on measurable requirements.

| Requirement | Potential strategy |
|---|---|
| Minimal infrastructure change | Rehost |
| Managed database adoption | Replatform |
| Major architecture modernization | Refactor |
| Replace with SaaS | Repurchase |
| Migration not currently justified | Retain |
| Database no longer needed | Retire |
| Small database with acceptable downtime | Offline migration |
| Large database with strict downtime limits | Online migration |
| Many independent databases | Phased migration |
| One simple database | One-time migration |

These are starting points. A final strategy must account for compatibility, operational constraints, and business impact.

# 🗁 Migration Decision Matrix

A decision matrix helps compare candidate migration approaches.

Example:

| Evaluation factor | Offline | Online | Phased |
|---|---|---|---|
| Downtime | Higher | Lower | Depends on phase |
| Complexity | Lower | Higher | Medium to high |
| Data synchronization | Final transfer | Continuous | Depends on design |
| Large databases | Less suitable | Often suitable | Suitable |
| Testing flexibility | Moderate | High | High |
| Operational coordination | Moderate | High | High |

Use weighted scoring when several requirements compete.

Example scoring:

| Factor | Weight | Offline score | Online score |
|---|---:|---:|---:|
| Low downtime | 5 | 1 | 5 |
| Low complexity | 3 | 5 | 2 |
| Large data volume | 4 | 2 | 5 |
| Easy validation | 3 | 4 | 4 |

Weighted scores can help structure a decision, but the weights and scores must reflect actual business requirements.

# 🗁 Migration Cutover Strategies

Cutover is the point at which application workloads begin using the target database as their authoritative data source.

Common approaches include:

**Big-bang cutover**

All relevant applications switch to the target at one scheduled time.

**Rolling cutover**

Applications or workloads move gradually in controlled groups.

**Blue-green database migration**

The target environment is prepared and validated separately before application traffic is redirected.

**Canary cutover**

A limited portion of application traffic is directed to the target before wider adoption, where the architecture and data ownership model permit it.

# 🗁 Blue-Green Database Migration

Blue-green migration maintains separate source and target environments.

The existing environment is called blue, and the new environment is called green.

```mermaid id="p3x8d1"
flowchart TD
    A["Application Traffic"] --> B["Blue Environment"]
    C["Green Environment"] --> D["Target Database"]
    B --> E["Migration and Synchronization"]
    E --> D
    F["Testing and Validation"] --> C
    G["Cutover"] --> H["Application Traffic"]
    H --> C
```

A simplified process:

1. Keep the blue environment active.
2. Prepare the green environment.
3. Synchronize data.
4. Test the green environment.
5. Freeze or coordinate source writes.
6. Complete final synchronization.
7. Redirect application connections.
8. Monitor the new environment.

The database synchronization design must prevent conflicting writes and ensure that the target is consistent at cutover.

# 🗁 Database Rollback Strategies

Rollback planning should be part of migration design rather than an emergency activity added later.

Common rollback approaches include:

**Connection rollback**

Redirect applications to the original database when the target has not accepted writes.

**Backup restoration**

Restore a known-good backup when the target becomes unusable.

**Reverse replication**

Synchronize target changes back to the original environment when supported and correctly configured.

**Forward recovery**

Keep the target environment and correct the problem without returning to the source.

The selected strategy must account for transactions committed after cutover. Simply changing a connection string does not reverse target-side writes.

# 🗁 Migration Risk Assessment

Migration risks should be identified, assigned owners, and tracked throughout the project.

| Risk | Potential impact | Mitigation |
|---|---|---|
| Schema incompatibility | Application errors | Perform schema assessment |
| Data loss | Incorrect business records | Use backups and validation |
| Replication lag | Incomplete target | Monitor and control lag |
| Performance regression | Slow applications | Conduct workload testing |
| Network interruption | Migration failure | Use reliable private connectivity |
| Security exposure | Data compromise | Encrypt and restrict access |
| Incomplete dependencies | Integration failures | Maintain dependency inventory |
| Extended downtime | Business disruption | Rehearse cutover |
| Failed rollback | Prolonged outage | Test rollback procedures |
| Unexpected cost | Budget overrun | Estimate migration and operating costs |

# 🗁 Cloud Migration Tool Selection

Different cloud platforms provide migration services that support specific source and target combinations.

**AWS**

AWS Database Migration Service supports many homogeneous and heterogeneous migration scenarios. AWS Schema Conversion Tool can assist with schema assessment and conversion for supported database combinations.

**Google Cloud**

Google Cloud Database Migration Service supports specific migration paths to supported Google Cloud database services. Capabilities depend on source engine, target service, region, and migration type.

**Microsoft Azure**

Azure Database Migration Service supports supported migration scenarios to Azure database services. The available paths depend on source and target engines and service configurations.

Before selecting a tool, verify:

* Source engine and version support.
* Target engine and version support.
* Supported schema objects.
* CDC capabilities.
* Data volume limits.
* Network requirements.
* Downtime requirements.
* Security and encryption options.
* Monitoring and error reporting.
* Licensing and service costs.

# 🗁 Practical Lab: Design a Cloud Database Migration Strategy

In this lab, you will design a migration strategy for a fictional e-commerce database.

**Scenario**

An e-commerce organization operates PostgreSQL on a self-managed virtual machine.

The organization wants to migrate to a managed PostgreSQL service in the cloud.

Requirements:

* Database size: 500 GB.
* Application must remain available during most of the migration.
* Maximum planned downtime: 30 minutes.
* Database engine should remain PostgreSQL.
* Existing application queries should continue working.
* Data must be validated before cutover.
* The original database must remain available during the rollback window.

**Step 1: Identify the migration type**

The source and target both use PostgreSQL.

Therefore, this is a homogeneous migration.

**Step 2: Select the migration strategy**

The organization wants a managed database service without redesigning the application.

A suitable high-level strategy is replatforming.

**Step 3: Select the data migration approach**

Because the database is 500 GB and planned downtime is limited, an online migration using an initial load and continuous change synchronization is a candidate approach.

**Step 4: Define the architecture**

```mermaid id="g7c4m2"
flowchart TD
    A["Existing Application"] --> B["Source PostgreSQL"]
    B --> C["Initial Data Load"]
    C --> D["Managed PostgreSQL"]
    B --> E["Change Data Capture"]
    E --> D
    D --> F["Target Validation"]
    F --> G["Production Cutover"]
    G --> H["Application Uses Managed PostgreSQL"]
```

**Step 5: Define migration stages**

| Stage | Activity |
|---|---|
| Assessment | Review database schema and workload |
| Preparation | Provision managed PostgreSQL |
| Initial load | Copy existing data |
| Synchronization | Apply ongoing database changes |
| Testing | Validate schema, data, and performance |
| Cutover | Stop source writes and synchronize remaining changes |
| Verification | Test application operations |
| Closure | Monitor target and retain source for rollback period |

**Step 6: Define cutover conditions**

Cutover should proceed only when:

* Initial data load is complete.
* Replication is healthy.
* Replication lag is within the approved threshold.
* Schema compatibility is confirmed.
* Application testing is successful.
* Backup and rollback procedures are ready.
* Business stakeholders approve the maintenance window.

**Step 7: Define rollback conditions**

Rollback may be considered when:

* The target database is unavailable.
* Critical application transactions fail.
* Data validation identifies unacceptable inconsistencies.
* Performance is below the agreed service level.
* Security or access-control requirements are not satisfied.

If the target has accepted writes, the team must reconcile those changes before returning to the source.

**Step 8: Define success criteria**

* All required records are present.
* Data validation passes.
* Application connections work.
* Critical application workflows succeed.
* Target performance meets requirements.
* Planned downtime remains within 30 minutes.
* Backups and monitoring are operational.

**Lab completion criteria**

* A migration strategy is selected and justified.
* Migration architecture is documented.
* Data synchronization is planned.
* Cutover conditions are defined.
* Rollback conditions are documented.
* Technical and business validation criteria are established.

# 🗁 Migration Strategy Documentation Template

Use this structure when documenting a real migration strategy.

```markdown
# Database Migration Strategy

## Source Environment
- Database engine:
- Database version:
- Hosting environment:
- Database size:
- Workload characteristics:

## Target Environment
- Database engine:
- Database version:
- Cloud provider:
- Region:
- High-availability configuration:

## Migration Approach
- Migration classification:
- Migration strategy:
- Offline or online:
- Data transfer mechanism:
- Schema conversion requirements:

## Business Requirements
- Maximum downtime:
- RPO:
- RTO:
- Security requirements:
- Compliance requirements:

## Migration Execution
- Preparation:
- Initial data transfer:
- Change synchronization:
- Testing:
- Cutover:

## Rollback
- Rollback conditions:
- Rollback procedure:
- Data reconciliation:
- Source retention period:

## Acceptance Criteria
- Data validation:
- Application validation:
- Performance validation:
- Security validation:
- Business approval:
```

# 🗁 Best Practices

* Choose a strategy based on business requirements rather than tool availability.
* Assess database compatibility before migration.
* Separate migration strategy from data transfer implementation.
* Rehearse the complete migration using representative data.
* Use online migration when downtime requirements justify its complexity.
* Monitor replication lag and synchronization errors.
* Establish explicit cutover and rollback conditions.
* Validate both technical data integrity and business correctness.
* Keep the source environment available during the agreed rollback period.
* Secure migration accounts, network paths, and temporary data.
* Document migration decisions and operational ownership.
* Measure migration results against approved objectives.

# 🗁 Knowledge Check

**Conceptual Questions**

1. What are the 6 Rs of migration?
2. What is the difference between rehosting and replatforming?
3. When is refactoring a suitable migration strategy?
4. What is the difference between offline and online migration?
5. Why is phased migration useful?
6. What is blue-green database migration?
7. What is the purpose of change data capture?
8. Why must cutover conditions be defined in advance?
9. Why can rollback become difficult after target-side writes begin?
10. Which factors influence migration strategy selection?

**Practical Exercises**

1. Design a rehost migration for PostgreSQL on a cloud VM.
2. Design a replatform migration to a managed PostgreSQL service.
3. Compare offline and online migration for a 1 TB database.
4. Create a phased migration plan for five databases.
5. Define cutover and rollback conditions for a production migration.
6. Build a weighted migration decision matrix.
7. Document the migration architecture using Mermaid.
8. Write a migration strategy document using the provided template.

# 🗁 Summary

Database migration strategies determine how databases transition between infrastructure platforms, database engines, and architectures.

The 6 Rs provide a framework for deciding whether to rehost, replatform, refactor, repurchase, retain, or retire a database workload.

Offline migration offers a simpler process but requires downtime. Online migration uses continuous synchronization to reduce planned downtime. Phased and blue-green approaches help control risk when moving complex workloads.

A reliable strategy includes source assessment, target design, data synchronization, validation, cutover, rollback, and post-migration monitoring.

The best migration strategy is the one that satisfies technical compatibility, data integrity, business continuity, security, and operational requirements.

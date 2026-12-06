# Replatform Migration

Replatform migration is a cloud migration strategy in which an application or workload is moved to a cloud environment with selected optimizations, while preserving its core architecture and business functionality.

It is often described as **lift, tinker, and shift** because the workload is moved while some components are adjusted to take advantage of cloud capabilities.

Unlike rehosting, which aims to make minimal changes, replatforming introduces targeted improvements without completely redesigning the application.

For example, an organization may migrate an application from an on-premises server to a cloud virtual machine while moving its self-managed database to a managed database service.

# 🗁 Learning Objectives

By the end of this document, you will be able to:

* Understand replatform migration.
* Distinguish replatforming from rehosting and refactoring.
* Identify suitable replatform workloads.
* Understand common platform optimization techniques.
* Plan database and application platform migration.
* Use managed cloud services during migration.
* Understand compatibility and dependency considerations.
* Plan testing, cutover, and rollback.
* Evaluate replatforming benefits and limitations.

# 🗁 What Is Replatform Migration?

Replatform migration moves workloads to a cloud environment while making selected changes to improve operational efficiency, scalability, performance, or maintainability.

The application usually retains its fundamental architecture and business logic.

Common replatforming changes include:

* Moving a self-managed database to a managed database service.
* Replacing locally installed web server infrastructure with a managed application platform.
* Moving files to cloud object storage.
* Using managed caching services.
* Replacing manually managed load balancers with cloud load balancing.
* Moving application runtime environments to managed services.
* Introducing managed monitoring and backup.

The objective is to gain cloud benefits without the cost and complexity of a complete application redesign.

# 🗁 Replatform Architecture

Consider an application that currently runs on a local server with a self-managed database.

During replatforming, the application may move to cloud compute while the database moves to a managed database service.

```mermaid
flowchart LR
    subgraph Source["On-Premises Environment"]
        A[Web Application]
        B[Self-Managed Database]
        C[Local File Storage]
    end

    D[Migration and Platform Changes]

    subgraph Cloud["Cloud Environment"]
        E[Cloud Application Platform]
        F[Managed Database]
        G[Object Storage]
        H[Cloud Monitoring]
    end

    A --> D
    B --> D
    C --> D

    D --> E
    D --> F
    D --> G
    E --> H
    F --> H
```

The application may require configuration changes to connect to the managed database and cloud storage, but its core business logic can remain unchanged.

# 🗁 Rehost vs Replatform vs Refactor

These migration strategies differ in the amount of architectural change involved.

| Strategy | Application Changes | Main Objective |
|---|---|---|
| Rehost | Minimal | Move workloads quickly |
| Replatform | Limited and targeted | Improve selected platform components |
| Refactor | Significant | Redesign or modernize application architecture |

Example:

* Rehost: Move an application and its database to cloud virtual machines.
* Replatform: Move the application to cloud compute and the database to a managed database service.
* Refactor: Redesign the application into independently deployable services using cloud-native architecture.

Replatforming occupies a middle ground between infrastructure relocation and extensive modernization.

# 🗁 When to Choose Replatform

Replatforming is suitable when:

* The application is compatible with the target cloud platform.
* The organization wants managed infrastructure services.
* The existing application architecture is stable.
* Database administration creates significant operational overhead.
* Selected components need better scalability.
* The organization wants cloud optimization without rewriting the application.
* The migration budget does not support a full modernization project.

It may be unsuitable when the application depends heavily on unsupported database features, specialized operating system behavior, or infrastructure that cannot be replaced without substantial redesign.

# 🗁 Common Replatforming Scenarios

**Database Modernization**

Move a self-managed database to a managed database service while preserving the application data model and most SQL behavior.

**Application Hosting**

Move an application from manually managed servers to a managed application hosting platform.

**Storage Modernization**

Replace local file storage with cloud object storage or managed file storage.

**Caching**

Replace a locally managed cache server with a managed caching service.

**Load Balancing**

Move traffic distribution from self-managed infrastructure to a cloud load balancing service.

**Monitoring**

Replace manually maintained monitoring infrastructure with managed monitoring and logging services.

# 🗁 Replatform Migration Lifecycle

A typical replatforming project follows these stages:

```mermaid
flowchart TD
    A[Discover Existing Workload] --> B[Assess Compatibility]
    B --> C[Identify Optimization Opportunities]
    C --> D[Select Managed Services]
    D --> E[Design Target Platform]
    E --> F[Prepare Cloud Environment]
    F --> G[Migrate Application and Data]
    G --> H[Configure Platform Integrations]
    H --> I[Functional and Performance Testing]
    I --> J{Acceptance Criteria Met?}
    J -->|No| K[Resolve Issues]
    K --> G
    J -->|Yes| L[Production Cutover]
    L --> M[Monitor and Optimize]
```

# 🗁 Platform Assessment

Before choosing cloud services, assess the current application platform.

Important assessment areas include:

* Operating system.
* Application runtime.
* Web server.
* Database engine.
* Database version.
* File storage.
* Cache infrastructure.
* Network dependencies.
* Authentication.
* Background processing.
* Scheduled tasks.
* Monitoring and logging.
* Backup and recovery.

Identify which components can move unchanged and which require platform adjustments.

# 🗁 Managed Database Migration

Moving a self-managed database to a managed database service is one of the most common replatforming scenarios.

For example:

```mermaid
flowchart LR
    A[Existing Application] --> B[Self-Managed PostgreSQL]
    B --> C[Database Migration]
    C --> D[Managed PostgreSQL Service]
    A --> E[Application Configuration Update]
    E --> D
```

Database migration planning should include:

* Database engine compatibility.
* Supported versions.
* Schema compatibility.
* Extensions and plugins.
* Stored procedures.
* Triggers.
* Database users and permissions.
* Character encoding.
* Collation.
* Indexes.
* Replication requirements.
* Backup and recovery.
* Performance characteristics.

A managed database may provide automated backups, patching, monitoring, and high availability, but it can also impose restrictions on operating system access and database administration features.

# 🗁 Database Migration Methods

Common database migration methods include:

**Backup and Restore**

1. Create a database backup.
2. Transfer the backup to the destination.
3. Restore the database.
4. Validate schema and data.
5. Update application connectivity.

This approach is useful when a maintenance window is acceptable.

**Logical Replication**

Database changes are replicated at a logical level from the source to the destination.

It can support reduced-downtime migration when the source and target database engines and versions support the required replication capabilities.

**Change Data Capture**

Change Data Capture (CDC) captures database changes and applies them to the destination.

A typical process includes:

1. Perform an initial data load.
2. Capture subsequent source changes.
3. Apply changes to the destination.
4. Monitor replication lag.
5. Stop source writes during final synchronization.
6. Validate destination consistency.
7. Redirect application connections.

The exact method depends on database engine compatibility, data volume, transaction requirements, and downtime objectives.

# 🗁 Application Platform Migration

An application may be moved from self-managed infrastructure to a managed platform.

Examples include:

| Existing Platform | Potential Cloud Target |
|---|---|
| Manually managed web server | Managed application hosting |
| Self-managed container host | Managed container service |
| Local file server | Cloud file storage |
| Local object storage | Cloud object storage |
| Self-managed cache | Managed caching service |
| Self-managed monitoring | Managed monitoring platform |

Before selecting a target service, verify runtime support, deployment requirements, network connectivity, scaling behavior, and operational limitations.

# 🗁 Storage Replatforming

Storage replatforming changes how an application stores and retrieves files or persistent data.

For example, an application may move uploaded documents from a local server directory to cloud object storage.

Important considerations include:

* Object naming.
* Access permissions.
* Encryption.
* Lifecycle policies.
* Data retention.
* Versioning.
* Backup.
* Application integration.
* Data transfer.
* Retrieval performance.

Applications that rely on local file system paths may require configuration changes or code adjustments to use object storage APIs.

# 🗁 Caching Replatforming

Caching can improve application response time and reduce database load.

A self-managed cache can be replaced with a managed caching service.

Important considerations include:

* Cache engine compatibility.
* Connection configuration.
* Authentication.
* Network access.
* Eviction policies.
* Persistence requirements.
* High availability.
* Cache invalidation.
* Monitoring.

A cache should generally be treated as a performance optimization rather than the authoritative storage location for important business data.

# 🗁 Networking and Connectivity

Platform changes can introduce new network requirements.

For example, moving a database to a managed service may require:

* Private network connectivity.
* Database security rules.
* Updated connection strings.
* DNS changes.
* TLS configuration.
* Firewall updates.
* Connection pooling.
* Network monitoring.

The application should communicate with managed services through approved network paths and identities.

# 🗁 Configuration and Secrets Management

Replatforming often changes service endpoints, credentials, and connection settings.

Configuration values may include:

* Database hostname.
* Database port.
* Database name.
* Storage endpoint.
* Cache endpoint.
* API endpoints.
* Authentication settings.
* TLS configuration.

Secrets should be stored in a secure secrets management service rather than embedded in application code or deployment files.

Example environment configuration:

```env
APP_ENV=production
DATABASE_HOST=db.example.internal
DATABASE_PORT=5432
DATABASE_NAME=application
CACHE_HOST=cache.example.internal
```

This example contains non-sensitive configuration values. Database passwords and access tokens should be supplied through a secure secret-management mechanism.

# 🗁 Application Compatibility Testing

A replatformed application must be tested against the target services.

Important checks include:

**Runtime Compatibility**

* Supported runtime version.
* Required libraries.
* Operating system dependencies.
* Application startup behavior.

**Database Compatibility**

* SQL syntax.
* Data types.
* Extensions.
* Stored procedures.
* Transaction behavior.
* Connection limits.

**Storage Compatibility**

* File access.
* Object permissions.
* Upload and download behavior.
* Data consistency.

**Integration Compatibility**

* API connectivity.
* Authentication.
* Message processing.
* Background jobs.
* External services.

# 🗁 Performance Testing

Managed services may have different performance characteristics from the original infrastructure.

Measure:

* Application response time.
* Database query latency.
* Connection establishment time.
* Storage throughput.
* Cache hit ratio.
* Network latency.
* Concurrent request handling.
* CPU and memory consumption.

Compare destination performance against established source baselines.

Performance testing should include normal workload conditions and expected peak demand.

# 🗁 Security Considerations

Replatforming introduces new service boundaries and permissions.

Important controls include:

* Dedicated service identities.
* Least-privilege permissions.
* Encryption in transit.
* Encryption at rest.
* Private endpoints where appropriate.
* Database access restrictions.
* Secrets management.
* Audit logging.
* Security monitoring.
* Backup protection.

Managed services reduce some infrastructure administration tasks, but they do not remove the need for application security and access governance.

# 🗁 Replatforming with Terraform

Infrastructure as Code can provision managed services and supporting infrastructure consistently.

Example Terraform configuration for an AWS managed PostgreSQL database:

```hcl
provider "aws" {
  region = "ap-southeast-1"
}

resource "aws_db_instance" "application" {
  identifier             = "application-database"
  engine                 = "postgres"
  instance_class         = "db.t3.micro"
  allocated_storage      = 20
  username               = "appadmin"
  manage_master_user_password = true
  skip_final_snapshot    = false
  publicly_accessible    = false

  tags = {
    Name        = "application-database"
    Environment = "production"
    Migration   = "replatform"
  }
}
```

This is an illustrative starting point, not a complete production database design. A real deployment must define approved networking, subnet groups, security groups, storage encryption, backup retention, maintenance settings, availability requirements, and appropriate instance sizing. The example uses provider-managed master credentials.

# 🗁 Cutover Planning

Cutover transfers application operations to the replatformed environment.

A typical sequence is:

1. Obtain migration approval.
2. Notify stakeholders.
3. Confirm target service readiness.
4. Complete initial data migration.
5. Enable and monitor incremental replication if used.
6. Restrict source writes.
7. Perform final synchronization.
8. Update application configuration.
9. Start or deploy the destination application.
10. Validate business functionality.
11. Redirect production traffic.
12. Monitor the destination environment.

Cutover should include clear acceptance criteria and a defined decision point for rollback.

# 🗁 Rollback Planning

Rollback restores service to the original platform if the destination fails validation or operational requirements.

Important considerations include:

* Source platform availability.
* Database write ownership.
* Data replication direction.
* Configuration restoration.
* Connection string changes.
* DNS and traffic restoration.
* Data reconciliation.
* Backup availability.
* Business approval.

Database changes made after cutover can complicate rollback. A rollback strategy must explain how new transactions will be preserved or reconciled.

# 🗁 Replatform Migration Benefits

**Reduced Operational Overhead**

Managed services can reduce routine infrastructure administration.

**Improved Reliability**

Managed platforms may provide built-in backup, monitoring, and high availability capabilities.

**Better Scalability**

Some cloud services offer configurable or automatic scaling.

**Faster Migration Than Refactoring**

Targeted platform changes generally require less development effort than redesigning the entire application.

**Improved Maintainability**

Standardized managed services can simplify infrastructure management.

**Cloud Integration**

Applications can use cloud-native identity, storage, monitoring, and security services.

# 🗁 Replatform Migration Limitations

**Compatibility Constraints**

Not every existing application feature is supported by managed services.

**Service Limitations**

Managed platforms may restrict low-level operating system or database administration.

**Configuration Changes**

Applications may need adjustments to connect to new endpoints and services.

**Vendor Dependency**

Adopting provider-specific managed services can increase dependency on that cloud platform.

**Unexpected Costs**

Managed services may have higher direct service charges or additional network and storage costs.

**Performance Differences**

The destination platform may behave differently from the source environment.

# 🗁 Common Replatforming Problems

| Problem | Possible Cause | Resolution |
|---|---|---|
| Database migration failure | Unsupported extensions or data types | Complete compatibility assessment |
| Application connection failure | Incorrect connection string or firewall rules | Verify endpoint and network access |
| Slow database queries | Different execution plans or resource sizing | Benchmark and optimize queries |
| Storage access errors | Incorrect permissions or API integration | Review identity and storage policies |
| Cache connection failure | Incompatible configuration or authentication | Validate cache settings |
| Runtime startup failure | Unsupported runtime or missing dependencies | Verify platform compatibility |
| Replication lag | Insufficient throughput or workload pressure | Monitor and optimize replication |
| Increased operating costs | Uncontrolled managed service consumption | Review sizing and usage |

# 🗁 Practical Lab: Replatform a Database

Scenario:

An organization operates a web application with a self-managed PostgreSQL database. It wants to move the database to a managed PostgreSQL service while keeping the application architecture mostly unchanged.

Tasks:

1. Identify the current PostgreSQL version.
2. Inventory extensions and database objects.
3. Assess target database compatibility.
4. Estimate database storage requirements.
5. Identify application connection dependencies.
6. Select backup and restore or replication.
7. Prepare the managed database environment.
8. Configure secure network connectivity.
9. Migrate the database.
10. Validate records, indexes, and constraints.
11. Update application configuration.
12. Test application functionality.
13. Prepare production cutover.
14. Document rollback procedures.

Expected outcome:

A working replatform migration plan for a PostgreSQL-backed application.

# 🗁 Practical Lab: Replatform Application Storage

Scenario:

A web application stores uploaded documents on a local file server. The organization wants to move the documents to cloud object storage.

Tasks:

1. Inventory existing files.
2. Identify file naming and directory conventions.
3. Record file sizes and metadata.
4. Select a cloud object storage service.
5. Configure storage permissions.
6. Enable encryption.
7. Transfer existing files.
8. Validate object counts and checksums.
9. Update application storage configuration.
10. Test upload and download operations.
11. Configure backup or versioning requirements.
12. Monitor storage usage.

Expected outcome:

An application that stores and retrieves documents through cloud object storage with minimal changes to its core business functionality.

# 🗁 Best Practices

* Assess application compatibility before selecting managed services.
* Replatform only components that provide meaningful benefits.
* Preserve core application functionality where possible.
* Evaluate managed database limitations.
* Test database extensions and application integrations.
* Plan secure connectivity between application and managed services.
* Store secrets in a dedicated secrets management system.
* Validate data consistency before cutover.
* Benchmark application performance.
* Review managed service costs.
* Define rollback procedures.
* Automate target infrastructure provisioning.
* Monitor service health after migration.
* Document platform configuration changes.
* Consider future modernization opportunities without expanding migration scope unnecessarily.

# 🗁 Knowledge Check

1. What is replatform migration?
2. Why is replatforming sometimes called lift, tinker, and shift?
3. How does replatforming differ from rehosting?
4. What is an example of database replatforming?
5. Why should database compatibility be assessed before migration?
6. What is Change Data Capture?
7. Why might an application need configuration changes after replatforming?
8. What are the benefits of managed cloud services?
9. What limitations can managed database services introduce?
10. Why is connection pooling important for database-backed applications?
11. What should be tested after moving files to object storage?
12. Why should application performance be benchmarked?
13. What makes rollback more complicated after a database cutover?
14. How can Infrastructure as Code improve replatforming?
15. When is replatforming preferable to full application refactoring?

# 🗁 Summary

Replatform migration moves workloads to cloud environments while making selected platform optimizations.

It allows organizations to adopt managed databases, object storage, caching, application hosting, and other cloud services without completely redesigning existing applications.

Successful replatforming requires compatibility assessment, platform selection, data migration, secure connectivity, application configuration, testing, controlled cutover, and rollback preparation.

It provides a practical middle ground between simple infrastructure relocation and extensive application modernization.

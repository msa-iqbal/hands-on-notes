# Cloud Migration Assessment

Cloud migration assessment is the process of evaluating an organization's existing IT environment to determine which workloads, applications, databases, and infrastructure components should move to the cloud, how they should be migrated, and what preparation is required.

It is one of the most important stages of a cloud migration project. Decisions made during assessment influence migration cost, technical complexity, security, performance, downtime, and long-term operational success.

A proper assessment provides a clear understanding of the current environment and establishes a reliable foundation for migration planning.

### 🖆 Learning Objectives

By the end of this document, you should be able to:

* Explain the purpose of cloud migration assessment.
* Inventory existing infrastructure and workloads.
* Assess application and infrastructure dependencies.
* Evaluate cloud readiness and compatibility.
* Identify migration risks and constraints.
* Analyze security, compliance, and governance requirements.
* Estimate migration costs and business benefits.
* Prioritize workloads for migration.
* Select appropriate migration strategies.
* Produce a migration assessment report.

# 🗁 Cloud Migration Assessment Fundamentals

### 🖆 What Is Cloud Migration Assessment?

Cloud migration assessment is a structured evaluation of an organization's existing technology environment before migrating workloads to a cloud platform.

It examines:

* Physical and virtual servers.
* Applications and services.
* Databases.
* Storage systems.
* Network infrastructure.
* Identity and access management.
* Security controls.
* Operational processes.
* Licensing and software dependencies.
* Business requirements.

The assessment identifies what can be migrated, what requires modification, what should remain on-premises, and what should be retired.

### 🖆 Assessment Objectives

The primary objectives include:

| Objective | Description |
|---|---|
| Discover workloads | Identify infrastructure and applications |
| Understand dependencies | Determine communication and service relationships |
| Evaluate readiness | Identify technical migration requirements |
| Estimate costs | Calculate expected cloud and migration expenses |
| Identify risks | Detect security, availability, and compatibility issues |
| Define priorities | Select workloads for migration waves |
| Choose strategies | Determine the appropriate migration approach |
| Establish requirements | Define performance, security, and compliance needs |

### 🖆 Assessment Lifecycle

```mermaid
flowchart TD
    START[Start Assessment]
    DISCOVER[Infrastructure Discovery]
    INVENTORY[Workload Inventory]
    DEPENDENCY[Dependency Mapping]
    READINESS[Cloud Readiness Assessment]
    SECURITY[Security and Compliance Review]
    COST[Cost and Business Analysis]
    RISK[Risk Assessment]
    PRIORITY[Workload Prioritization]
    REPORT[Assessment Report]

    START --> DISCOVER
    DISCOVER --> INVENTORY
    INVENTORY --> DEPENDENCY
    DEPENDENCY --> READINESS
    READINESS --> SECURITY
    SECURITY --> COST
    COST --> RISK
    RISK --> PRIORITY
    PRIORITY --> REPORT
```

### 🖆 Assessment Stakeholders

A cloud migration assessment requires input from different organizational roles.

| Stakeholder | Responsibility |
|---|---|
| Business owner | Defines business objectives and priorities |
| IT manager | Coordinates infrastructure assessment |
| System administrator | Provides server and operating system details |
| Network engineer | Evaluates connectivity and network dependencies |
| Database administrator | Assesses databases and data requirements |
| Application developer | Evaluates application compatibility |
| Security engineer | Reviews security controls and risks |
| Finance team | Evaluates costs and financial benefits |
| Compliance team | Identifies regulatory obligations |
| Cloud architect | Designs and evaluates target architecture |

# 🗁 Infrastructure Discovery

### 🖆 Infrastructure Inventory

The first technical activity is discovering existing infrastructure.

Collect information about:

* Physical servers.
* Virtual machines.
* Hypervisors.
* Operating systems.
* CPU and memory.
* Storage capacity.
* Network interfaces.
* IP addresses.
* Installed software.
* Running services.
* Server utilization.

An infrastructure inventory helps determine the size and characteristics of the environment.

### 🖆 Server Inventory

Example server inventory:

| Server | Operating System | CPU | RAM | Storage | Role |
|---|---|---:|---:|---:|---|
| WEB-01 | Ubuntu Server | 4 vCPU | 8 GB | 100 GB | Web server |
| APP-01 | Ubuntu Server | 8 vCPU | 16 GB | 200 GB | Application server |
| DB-01 | Windows Server | 8 vCPU | 32 GB | 1 TB | Database server |
| FILE-01 | Windows Server | 4 vCPU | 16 GB | 2 TB | File server |

These values are illustrative. Actual inventory should be collected from the organization's environment.

### 🖆 Operating System Assessment

Evaluate:

* Operating system version.
* Support lifecycle.
* Security patch level.
* Architecture.
* Kernel requirements.
* Installed packages.
* System services.
* Hardware dependencies.
* Licensing requirements.

Unsupported operating systems may require upgrades or replacement before migration.

### 🖆 Resource Utilization Assessment

Do not select cloud instance sizes using only the current server specifications.

Collect historical utilization data.

Important metrics include:

* Average CPU utilization.
* Peak CPU utilization.
* Memory consumption.
* Disk utilization.
* Disk IOPS.
* Storage throughput.
* Network throughput.
* Network latency.

Example:

| Metric | Average | Peak |
|---|---:|---:|
| CPU | 28% | 82% |
| Memory | 62% | 91% |
| Disk IOPS | 450 | 1,800 |
| Network throughput | 80 Mbps | 450 Mbps |

Historical metrics help identify appropriate cloud resource sizes and avoid unnecessary overprovisioning.

### 🖆 Infrastructure Discovery Architecture

```mermaid
flowchart TD
    ENV[Existing IT Environment]
    SERVERS[Physical and Virtual Servers]
    NETWORK[Network Infrastructure]
    STORAGE[Storage Systems]
    APPS[Applications]
    DATABASES[Databases]

    DISCOVERY[Discovery Process]
    INVENTORY[Centralized Inventory]
    ANALYSIS[Infrastructure Analysis]

    ENV --> SERVERS
    ENV --> NETWORK
    ENV --> STORAGE
    ENV --> APPS
    ENV --> DATABASES

    SERVERS --> DISCOVERY
    NETWORK --> DISCOVERY
    STORAGE --> DISCOVERY
    APPS --> DISCOVERY
    DATABASES --> DISCOVERY

    DISCOVERY --> INVENTORY
    INVENTORY --> ANALYSIS
```

# 🗁 Application Discovery and Assessment

### 🖆 Application Inventory

Create a complete list of applications running in the organization.

Collect:

* Application name.
* Business purpose.
* Business owner.
* Technical owner.
* Programming language.
* Framework.
* Runtime version.
* Deployment model.
* Database dependencies.
* External integrations.
* Availability requirements.
* Criticality.

### 🖆 Application Criticality

Applications should be classified according to business importance.

| Criticality | Description | Example |
|---|---|---|
| Critical | Business operations stop if unavailable | Payment processing |
| High | Major business functions are affected | ERP system |
| Medium | Work can continue with limitations | Internal reporting |
| Low | Limited operational impact | Development tools |

Critical applications generally require more detailed testing, cutover planning, and recovery preparation.

### 🖆 Application Compatibility

Evaluate whether an application can operate in the target cloud environment.

Consider:

* Supported operating systems.
* Programming language versions.
* Framework compatibility.
* Native libraries.
* Database drivers.
* Hardware dependencies.
* Licensing restrictions.
* Network requirements.
* File system dependencies.

### 🖆 Application Architecture Assessment

Identify the architecture of each application.

Common architectures include:

* Monolithic applications.
* Three-tier applications.
* Service-oriented architectures.
* Microservices.
* Event-driven applications.
* Serverless applications.

Architecture influences migration complexity and modernization opportunities.

### 🖆 Application Dependency Mapping

Identify relationships between applications and supporting services.

Example:

```mermaid
flowchart TD
    USER[Users]
    WEB[Web Application]
    API[Backend API]
    AUTH[Authentication Service]
    DB[(Database)]
    CACHE[(Redis Cache)]
    PAYMENT[Payment Gateway]
    EMAIL[Email Service]

    USER --> WEB
    WEB --> API
    API --> AUTH
    API --> DB
    API --> CACHE
    API --> PAYMENT
    API --> EMAIL
```

Applications with many dependencies may require coordinated migration.

# 🗁 Database and Data Assessment

### 🖆 Database Inventory

Collect information about:

* Database engine.
* Database version.
* Database size.
* Number of databases.
* Number of tables.
* Storage requirements.
* Transaction volume.
* Connection count.
* Backup frequency.
* Replication configuration.
* High-availability architecture.

### 🖆 Database Compatibility

Evaluate whether the current database can migrate to the target cloud database service.

Check:

* Supported database versions.
* SQL compatibility.
* Stored procedures.
* Functions.
* Triggers.
* Extensions.
* Collations.
* Character encoding.
* Transaction behavior.
* Replication features.

### 🖆 Data Volume Assessment

Measure the total amount of data that must be migrated.

Example:

| Data Source | Size | Migration Method |
|---|---:|---|
| Customer database | 500 GB | Database migration |
| Application files | 2 TB | Object storage transfer |
| Document archive | 5 TB | Bulk storage transfer |
| Backup repository | 10 TB | Archive migration |

### 🖆 Data Classification

Classify data based on sensitivity and business requirements.

Typical classifications:

* Public.
* Internal.
* Confidential.
* Restricted.
* Personal information.
* Financial information.
* Regulated information.

Classification influences encryption, access control, data residency, and retention requirements.

### 🖆 Data Migration Readiness

Assess:

* Data quality.
* Database compatibility.
* Data transfer bandwidth.
* Downtime tolerance.
* Replication requirements.
* Data consistency.
* Backup availability.
* Recovery procedures.

# 🗁 Network Assessment

### 🖆 Network Infrastructure Inventory

Document:

* IP address ranges.
* Subnets.
* VLANs.
* Routing tables.
* Firewalls.
* VPN connections.
* DNS servers.
* Load balancers.
* Proxies.
* Internet connectivity.
* Network appliances.

### 🖆 Network Dependency Analysis

Identify communication between workloads.

For each connection, document:

| Source | Destination | Protocol | Port | Purpose |
|---|---|---|---:|---|
| Web server | Application server | TCP | 8080 | Backend communication |
| Application server | Database | TCP | 5432 | PostgreSQL |
| Application server | Redis | TCP | 6379 | Caching |
| Application server | SMTP server | TCP | 587 | Email delivery |
| Users | Web server | HTTPS | 443 | Web access |

The values above are examples. Actual ports and protocols depend on application configuration.

### 🖆 Network Connectivity Requirements

Determine whether the cloud environment needs:

* Site-to-site VPN.
* Dedicated connectivity.
* Public internet access.
* Private subnets.
* Private service endpoints.
* Cross-region connectivity.
* Hybrid DNS.
* Centralized routing.

### 🖆 Network Assessment Architecture

```mermaid
flowchart TD
    ONPREM[On-Premises Network]
    VPN[VPN or Dedicated Connection]
    CLOUD[Cloud Network]
    PUBLIC[Public Subnet]
    PRIVATE[Private Subnet]
    DB[Database Subnet]

    ONPREM --> VPN
    VPN --> CLOUD
    CLOUD --> PUBLIC
    CLOUD --> PRIVATE
    PRIVATE --> DB
```

### 🖆 Bandwidth Assessment

Estimate the network capacity required for migration.

Consider:

* Total data volume.
* Migration window.
* Effective throughput.
* Existing network utilization.
* Latency.
* Transfer protocol overhead.
* Concurrent application traffic.

For a basic estimate:

\[
T = \frac{D \times 8}{B}
\]

Where:

* \(T\) is transfer time in seconds.
* \(D\) is data size in bytes.
* \(B\) is bandwidth in bits per second.

Use effective bandwidth rather than assuming the full theoretical link capacity.

# 🗁 Cloud Readiness Assessment

### 🖆 What Is Cloud Readiness?

Cloud readiness measures how prepared an organization's workloads, infrastructure, processes, and teams are for cloud adoption.

It identifies technical and organizational gaps that must be addressed before migration.

### 🖆 Technical Readiness

Evaluate:

* Application compatibility.
* Operating system support.
* Database compatibility.
* Network connectivity.
* Storage requirements.
* Identity integration.
* Security controls.
* Automation capability.
* Monitoring capability.

### 🖆 Operational Readiness

Evaluate whether the organization can operate and maintain workloads in the cloud.

Consider:

* Cloud administration skills.
* Incident management.
* Monitoring and alerting.
* Backup and recovery.
* Change management.
* Configuration management.
* Cost management.
* Security operations.
* Support responsibilities.

### 🖆 Organizational Readiness

Assess:

* Executive sponsorship.
* Migration ownership.
* Team availability.
* Budget approval.
* Training requirements.
* Governance structure.
* Change management.
* Communication processes.

### 🖆 Cloud Readiness Scorecard

A simple readiness scorecard can help identify gaps.

| Assessment Area | Score | Interpretation |
|---|---:|---|
| Application compatibility | 4/5 | Mostly compatible |
| Infrastructure readiness | 3/5 | Some preparation required |
| Network readiness | 4/5 | Suitable with minor changes |
| Security readiness | 3/5 | Additional controls required |
| Operational readiness | 2/5 | Training needed |
| Governance readiness | 3/5 | Policies need improvement |

The scoring system should be defined consistently across the organization. A numerical score is an assessment aid, not proof of migration readiness.

# 🗁 Security and Compliance Assessment

### 🖆 Security Baseline Assessment

Review existing security controls.

Include:

* Identity and access management.
* Privileged access.
* Authentication.
* Authorization.
* Network segmentation.
* Firewall rules.
* Endpoint protection.
* Vulnerability management.
* Encryption.
* Security logging.
* Incident response.

### 🖆 Identity Assessment

Identify:

* User accounts.
* Groups.
* Service accounts.
* Privileged accounts.
* Application identities.
* Federation requirements.
* Authentication providers.

Determine how existing identities will integrate with the cloud identity platform.

### 🖆 Compliance Assessment

Identify relevant legal, regulatory, contractual, and industry requirements.

Depending on the organization, these may include:

* GDPR.
* PCI DSS.
* ISO/IEC 27001.
* HIPAA.
* Local data protection requirements.
* Financial-sector regulations.
* Organizational retention policies.

Do not assume that moving a workload to a cloud provider automatically makes it compliant.

### 🖆 Data Residency

Determine where data is allowed to be stored and processed.

Evaluate:

* Geographic location.
* Provider region availability.
* Backup locations.
* Replication locations.
* Cross-border data transfer.
* Disaster recovery locations.

### 🖆 Security Gap Analysis

Document differences between current and target security controls.

| Security Area | Current State | Required Action |
|---|---|---|
| Identity | Local accounts | Integrate cloud identity |
| Encryption | Partial encryption | Enforce encryption |
| Logging | Local logs | Centralize security logs |
| Network | Flat network | Introduce segmentation |
| Secrets | Configuration files | Use secret management |
| Backup | Local backups | Configure protected cloud backups |

# 🗁 Business and Financial Assessment

### 🖆 Business Objectives

Understand why the organization wants to migrate.

Common objectives include:

* Reducing infrastructure maintenance.
* Improving scalability.
* Increasing availability.
* Supporting business growth.
* Modernizing applications.
* Improving disaster recovery.
* Expanding geographic reach.
* Reducing data center dependency.
* Accelerating software delivery.

### 🖆 Business Impact Analysis

Determine how workload availability affects business operations.

Evaluate:

* Revenue impact.
* Customer impact.
* Operational disruption.
* Legal obligations.
* Recovery requirements.
* Maximum acceptable downtime.
* Business continuity requirements.

### 🖆 Recovery Objectives

Two important recovery metrics are:

**Recovery Time Objective (RTO)**

The maximum acceptable time required to restore a service after disruption.

**Recovery Point Objective (RPO)**

The maximum acceptable amount of data loss measured in time.

Example:

| Application | RTO | RPO |
|---|---:|---:|
| Payment system | 30 minutes | 5 minutes |
| ERP | 2 hours | 15 minutes |
| Reporting system | 8 hours | 4 hours |
| Development environment | 24 hours | 24 hours |

These are illustrative requirements. Actual objectives must be established through business impact analysis.

### 🖆 Total Cost of Ownership

Compare the current infrastructure cost with the expected cloud cost.

On-premises costs may include:

* Server hardware.
* Storage hardware.
* Network equipment.
* Data center space.
* Electricity.
* Cooling.
* Software licensing.
* Maintenance.
* IT personnel.

Cloud costs may include:

* Compute.
* Storage.
* Network transfer.
* Managed databases.
* Load balancing.
* Backup.
* Monitoring.
* Security services.
* Support plans.
* Migration services.

### 🖆 Cloud Cost Assessment

Estimate costs using:

* Workload utilization.
* Expected resource sizes.
* Storage growth.
* Network traffic.
* Availability architecture.
* Backup retention.
* Regional pricing.
* Licensing.
* Support requirements.

Include both recurring operating expenses and one-time migration expenses.

# 🗁 Migration Risk Assessment

### 🖆 Risk Identification

Identify risks before migration.

Common risks include:

* Application incompatibility.
* Data loss.
* Data corruption.
* Unexpected downtime.
* Network connectivity failure.
* Security misconfiguration.
* Performance degradation.
* Cost overruns.
* Licensing issues.
* Vendor dependency.
* Insufficient technical skills.

### 🖆 Risk Analysis

Evaluate each risk according to:

* Probability.
* Business impact.
* Technical impact.
* Detectability.
* Mitigation effort.

A simple risk register:

| Risk | Probability | Impact | Mitigation |
|---|---|---|---|
| Application incompatibility | Medium | High | Perform compatibility testing |
| Data corruption | Low | Critical | Use checksums and backups |
| Network outage | Medium | High | Prepare redundant connectivity |
| Cost overrun | Medium | Medium | Apply budgets and monitoring |
| Access misconfiguration | Medium | High | Validate IAM and security policies |

### 🖆 Risk Assessment Matrix

```mermaid
flowchart TD
    RISK[Identified Risk]
    PROB[Assess Probability]
    IMPACT[Assess Business Impact]
    SCORE[Determine Risk Level]
    ACTION[Define Mitigation]
    OWNER[Assign Risk Owner]
    REVIEW[Review Residual Risk]

    RISK --> PROB
    PROB --> IMPACT
    IMPACT --> SCORE
    SCORE --> ACTION
    ACTION --> OWNER
    OWNER --> REVIEW
```

### 🖆 Risk Treatment

Risk treatment options include:

* Avoid: Change the approach to eliminate the risk.
* Mitigate: Reduce probability or impact.
* Transfer: Allocate part of the risk through contracts or insurance.
* Accept: Formally accept the remaining risk.

Document risk owners, mitigation actions, deadlines, and residual risk.

# 🗁 Migration Strategy Assessment

### 🖆 The Six Rs

The six common migration strategies help determine what should happen to each workload.

| Strategy | Meaning | Typical Decision |
|---|---|---|
| Rehost | Move with minimal changes | Fast infrastructure migration |
| Replatform | Make limited platform changes | Adopt managed services |
| Refactor | Redesign application architecture | Cloud-native modernization |
| Repurchase | Replace with a commercial product | Adopt SaaS |
| Retain | Keep in the existing environment | Defer migration |
| Retire | Remove unused workloads | Reduce unnecessary systems |

### 🖆 Strategy Selection Criteria

Consider:

* Business value.
* Technical compatibility.
* Application complexity.
* Modernization opportunities.
* Migration budget.
* Time constraints.
* Downtime tolerance.
* Security requirements.
* Operational capability.

### 🖆 Strategy Decision Workflow

```mermaid
flowchart TD
    START[Assess Workload]
    USED{Still Required?}
    RETIRE[Retire]
    READY{Cloud Compatible?}
    REHOST[Rehost]
    MANAGED{Managed Platform Suitable?}
    REPLATFORM[Replatform]
    MODERNIZE{Modernization Justified?}
    REFACTOR[Refactor]
    REPLACE[Repurchase]
    RETAIN[Retain]

    START --> USED
    USED -->|No| RETIRE
    USED -->|Yes| READY
    READY -->|Yes| REHOST
    READY -->|No| MANAGED
    MANAGED -->|Yes| REPLATFORM
    MANAGED -->|No| MODERNIZE
    MODERNIZE -->|Yes| REFACTOR
    MODERNIZE -->|No| REPLACE
    START --> RETAIN
```

# 🗁 Workload Prioritization

### 🖆 Why Prioritization Matters

Not every workload should be migrated at the same time.

Prioritization helps determine which workloads should migrate first based on business value, technical complexity, risk, and dependencies.

### 🖆 Prioritization Factors

Evaluate:

* Business criticality.
* Technical complexity.
* Migration effort.
* Application dependencies.
* Data sensitivity.
* Downtime tolerance.
* Cloud readiness.
* Cost impact.
* Business urgency.

### 🖆 Workload Priority Matrix

| Workload | Business Value | Complexity | Suggested Priority |
|---|---|---|---|
| Development server | Medium | Low | High |
| Internal reporting | Medium | Low | High |
| Public website | High | Medium | Medium |
| ERP platform | High | High | Medium |
| Payment system | Critical | High | Carefully scheduled |

The suggested priorities are illustrative. Dependencies and business constraints may change the migration order.

### 🖆 Migration Wave Planning

Group workloads into migration waves.

```mermaid
flowchart TD
    ASSESS[Assessment]
    PILOT[Wave 1: Pilot Workloads]
    WAVE2[Wave 2: Low-Risk Applications]
    WAVE3[Wave 3: Business Applications]
    WAVE4[Wave 4: Critical Systems]
    VALIDATE[Final Validation]

    ASSESS --> PILOT
    PILOT --> WAVE2
    WAVE2 --> WAVE3
    WAVE3 --> WAVE4
    WAVE4 --> VALIDATE
```

A pilot wave helps validate cloud architecture, operational procedures, security controls, and migration tooling before more critical workloads move.

# 🗁 Assessment Tools

### 🖆 Infrastructure Discovery Tools

Examples include:

* AWS Application Discovery Service.
* Azure Migrate.
* Google Cloud Migration Center.
* VMware Aria Operations.
* Configuration Management Databases.
* Infrastructure monitoring platforms.

### 🖆 Application Discovery Tools

Application discovery may use:

* Application Performance Monitoring.
* Distributed tracing.
* Network flow analysis.
* Dependency mapping tools.
* Software composition analysis.
* Source code analysis.
* Configuration management systems.

### 🖆 Cost Assessment Tools

Cloud providers offer pricing and cost estimation tools.

Examples:

* AWS Pricing Calculator.
* Azure Pricing Calculator.
* Google Cloud Pricing Calculator.

These tools provide estimates based on supplied assumptions. Actual costs depend on usage, region, discounts, architecture, and operational behavior.

### 🖆 Assessment Data Sources

Collect information from:

* Hypervisor management systems.
* Operating system commands.
* Network monitoring platforms.
* Database monitoring.
* Application logs.
* Configuration repositories.
* Asset management systems.
* Procurement and licensing records.

# 🗁 Assessment Report

### 🖆 Purpose of the Assessment Report

The assessment report records findings and provides recommendations for the migration project.

It should be understandable to both technical teams and business stakeholders.

### 🖆 Recommended Report Structure

1. Executive summary.
2. Business objectives.
3. Current environment overview.
4. Infrastructure inventory.
5. Application inventory.
6. Database and data assessment.
7. Network assessment.
8. Dependency analysis.
9. Cloud readiness results.
10. Security and compliance assessment.
11. Financial assessment.
12. Risk register.
13. Migration strategy recommendations.
14. Workload prioritization.
15. Migration wave recommendations.
16. Outstanding decisions.
17. Assumptions and limitations.

### 🖆 Example Assessment Summary

| Category | Finding | Recommendation |
|---|---|---|
| Infrastructure | Most servers are virtualized | Evaluate cloud VM compatibility |
| Applications | Several applications use older runtimes | Upgrade unsupported runtimes |
| Database | Large PostgreSQL database | Assess managed database compatibility |
| Network | Existing VPN connectivity | Evaluate hybrid cloud connectivity |
| Security | Local account management | Integrate centralized identity |
| Backup | Limited off-site recovery | Establish cloud backup architecture |

### 🖆 Assessment Approval

Before migration planning proceeds, obtain agreement from relevant stakeholders on:

* Workload inventory.
* Business requirements.
* Technical findings.
* Security requirements.
* Migration risks.
* Recommended strategies.
* Cost estimates.
* Workload priorities.

# 🗁 Practical Labs

### 🖆 Lab: Create an Infrastructure Inventory

Create a spreadsheet containing at least five sample servers.

Include:

* Hostname.
* Operating system.
* CPU.
* RAM.
* Storage.
* IP address.
* Application role.
* Average CPU utilization.
* Peak memory utilization.
* Technical owner.

### 🖆 Lab: Application Dependency Assessment

Choose a sample web application.

Identify:

* Frontend.
* Backend.
* Database.
* Cache.
* Authentication.
* External APIs.
* File storage.
* Monitoring dependencies.

Create a Mermaid dependency diagram.

### 🖆 Lab: Cloud Readiness Scorecard

Evaluate a sample organization across:

* Infrastructure.
* Applications.
* Databases.
* Networking.
* Security.
* Governance.
* Operations.
* Skills.

Assign scores and document the gaps that need to be addressed.

### 🖆 Lab: Migration Risk Register

Create a risk register containing at least ten migration risks.

For each risk, document:

* Description.
* Probability.
* Impact.
* Risk owner.
* Mitigation.
* Contingency.
* Residual risk.

### 🖆 Lab: Migration Strategy Selection

Select five sample workloads and assign one of the six migration strategies.

Explain the technical and business reasoning behind each decision.

### 🖆 Lab: Prepare an Assessment Report

Prepare a complete assessment report for a hypothetical organization migrating from an on-premises data center to a public cloud platform.

Include all major assessment findings and recommendations.

# 🗁 Best Practices

* Begin with business objectives rather than selecting cloud services immediately.
* Maintain a complete and verified infrastructure inventory.
* Collect historical resource utilization data.
* Identify application and network dependencies.
* Evaluate database compatibility early.
* Classify sensitive and regulated data.
* Assess operational and organizational readiness.
* Include security and compliance teams from the beginning.
* Estimate both migration and recurring cloud costs.
* Document assumptions and assessment limitations.
* Maintain a risk register with assigned owners.
* Prioritize workloads based on business value and technical dependencies.
* Use a pilot migration to validate assessment findings.
* Obtain stakeholder approval before detailed migration execution.

# 🗁 Knowledge Check

### 🖆 Questions

1. What is cloud migration assessment?
2. Why is infrastructure discovery necessary?
3. Which metrics should be collected before selecting cloud compute resources?
4. What information should an application inventory contain?
5. Why is dependency mapping important?
6. What is the difference between RTO and RPO?
7. How does data classification influence cloud migration?
8. What is the purpose of a cloud readiness scorecard?
9. What factors should influence workload prioritization?
10. What should a cloud migration assessment report contain?

### 🖆 Practical Assignment

Perform a complete cloud migration assessment for an organization with:

* Ten virtual servers.
* Two database servers.
* Three web applications.
* One ERP application.
* One file server.
* Existing VPN connectivity.
* Centralized user authentication.
* Local backup infrastructure.

Your assessment must include:

* Infrastructure inventory.
* Application inventory.
* Dependency mapping.
* Database assessment.
* Network assessment.
* Resource utilization analysis.
* Cloud readiness scorecard.
* Security and compliance review.
* Cost estimation.
* Risk register.
* Six Rs strategy selection.
* Workload prioritization.
* Migration wave recommendations.
* Assessment report.

Use Mermaid diagrams for architecture, dependency maps, and assessment workflows.

# 🗁 Summary

Cloud migration assessment evaluates the organization's existing technology environment before workloads move to the cloud.

It includes infrastructure discovery, application analysis, database assessment, network evaluation, security and compliance reviews, financial analysis, and risk identification.

The results help determine cloud readiness, select migration strategies, prioritize workloads, and establish migration waves.

A comprehensive assessment reduces uncertainty and provides the technical and business foundation required for a controlled cloud migration.

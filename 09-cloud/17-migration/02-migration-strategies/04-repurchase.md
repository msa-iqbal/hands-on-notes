# Repurchasing Applications (Repurchase)

Repurchasing is a cloud migration strategy in which an organization replaces an existing application or system with a different commercial or cloud-based product.

Instead of migrating and maintaining the original application, the organization adopts a replacement solution that provides equivalent or improved business capabilities.

Repurchasing is commonly associated with **SaaS adoption** (Software as a Service), where an organization replaces internally hosted software with a subscription-based application managed by a provider.

Examples include:

* Replacing an internally hosted email platform with Microsoft 365 or Google Workspace.
* Replacing an on-premises CRM with Salesforce.
* Replacing a custom HR application with Workday.
* Replacing a self-hosted collaboration platform with a SaaS collaboration product.
* Replacing a locally managed ticketing system with a cloud-based IT service management platform.

### 🖆 Learning Objectives

By the end of this document, you should be able to:

* Explain the repurchase migration strategy.
* Identify applications suitable for replacement.
* Evaluate SaaS and commercial replacement products.
* Compare build, buy, and replace decisions.
* Understand SaaS integration and data migration.
* Evaluate vendor lock-in, licensing, and compliance.
* Plan application replacement and user adoption.
* Develop a repurchase migration checklist.

# 🗁 Understanding Repurchasing

### 🖆 Definition

Repurchasing replaces an existing application with a different product that fulfills the same or similar business requirements.

The replacement may be:

* A SaaS application.
* A managed cloud application.
* A commercial off-the-shelf product.
* A subscription-based enterprise platform.
* A cloud-hosted replacement product.

The organization generally stops maintaining the old application's codebase and infrastructure after completing the transition.

### 🖆 Repurchasing Architecture

A traditional application may require the organization to manage servers, operating systems, application updates, databases, backups, and infrastructure security.

With a SaaS replacement, much of this responsibility moves to the service provider.

```mermaid
flowchart TB
    subgraph Existing["Existing Self-Hosted Application"]
        USER1[Employees]
        APP1[Business Application]
        DB1[(Database)]
        SERVER[Application Servers]
        USER1 --> APP1
        APP1 --> DB1
        APP1 --> SERVER
    end

    subgraph Replacement["Replacement SaaS Application"]
        USER2[Employees]
        SAAS[SaaS Platform]
        PROVIDER[Provider-Managed Infrastructure]
        USER2 --> SAAS
        SAAS --> PROVIDER
    end

    Existing -. Replacement .-> Replacement
```

The provider manages the underlying platform according to its service agreement, while the customer remains responsible for areas such as user access, data governance, configuration, and appropriate use.

### 🖆 Repurchasing vs. Other Migration Strategies

| Strategy | Primary Action | Application Ownership |
|---|---|---|
| Rehost | Move the existing application | Organization |
| Replatform | Move and optimize the existing application | Organization |
| Refactor | Redesign the existing application | Organization |
| Repurchase | Replace it with another product | Usually provider |
| Retain | Keep the existing application | Organization |
| Retire | Decommission the application | No longer maintained |

# 🗁 Identifying Repurchase Candidates

### 🖆 Suitable Applications

Repurchasing is often suitable for applications that:

* Provide common business functionality.
* Require frequent maintenance and upgrades.
* Have high infrastructure management costs.
* Lack specialized business logic.
* Have commercially available alternatives.
* Need standard integrations with enterprise systems.
* Would be expensive to modernize internally.

Common candidates include:

| Application Category | Potential Replacement |
|---|---|
| Email and collaboration | Microsoft 365, Google Workspace |
| Customer relationship management | Salesforce, HubSpot |
| Human resources | Workday, BambooHR |
| IT service management | ServiceNow, Jira Service Management |
| Project management | Asana, Monday.com |
| Accounting | Cloud accounting platforms |
| Document management | SharePoint Online, Google Workspace |

The final choice must be based on actual business requirements, product capabilities, compliance, cost, and integration needs.

### 🖆 Applications That May Not Be Suitable

Repurchasing may be unsuitable when:

* The application contains unique business logic.
* No replacement product meets critical requirements.
* Regulatory requirements restrict data processing.
* The organization requires extensive customization.
* The replacement creates unacceptable vendor dependency.
* Data export and portability are inadequate.
* The existing application is deeply integrated with specialized systems.

### 🖆 Candidate Assessment

Evaluate each application using the following criteria:

| Assessment Area | Questions |
|---|---|
| Business functionality | Does a replacement meet essential requirements? |
| Technical compatibility | Can it integrate with existing systems? |
| Data portability | Can existing data be exported and imported? |
| Security | Does it support required security controls? |
| Compliance | Does it satisfy applicable regulations? |
| Availability | Does it meet business availability requirements? |
| Customization | Can it support required workflows? |
| Cost | Is its total cost acceptable? |
| Vendor stability | Is the provider reliable? |
| Exit strategy | Can the organization migrate away later? |

# 🗁 SaaS Product Evaluation

### 🖆 Functional Requirements

Create a list of business capabilities required from the replacement.

For example, an HR application may require:

* Employee records.
* Attendance management.
* Leave management.
* Payroll integration.
* Approval workflows.
* Role-based access.
* Reporting.
* Audit history.

Separate requirements into:

* Mandatory requirements.
* Important requirements.
* Optional requirements.

### 🖆 Technical Requirements

Evaluate:

* Authentication protocols.
* Single sign-on support.
* API availability.
* Integration capabilities.
* Data export formats.
* Encryption.
* Backup and recovery.
* Audit logging.
* Availability commitments.
* Administrative controls.

### 🖆 Vendor Evaluation Matrix

Use a weighted scoring model to compare potential products.

Example:

| Evaluation Criteria | Weight | Product A | Product B |
|---|---:|---:|---:|
| Functional fit | 25% | 5 | 4 |
| Security | 20% | 4 | 5 |
| Integration | 15% | 5 | 3 |
| Cost | 15% | 3 | 4 |
| Usability | 10% | 4 | 5 |
| Data portability | 10% | 4 | 3 |
| Vendor support | 5% | 4 | 4 |

Scoring can use a scale from 1 to 5.

Weighted score:

\[
\text{Weighted Score} =
\sum_{i=1}^{n} \left(\text{Weight}_i \times \text{Score}_i\right)
\]

If weights are expressed as percentages, divide the result by 100 to obtain the weighted average.

A higher score indicates a stronger match against the selected criteria. It does not replace security, legal, or architectural review.

# 🗁 Total Cost of Ownership

### 🖆 Existing Application Costs

Calculate the full cost of maintaining the current application.

Include:

* Server infrastructure.
* Storage.
* Network connectivity.
* Software licenses.
* Database licenses.
* Maintenance contracts.
* Backup systems.
* Security tools.
* IT personnel.
* Upgrade projects.
* Disaster recovery.
* Support costs.

### 🖆 Replacement Costs

Consider:

* Subscription fees.
* User licensing.
* Implementation services.
* Data migration.
* Integration development.
* Training.
* Support plans.
* Additional storage.
* API usage.
* Premium features.
* Contract termination costs.

### 🖆 Example Cost Comparison

Assume an organization has 100 employees.

Existing application:

| Cost Category | Monthly Cost |
|---|---:|
| Servers and infrastructure | $800 |
| Software maintenance | $300 |
| Backup and storage | $150 |
| Administration | $500 |
| Total | $1,750 |

Replacement SaaS application:

| Cost Category | Monthly Cost |
|---|---:|
| Subscription ($15 × 100 users) | $1,500 |
| Additional storage | $100 |
| Support plan | $100 |
| Total | $1,700 |

In this example, the estimated monthly operating cost decreases by $50.

However, implementation, migration, training, contract terms, and future subscription increases must also be considered.

### 🖆 Return on Investment

A basic ROI calculation is:

\[
ROI = \frac{\text{Benefits} - \text{Costs}}{\text{Costs}} \times 100
\]

For a meaningful comparison, calculate ROI over a defined period and include one-time implementation costs and recurring operational costs.

# 🗁 Data Migration to Replacement Applications

### 🖆 Data Discovery

Before migrating data, identify:

* Data sources.
* Database structures.
* File formats.
* Data volumes.
* Relationships.
* Data owners.
* Sensitive information.
* Retention requirements.
* Historical records.

Create a complete inventory of the information that must be transferred.

### 🖆 Data Mapping

The existing application and replacement product may use different data models.

Example:

| Existing Field | Replacement Field |
|---|---|
| `employee_id` | `employeeNumber` |
| `first_name` | `givenName` |
| `last_name` | `familyName` |
| `email_address` | `email` |
| `department_code` | `departmentId` |

Document transformations, mandatory fields, default values, and validation rules.

### 🖆 Data Migration Workflow

```mermaid
flowchart TD
    SOURCE[Existing Application]
    EXTRACT[Extract Data]
    CLEAN[Clean and Normalize]
    TRANSFORM[Transform Data]
    VALIDATE[Validate Records]
    IMPORT[Import into SaaS]
    VERIFY[Verify Imported Data]
    COMPLETE[Migration Complete]

    SOURCE --> EXTRACT
    EXTRACT --> CLEAN
    CLEAN --> TRANSFORM
    TRANSFORM --> VALIDATE
    VALIDATE --> IMPORT
    IMPORT --> VERIFY
    VERIFY --> COMPLETE
    VALIDATE -->|Errors| CLEAN
```

### 🖆 Data Quality

Check for:

* Duplicate records.
* Missing required fields.
* Invalid formats.
* Incorrect relationships.
* Inconsistent identifiers.
* Invalid dates.
* Encoding problems.
* Unsupported attachments.

Do not assume that a successful import means the migrated data is correct.

### 🖆 Reconciliation

Reconciliation compares the source and destination datasets.

Useful checks include:

* Total record counts.
* Unique identifier counts.
* Required field completeness.
* Financial totals.
* Relationship integrity.
* Attachment counts.
* Sample record comparisons.

Document discrepancies and obtain approval from data owners.

# 🗁 SaaS Integration Architecture

### 🖆 API Integration

SaaS applications commonly provide APIs for integrating with existing systems.

Example:

```mermaid
flowchart TB
    ERP[ERP System]
    API[Integration Service]
    SAAS[SaaS Application]
    IDP[Identity Provider]
    REPORT[Reporting Platform]

    ERP <--> API
    API <--> SAAS
    IDP --> SAAS
    SAAS --> API
    API --> REPORT
```

Integration methods include:

* REST APIs.
* GraphQL APIs.
* Webhooks.
* Event messaging.
* Scheduled data exchange.
* Integration platforms as a service (iPaaS).

### 🖆 Identity Integration

Centralized identity integration can simplify user administration.

Common capabilities include:

* Single sign-on.
* SAML.
* OpenID Connect.
* OAuth 2.0.
* SCIM user provisioning.
* Multi-factor authentication.
* Role mapping.

Define how employee onboarding, role changes, and account termination are reflected in the replacement product.

### 🖆 Integration Failure Handling

Integration design should account for:

* API rate limits.
* Authentication expiration.
* Network interruptions.
* Duplicate requests.
* Partial updates.
* Invalid data.
* Provider outages.

Use retries with bounded backoff, idempotency, monitoring, and dead-letter handling where appropriate.

# 🗁 Security and Compliance

### 🖆 Shared Responsibility

Moving to SaaS does not transfer every security responsibility to the provider.

| Responsibility | Provider | Customer |
|---|---|---|
| Underlying infrastructure | Usually | Review assurance |
| Platform maintenance | Usually | Review service changes |
| User account management | Shared | Yes |
| Data classification | No | Yes |
| Access permissions | Shared | Yes |
| Endpoint security | Usually no | Yes |
| Application configuration | Shared | Yes |
| Regulatory obligations | Shared | Shared |

Exact responsibilities depend on the product and contract.

### 🖆 Data Protection

Evaluate:

* Encryption in transit.
* Encryption at rest.
* Key management.
* Data residency.
* Backup retention.
* Data deletion procedures.
* Tenant isolation.
* Audit logging.
* Incident notification.

### 🖆 Compliance Review

Review applicable requirements, such as:

* Data protection regulations.
* Industry-specific compliance.
* Contractual security requirements.
* Data residency obligations.
* Records retention policies.
* Audit requirements.

Request relevant independent assurance reports and contractual documentation from the provider.

# 🗁 Vendor Lock-In and Exit Planning

### 🖆 Understanding Vendor Lock-In

Vendor lock-in occurs when moving away from a provider becomes difficult or expensive.

Common causes include:

* Proprietary data formats.
* Provider-specific APIs.
* Custom workflow configurations.
* Specialized integrations.
* Long-term contracts.
* Expensive data extraction.
* Dependency on proprietary features.

### 🖆 Reducing Vendor Dependency

Use these practices:

* Prefer documented APIs.
* Maintain exportable data formats.
* Document custom configurations.
* Keep integration logic manageable.
* Avoid unnecessary proprietary dependencies.
* Review contract termination clauses.
* Test data export procedures.

### 🖆 Exit Strategy

An exit strategy should document:

1. Data export requirements.
2. Data transformation procedures.
3. Alternative product options.
4. Integration replacement.
5. User account migration.
6. Contract termination.
7. Data deletion verification.
8. Business continuity during transition.

# 🗁 Repurchase Migration Process

### 🖆 Step 1: Identify the Existing Application

Document the application's purpose, users, integrations, data, infrastructure, operational costs, and business importance.

### 🖆 Step 2: Define Replacement Requirements

Collect requirements from business owners, technical teams, security teams, and end users.

### 🖆 Step 3: Evaluate Products

Compare vendors using functional, technical, financial, security, and compliance criteria.

### 🖆 Step 4: Run a Proof of Concept

Test the replacement with representative workflows and realistic data.

Validate integrations, performance, user experience, and administrative controls.

### 🖆 Step 5: Plan Data Migration

Define extraction, transformation, import, reconciliation, and rollback procedures.

### 🖆 Step 6: Configure the Replacement

Set up:

* User accounts.
* Roles and permissions.
* Authentication.
* Workflows.
* Integrations.
* Security policies.
* Retention settings.
* Monitoring.

### 🖆 Step 7: Migrate Users and Data

Use pilot groups before migrating the full organization.

Validate migrated records and confirm user access.

### 🖆 Step 8: Switch Business Operations

Select an appropriate cutover strategy.

Options include:

* Big-bang cutover.
* Phased migration.
* Department-by-department migration.
* Parallel operation for a controlled period.

### 🖆 Step 9: Decommission the Old Application

After successful validation:

* Disable obsolete access.
* Complete required data retention.
* Cancel unnecessary infrastructure.
* Terminate old licenses.
* Remove unused integrations.
* Archive required records.
* Update operational documentation.

# 🗁 Cutover and Rollback Planning

### 🖆 Cutover Checklist

Before switching to the replacement:

* Confirm migration completion.
* Validate critical business workflows.
* Verify user accounts and permissions.
* Confirm integrations.
* Check data reconciliation.
* Test backup and recovery arrangements.
* Notify users.
* Obtain business approval.
* Confirm vendor support availability.

### 🖆 Rollback Considerations

Rollback may be difficult after users start creating new data in the replacement application.

Define:

* The rollback decision deadline.
* The authoritative data source.
* How new records will be reconciled.
* Whether reverse synchronization is supported.
* How integrations will be switched back.
* Who approves rollback.

Do not decommission the old application until the replacement has passed the agreed stabilization and acceptance criteria.

# 🗁 User Adoption and Change Management

### 🖆 User Training

Users may need training because the replacement product can have different interfaces and workflows.

Provide:

* Role-based training.
* Quick-start documentation.
* Demonstration sessions.
* Frequently asked questions.
* Support channels.
* Administrative guidance.

### 🖆 Communication Plan

Communicate:

* Why the application is changing.
* What users should expect.
* Migration dates.
* Changes to workflows.
* Training availability.
* Support contacts.
* Where to report problems.

### 🖆 Adoption Metrics

Monitor:

* Active users.
* Login success rate.
* Feature usage.
* Support ticket volume.
* Workflow completion.
* User satisfaction.
* Training completion.

# 🗁 Practical Labs

### 🖆 Lab: Evaluate a SaaS Replacement

Select an existing business application and identify two possible replacement products.

Create a comparison matrix covering functionality, security, integrations, cost, support, and data portability.

### 🖆 Lab: Design a Data Migration

Create a sample source-to-target mapping for employee records.

Include:

* Field mapping.
* Data transformation.
* Validation rules.
* Duplicate detection.
* Reconciliation checks.

### 🖆 Lab: Design SaaS Integration

Design an integration between an ERP system and a SaaS CRM.

Use a Mermaid diagram to show:

* Systems.
* APIs.
* Authentication.
* Data flow.
* Error handling.

### 🖆 Lab: Create a Cutover Plan

Develop a phased migration plan for a department of 50 users.

Include:

* Pilot group.
* Migration schedule.
* User communication.
* Data validation.
* Go-live approval.
* Rollback criteria.

### 🖆 Lab: Build a Vendor Exit Plan

Document how the organization would move its data and integrations away from the selected SaaS provider.

# 🗁 Best Practices

* Select replacement products based on business requirements rather than popularity.
* Evaluate the complete lifecycle cost.
* Verify security and compliance before signing contracts.
* Understand the provider's shared responsibility model.
* Test integrations before production migration.
* Validate data before and after importing.
* Use pilot migrations to reduce operational risk.
* Train users before the final cutover.
* Monitor adoption and business outcomes.
* Review subscription usage regularly.
* Maintain an exit strategy.
* Decommission old systems only after successful acceptance.

# 🗁 Knowledge Check

### 🖆 Questions

1. What is the repurchase migration strategy?
2. Why is repurchasing commonly associated with SaaS?
3. What types of applications are suitable for repurchasing?
4. What is the difference between repurchasing and refactoring?
5. Why should organizations calculate total cost of ownership?
6. What is data mapping?
7. Why is identity integration important in SaaS adoption?
8. What causes vendor lock-in?
9. Why should a SaaS exit strategy be documented?
10. What should be validated before decommissioning an existing application?

### 🖆 Practical Assignment

Develop a complete repurchase migration proposal for an organization replacing its internally hosted HR application with a SaaS HR platform.

Your proposal must include:

* Existing application assessment.
* Business and technical requirements.
* Vendor evaluation matrix.
* Total cost of ownership.
* Data migration strategy.
* Identity and access integration.
* Security and compliance assessment.
* User adoption plan.
* Cutover and rollback strategy.
* Vendor exit plan.
* Success metrics.

Use Mermaid diagrams for every architecture and migration workflow.

# 🗁 Summary

Repurchasing replaces an existing application with a different commercial or cloud-based product, commonly a SaaS platform.

It can reduce infrastructure management, maintenance effort, and the need to develop standard business capabilities internally.

Successful repurchasing requires careful product evaluation, cost analysis, data migration, integration planning, security assessment, user adoption, and vendor exit planning.

The objective is not simply to replace software. It is to adopt a solution that better supports the organization's business requirements and long-term operational strategy.

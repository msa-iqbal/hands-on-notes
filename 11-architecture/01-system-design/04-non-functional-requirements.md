# Non-Functional Requirements

Non-functional requirements (NFRs) define the quality attributes, operational expectations, and constraints that determine how well a software system must perform its functions.

Functional requirements describe what a system does. Non-functional requirements describe the conditions under which those functions must operate.

For example, an e-commerce application may allow customers to place orders. Its non-functional requirements determine how quickly orders should be processed, how many concurrent users it should support, how securely customer information must be protected, and how reliably the service should remain available.

Non-functional requirements have a significant influence on system architecture, infrastructure, technology selection, database design, deployment strategies, and operational procedures.

# 🗁 Understanding Non-Functional Requirements

A non-functional requirement specifies a quality attribute or constraint that applies to a system, service, component, or operation.

Examples include:

* The API should respond within an agreed latency target.
* The application should support a specified number of concurrent users.
* The system should achieve a defined availability objective.
* Sensitive information must be encrypted.
* The application must recover within a specified recovery time.
* The system should support horizontal scaling.
* Administrative operations must be auditable.

Unlike functional requirements, non-functional requirements frequently apply across multiple features and components.

### 🖆 Functional vs Non-Functional Requirements

| Aspect | Functional Requirements | Non-Functional Requirements |
|---|---|---|
| Main question | What must the system do? | How well must it operate? |
| Focus | Features and behavior | Quality attributes and constraints |
| Examples | Login, registration, checkout | Performance, security, availability |
| Verification | Functional tests | Performance, security, reliability tests |
| Scope | Often feature-specific | Often system-wide or cross-cutting |
| Architecture impact | Defines required capabilities | Influences architectural decisions |

### 🖆 Example: User Authentication

**Functional requirements:**

* Users can log in with valid credentials.
* Users can log out.
* Users can reset forgotten passwords.
* Administrators can deactivate accounts.

**Non-functional requirements:**

* Authentication requests must meet the agreed latency target.
* Passwords must be stored using an appropriate password-hashing algorithm.
* Authentication traffic must use encrypted communication.
* Authentication failures must be logged according to the security policy.
* The authentication service must satisfy the defined availability objective.

Both categories are necessary to produce a complete authentication system.

# 🗁 Characteristics of Good Non-Functional Requirements

A useful non-functional requirement must be specific enough to guide engineering decisions and verify system behavior.

### 🖆 Measurable

Avoid subjective statements.

Vague:

"The application should be fast."

Measurable:

"At the specified workload, 95% of product-search requests should complete within 300 milliseconds."

### 🖆 Testable

A requirement must have a verification method.

Example:

"The service must support 2,000 requests per second during the defined load test without exceeding the agreed error-rate threshold."

### 🖆 Relevant

The requirement should address an actual business, user, technical, or operational need.

### 🖆 Feasible

Targets should be achievable within the available infrastructure, budget, and operational capabilities.

### 🖆 Consistent

Requirements should not contradict one another.

For example, extremely restrictive infrastructure limits may conflict with a demanding availability or performance target.

### 🖆 Traceable

Every requirement should have an identifier and a relationship to the architectural decisions, components, and tests that implement it.

### 🖆 Context-Specific

A suitable target depends on the system's purpose.

A banking transaction platform, a public information website, and a real-time multiplayer game have different performance, consistency, availability, and security priorities.

# 🗁 Categories of Non-Functional Requirements

Non-functional requirements cover multiple quality attributes and operational concerns.

### 🖆 Performance

Performance describes how efficiently the system processes requests and operations.

Important measurements include:

* Latency.
* Response time.
* Throughput.
* Requests per second.
* Transactions per second.
* Resource utilization.
* Processing time.

Example:

"The product-search API must achieve a P95 response time below 300 milliseconds under the specified workload."

### 🖆 Scalability

Scalability describes the ability of a system to accommodate increasing workload.

A scalable system should be able to handle growth in:

* Concurrent users.
* Request volume.
* Data storage.
* Transactions.
* Background jobs.
* Network traffic.

Example:

"The application must support horizontal scaling by adding application instances without requiring application-level session affinity."

### 🖆 Availability

Availability describes the proportion of time a system is accessible and operational.

A service-level availability target may be expressed as a percentage.

Example:

"The customer-facing application must achieve 99.9% monthly availability."

### 🖆 Reliability

Reliability describes the ability of a system to perform correctly over time.

Example:

"The order service must preserve committed order records during recoverable application failures."

### 🖆 Security

Security protects system resources and information from unauthorized access, modification, disclosure, and disruption.

Security requirements may include:

* Authentication.
* Authorization.
* Encryption.
* Secure communication.
* Input validation.
* Secrets management.
* Audit logging.
* Vulnerability management.

Example:

"All external API communication must use HTTPS with an approved TLS configuration."

### 🖆 Maintainability

Maintainability measures how easily a system can be understood, modified, tested, and maintained.

Example:

"Each business capability must have documented interfaces and automated tests covering its critical behavior."

### 🖆 Usability

Usability describes how effectively users can interact with the system.

Examples:

* Forms should provide understandable validation messages.
* Navigation should remain consistent.
* Important actions should be accessible.
* Interfaces should support the required accessibility standards.

### 🖆 Compatibility

Compatibility describes the ability of software to work with specified environments, systems, protocols, or devices.

Examples:

* The application must support approved modern browsers.
* The API must follow the documented HTTP interface contract.
* The system must support the organization's required operating environment.

### 🖆 Portability

Portability describes how easily software can be moved between environments.

Example:

"The application must be deployable in the approved Linux container environment."

### 🖆 Interoperability

Interoperability describes how effectively a system exchanges information and works with other systems.

Examples:

* Support standardized API formats.
* Integrate with external identity providers.
* Exchange data using documented schemas.
* Handle external service errors consistently.

### 🖆 Observability

Observability describes how effectively internal system behavior can be understood through external outputs.

Common mechanisms include:

* Logs.
* Metrics.
* Distributed traces.
* Dashboards.
* Alerts.

Example:

"All critical business operations must produce structured logs containing a correlation identifier."

### 🖆 Recoverability

Recoverability describes the ability to restore system operation and data after failures or disasters.

Example:

"The production database must support restoration to a recovery point within the defined recovery objectives."

### 🖆 Compliance

Compliance requirements describe obligations imposed by applicable laws, regulations, standards, and organizational policies.

Examples:

* Data retention.
* Privacy controls.
* Financial auditability.
* Access restrictions.
* Data residency.

# 🗁 Performance Requirements

Performance requirements should identify measurable behavior under a defined workload.

### 🖆 Latency

Latency measures the time required for an operation or request to complete or produce a response.

Common latency percentiles include:

* P50: Median latency.
* P90: 90th percentile latency.
* P95: 95th percentile latency.
* P99: 99th percentile latency.

Example:

```text
NFR-PERF-001:
95% of product-search requests must complete
within 300 milliseconds under the specified workload.
```

Percentiles reveal slow requests that averages can hide.

### 🖆 Throughput

Throughput measures how much work a system completes per unit of time.

Examples:

* 1,000 requests per second.
* 500 transactions per second.
* 10,000 messages per minute.

Example:

```text
NFR-PERF-002:
The order-processing service must sustain
500 transactions per second during the defined load test.
```

### 🖆 Resource Utilization

Resource utilization measures how much of a system resource is being consumed.

Examples:

* CPU utilization.
* Memory consumption.
* Disk I/O.
* Network utilization.
* Database connection usage.

Example:

"The application should maintain CPU utilization below the agreed operational threshold during normal peak workload."

### 🖆 Performance Testing

Performance requirements can be validated through:

* Load testing.
* Stress testing.
* Spike testing.
* Soak testing.
* Benchmarking.

These tests help determine whether the application meets its expected performance targets.

# 🗁 Scalability Requirements

Scalability requirements define how the system should respond as demand increases.

### 🖆 Vertical Scalability

Vertical scaling increases the resources of an existing machine.

Examples:

* More CPU cores.
* Additional memory.
* Faster storage.

### 🖆 Horizontal Scalability

Horizontal scaling adds more machines or application instances.

Examples:

* Adding application servers.
* Increasing worker instances.
* Adding database read replicas.

### 🖆 Example Requirement

```text
NFR-SCALE-001:
The application must support horizontal scaling
to accommodate increasing API request volume.
```

### 🖆 Scalability Considerations

A system's ability to scale depends on:

* Application architecture.
* Database capacity.
* Cache strategy.
* Load distribution.
* Session management.
* Queue processing.
* Network capacity.
* External service limits.

Adding application instances alone does not guarantee scalability if another component becomes the bottleneck.

# 🗁 Availability and Reliability Requirements

Availability and reliability are related but distinct quality attributes.

Availability measures whether a system is accessible when needed.

Reliability measures whether it performs correctly over time.

### 🖆 Availability Calculation

A common availability formula is:

$$
Availability = \frac{Uptime}{Uptime + Downtime} \times 100
$$

For example, a service that operates for 999 hours and experiences 1 hour of downtime has:

$$
Availability = \frac{999}{1000} \times 100
$$

$$
Availability = 99.9\%
$$

### 🖆 Availability Targets

<text color="secondary" size="xs">Illustrative annual downtime for a 365-day year.</text>

| Availability | Approximate Annual Downtime |
|---|---:|
| 99% | 3 days, 15 hours, 36 minutes |
| 99.9% | 8 hours, 45 minutes, 36 seconds |
| 99.95% | 4 hours, 22 minutes, 48 seconds |
| 99.99% | 52 minutes, 34 seconds |
| 99.999% | 5 minutes, 15 seconds |

Higher availability targets generally require more investment in redundancy, automation, monitoring, testing, and operational readiness.

### 🖆 Service Level Terminology

**Service Level Indicator (SLI):** A measured indicator of service behavior.

Examples:

* Successful request percentage.
* Request latency.
* Error rate.

**Service Level Objective (SLO):** A target value for an SLI.

Example:

"99.9% of eligible requests must succeed over a rolling 30-day window."

**Service Level Agreement (SLA):** A formal agreement defining service commitments and potential consequences for failing to meet them.

These terms should not be treated as interchangeable.

# 🗁 Security Requirements

Security requirements define how the system protects users, data, infrastructure, and business operations.

### 🖆 Authentication Requirements

Specify how users and services establish identity.

Examples:

* Support secure credential verification.
* Support multi-factor authentication where required.
* Protect authentication tokens.
* Define session expiration behavior.

### 🖆 Authorization Requirements

Specify which identities can perform which operations.

Examples:

* Enforce role-based permissions.
* Prevent unauthorized access to customer records.
* Restrict administrative operations.
* Apply least-privilege access.

### 🖆 Encryption Requirements

Specify how sensitive information is protected.

Examples:

* Encrypt data during network transmission.
* Encrypt sensitive stored information where required.
* Protect encryption keys.
* Define key rotation procedures.

### 🖆 Audit Requirements

Specify which activities must be recorded.

Examples:

* Authentication attempts.
* Permission changes.
* Administrative actions.
* Financial operations.
* Sensitive data access.

### 🖆 Example Security Requirement

```text
NFR-SEC-001:
All external API communication must use HTTPS
with an approved TLS configuration.

NFR-SEC-002:
Passwords must be stored using an approved
password-hashing algorithm with appropriate parameters.

NFR-SEC-003:
Administrative operations must be auditable.
```

# 🗁 Maintainability Requirements

Maintainability requirements define how easily the system can be developed, modified, tested, and operated.

### 🖆 Code Quality

Examples:

* Follow agreed coding conventions.
* Keep modules focused on specific responsibilities.
* Avoid unnecessary coupling.
* Use consistent error-handling practices.

### 🖆 Modularity

Examples:

* Separate unrelated business capabilities.
* Define clear module interfaces.
* Minimize unnecessary dependencies.

### 🖆 Testability

Examples:

* Provide automated unit tests.
* Support integration testing.
* Allow dependencies to be isolated during testing.

### 🖆 Documentation

Examples:

* Document public APIs.
* Maintain architecture decision records.
* Document deployment procedures.
* Maintain operational runbooks.

### 🖆 Example Requirement

```text
NFR-MAINT-001:
All critical business modules must have automated
tests covering their defined acceptance criteria.
```

# 🗁 Usability and Accessibility Requirements

Usability requirements define how effectively users can interact with the system.

Accessibility requirements ensure that people with different abilities can use the system.

### 🖆 Usability Examples

* Users should receive understandable validation messages.
* Common tasks should require a reasonable number of steps.
* Navigation should be consistent.
* Important actions should provide feedback.

### 🖆 Accessibility Examples

* Interfaces should support keyboard navigation.
* Form controls should have accessible labels.
* Images should provide appropriate alternative text.
* Text and background should meet required contrast levels.
* Interfaces should support assistive technologies.

### 🖆 Example Requirement

```text
NFR-UX-001:
All primary application workflows must be
usable through supported keyboard interactions.
```

Where applicable, accessibility requirements should reference an agreed standard and version, such as WCAG.

# 🗁 Observability Requirements

Observability requirements define how engineers monitor, understand, and diagnose system behavior.

### 🖆 Logging

Logs record application and infrastructure events.

Examples:

* Request processing events.
* Application errors.
* Authentication failures.
* Database failures.
* Background job execution.

### 🖆 Metrics

Metrics provide numerical measurements of system behavior.

Examples:

* Request rate.
* Error rate.
* Response latency.
* CPU utilization.
* Memory consumption.
* Queue depth.

### 🖆 Distributed Tracing

Distributed tracing follows a request as it moves through multiple services.

It helps identify:

* Slow dependencies.
* Failed service calls.
* Bottlenecks.
* Unexpected execution paths.

### 🖆 Alerting

Alerting notifies responsible teams when defined conditions occur.

Examples:

* Error rate exceeds a threshold.
* Database connections are exhausted.
* Queue backlog grows continuously.
* Service availability drops below the target.

### 🖆 Example Requirement

```text
NFR-OBS-001:
All critical service requests must support
correlation identifiers across service boundaries.

NFR-OBS-002:
Critical service failures must generate
actionable monitoring alerts.
```

# 🗁 Recovery and Disaster Recovery Requirements

Recovery requirements define how the system responds to failures and restores service and data.

### 🖆 Recovery Time Objective

Recovery Time Objective (RTO) specifies the maximum acceptable time required to restore a service after a disruption.

Example:

"The order-processing service must be restored within 60 minutes after a qualifying infrastructure failure."

### 🖆 Recovery Point Objective

Recovery Point Objective (RPO) specifies the maximum acceptable amount of data loss measured in time.

Example:

"The database recovery process must limit data loss to no more than five minutes."

### 🖆 RTO vs RPO

| Attribute | RTO | RPO |
|---|---|---|
| Full name | Recovery Time Objective | Recovery Point Objective |
| Focus | Recovery duration | Data loss tolerance |
| Answers | How quickly must service return? | How much recent data can be lost? |
| Example | 60 minutes | 5 minutes |

```mermaid id="6pnm1v"
flowchart TD
    A["System Failure"] --> B["Detect Incident"]
    B --> C["Initiate Recovery"]
    C --> D["Restore Infrastructure"]
    D --> E["Recover Data"]
    E --> F["Validate System"]
    F --> G["Resume Service"]
```

Recovery requirements should be validated through actual restoration and disaster-recovery exercises.

# 🗁 Compatibility and Portability Requirements

Compatibility and portability help ensure that software operates correctly in its intended environments.

### 🖆 Compatibility

Examples:

* Support approved web browsers.
* Support required API versions.
* Integrate with specified external services.
* Maintain compatibility with supported client versions.

### 🖆 Portability

Examples:

* Deploy using standardized containers.
* Support approved Linux distributions.
* Avoid unnecessary dependencies on a specific infrastructure provider.
* Maintain environment-specific configuration separately from application code.

These requirements should identify supported environments precisely.

# 🗁 Interoperability Requirements

Interoperability requirements define how systems exchange data and coordinate operations.

Examples:

* Expose documented HTTP APIs.
* Support agreed authentication protocols.
* Use standardized date and time formats.
* Validate incoming and outgoing data schemas.
* Support defined integration error responses.

For example:

```text
NFR-INT-001:
All public APIs must follow the organization's
documented JSON response conventions.

NFR-INT-002:
External integrations must support
the agreed authentication and communication protocols.
```

# 🗁 Non-Functional Requirements and Architecture

Non-functional requirements frequently determine which architecture and infrastructure are appropriate.

### 🖆 Architecture Decision Examples

| Requirement | Possible Architectural Considerations |
|---|---|
| High availability | Redundancy, failover, health checks |
| High read throughput | Caching, read replicas |
| High write throughput | Partitioning, batching, asynchronous processing |
| Low latency | In-memory caching, optimized queries, reduced network hops |
| Strong consistency | Transactional storage and coordination |
| Independent deployment | Modular architecture or microservices |
| High security | Identity management, encryption, access controls |
| Disaster recovery | Backups, replication, recovery automation |

These are possible solutions, not automatic prescriptions. The correct design depends on the complete set of requirements.

### 🖆 Quality Attribute Trade-Offs

Quality attributes can conflict.

Examples:

* Strong consistency may introduce additional coordination latency.
* Extensive redundancy can increase infrastructure cost.
* Aggressive caching can reduce latency but introduce stale-data risks.
* Microservices can support independent deployment but increase operational complexity.
* Strict security controls may introduce additional processing or workflow steps.

System design must balance these trade-offs rather than optimize every attribute independently.

# 🗁 Measuring Non-Functional Requirements

Non-functional requirements should include a measurement method and an evaluation context.

A useful specification includes:

1. Requirement identifier.
2. Quality attribute.
3. Expected target.
4. Measurement method.
5. Workload or operating conditions.
6. Verification method.
7. Priority.

### 🖆 Example Specification

```text
Requirement ID: NFR-PERF-001

Category: Performance

Requirement:
95% of product-search API requests must complete
within 300 milliseconds.

Measurement:
P95 request latency.

Workload:
500 requests per second with the agreed
representative search dataset.

Verification:
Automated load test.

Priority:
High.
```

The workload and test environment should be documented so that results can be interpreted correctly.

### 🖆 Example Non-Functional Requirements Register

| ID | Category | Requirement | Verification |
|---|---|---|---|
| NFR-001 | Performance | P95 API latency below agreed target | Load test |
| NFR-002 | Scalability | Support defined peak traffic | Scalability test |
| NFR-003 | Availability | Meet monthly availability objective | Availability monitoring |
| NFR-004 | Security | Enforce approved transport encryption | Security assessment |
| NFR-005 | Reliability | Preserve committed transactions | Failure testing |
| NFR-006 | Maintainability | Maintain automated critical-path tests | Test coverage review |
| NFR-007 | Observability | Provide correlated logs and traces | Observability review |
| NFR-008 | Recovery | Meet documented RTO and RPO | Recovery exercise |

# 🗁 Non-Functional Requirements Testing

Different quality attributes require different verification methods.

### 🖆 Performance Testing

Measures latency, throughput, and resource utilization under representative workloads.

### 🖆 Load Testing

Evaluates behavior under expected workload conditions.

### 🖆 Stress Testing

Pushes the system beyond its expected capacity to identify limits and failure behavior.

### 🖆 Spike Testing

Evaluates how the system responds to sudden workload increases or decreases.

### 🖆 Soak Testing

Runs the system under sustained workload to identify long-term problems such as memory leaks and resource exhaustion.

### 🖆 Security Testing

Evaluates vulnerabilities, authentication, authorization, encryption, and other security controls.

### 🖆 Reliability Testing

Evaluates system behavior during component failures and unexpected conditions.

### 🖆 Recovery Testing

Verifies that services and data can be restored within defined recovery objectives.

### 🖆 Compatibility Testing

Verifies that the application operates correctly in supported environments.

### 🖆 Accessibility Testing

Checks whether users can access and operate the system according to the defined accessibility requirements.

# 🗁 Common Non-Functional Requirements Mistakes

### 🖆 Using Subjective Language

Statements such as "fast," "secure," and "highly available" are not sufficient without measurable expectations.

### 🖆 Setting Arbitrary Targets

Targets should be based on business needs, workload assumptions, user expectations, and operational constraints.

### 🖆 Ignoring Workload Conditions

A performance target without a defined workload and test environment is difficult to evaluate.

### 🖆 Confusing Availability With Reliability

A service may be accessible but still produce incorrect results. Both attributes must be considered.

### 🖆 Ignoring Recovery Objectives

Backups alone do not establish a complete recovery strategy. Restoration time and acceptable data loss must also be defined.

### 🖆 Treating Security as a Single Requirement

Security is cross-cutting and requires multiple controls across identity, data, applications, infrastructure, and operations.

### 🖆 Overlooking Observability

A system that cannot be monitored effectively is difficult to diagnose and maintain.

### 🖆 Ignoring Trade-Offs

Optimizing one quality attribute may negatively affect another. Decisions should reflect business priorities.

# 🗁 Practical Example: Non-Functional Requirements for an E-Commerce Platform

Consider an e-commerce platform expected to support customers, administrators, and external integrations.

### 🖆 Performance Requirements

* Product-search requests should satisfy the defined P95 latency target.
* Checkout operations should complete within the agreed response-time objective.
* The platform should process the expected peak transaction volume.

### 🖆 Scalability Requirements

* Application instances should support horizontal scaling.
* Background workers should scale according to queue workload.
* Product browsing should support the expected read traffic.

### 🖆 Availability Requirements

* Customer-facing services should meet the approved availability objective.
* Critical dependencies should have documented failure-handling behavior.

### 🖆 Security Requirements

* Customer authentication must follow the approved security policy.
* Payment information must be handled according to applicable payment security requirements.
* Administrative operations must be authorized and auditable.

### 🖆 Reliability Requirements

* Duplicate order submissions must not create unintended duplicate purchases.
* Payment outcomes must be reconciled correctly.
* Committed order data must be recoverable.

### 🖆 Observability Requirements

* Critical requests must be traceable across services.
* Application errors must be logged.
* Important infrastructure failures must generate alerts.

### 🖆 Recovery Requirements

* Database backups must be maintained according to policy.
* Restoration procedures must be tested.
* RTO and RPO targets must be documented.

### 🖆 Example Architecture

```mermaid id="n47u7k"
flowchart TD
    A["Customers"] --> B["Load Balancer"]
    B --> C["API Gateway"]
    C --> D["Application Services"]
    D --> E["Cache"]
    D --> F[("Database")]
    D --> G["Message Queue"]
    G --> H["Background Workers"]
    H --> I["External Providers"]
    D --> J["Monitoring and Tracing"]
    H --> J
    F --> K["Backup Storage"]
```

The architecture contains mechanisms that may support the stated quality requirements. Each requirement still needs its own implementation and verification strategy.

# 🗁 Practical Exercises

### 🖆 Exercise: Define Performance Requirements

For a product-search API, define:

* Expected average traffic.
* Peak requests per second.
* P50 latency target.
* P95 latency target.
* P99 latency target.
* Maximum acceptable error rate.
* Load-testing method.

### 🖆 Exercise: Define Availability Requirements

For a banking application:

* Identify critical services.
* Define availability targets.
* Identify failure scenarios.
* Determine redundancy requirements.
* Define monitoring and alerting.
* Specify recovery procedures.

### 🖆 Exercise: Define Security Requirements

For an employee management system, define requirements for:

* Authentication.
* Role-based authorization.
* Data encryption.
* Audit logging.
* Session management.
* Data retention.

### 🖆 Exercise: Define Recovery Objectives

For an order management database:

* Propose an RTO.
* Propose an RPO.
* Identify backup methods.
* Define restoration steps.
* Explain how recovery will be tested.

# 🗁 Non-Functional Requirements Review Checklist

* [ ] Performance targets are measurable.
* [ ] Expected workload conditions are documented.
* [ ] Scalability expectations are defined.
* [ ] Availability targets are documented.
* [ ] Reliability expectations are specified.
* [ ] Security requirements cover relevant system boundaries.
* [ ] Maintainability expectations are defined.
* [ ] Usability and accessibility needs are considered.
* [ ] Compatibility requirements identify supported environments.
* [ ] Observability requirements are documented.
* [ ] RTO and RPO are defined where required.
* [ ] Compliance requirements are identified.
* [ ] Each requirement has a verification method.
* [ ] Architectural trade-offs have been evaluated.
* [ ] Requirements are traceable to design and tests.

# 🗁 Knowledge Check

1. What is a non-functional requirement?
2. How does an NFR differ from a functional requirement?
3. Why should non-functional requirements be measurable?
4. What is the difference between latency and throughput?
5. How do availability and reliability differ?
6. What are SLI, SLO, and SLA?
7. What is the difference between RTO and RPO?
8. Why can caching introduce consistency challenges?
9. How do non-functional requirements influence architecture?
10. What is the purpose of observability?
11. How does stress testing differ from load testing?
12. Why must performance targets include workload conditions?
13. What are the risks of arbitrary quality targets?
14. Why must quality attribute trade-offs be documented?

# 🗁 Key Takeaways

* Non-functional requirements define system quality attributes and operational expectations.
* Performance, scalability, availability, reliability, security, and maintainability are important quality attributes.
* Non-functional requirements should be measurable, testable, feasible, and traceable.
* Performance requirements need explicit workload conditions and latency or throughput targets.
* Availability and reliability describe different aspects of system quality.
* Security, observability, and recoverability must be considered throughout the system lifecycle.
* RTO defines acceptable recovery duration, while RPO defines acceptable data loss.
* Quality attributes influence architecture and infrastructure decisions.
* System design requires balancing competing quality attributes and their associated costs.
* Every important non-functional requirement should have a practical verification strategy.

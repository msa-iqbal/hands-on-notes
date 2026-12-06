# Reliability Fundamentals

Reliability is a fundamental quality attribute of software systems. It describes a system's ability to perform its intended functions correctly and consistently over a specified period under defined operating conditions.

A reliable system does not merely work under ideal circumstances. It should behave predictably when components malfunction, dependencies become unavailable, traffic increases, or unexpected conditions occur.

Reliability engineering focuses on identifying potential failures, reducing their probability, limiting their impact, and ensuring that systems can recover without unacceptable consequences.

# 🗁 What Is Reliability?

Reliability is the probability that a system will perform its required function without failure for a specified period under specified operating conditions.

A complete reliability definition includes:

* **Required function:** What the system is expected to do.
* **Operating conditions:** The environment and workload under which it operates.
* **Time interval:** How long the system must operate correctly.
* **Failure criteria:** What constitutes an unacceptable deviation from expected behavior.

For example, a payment processing service might have a requirement to process valid transactions correctly for 30 days under its expected production workload.

Reliability is not simply whether a service is running. A service can respond to requests while producing incorrect results, corrupting data, or losing transactions.

# 🗁 Reliability vs Related Quality Attributes

Reliability is closely related to several other system qualities, but these concepts are not interchangeable.

| Attribute | Meaning |
|---|---|
| Reliability | Probability of failure-free operation over a specified period |
| Availability | Proportion of time a system is operational and accessible |
| Durability | Ability to preserve data over time |
| Resilience | Ability to withstand disruptions and recover |
| Fault tolerance | Ability to continue operating despite certain faults |
| Safety | Ability to avoid unacceptable harm or dangerous outcomes |
| Maintainability | Ease of diagnosing, modifying, and repairing a system |

Consider a web application that crashes every few hours but restarts automatically within seconds.

It may have relatively high availability because recovery is quick, but its reliability is lower because failures occur frequently.

Similarly, a database might be available but not durable if acknowledged transactions can disappear after a failure.

# 🗁 Core Reliability Attributes

Reliable software systems commonly demonstrate the following characteristics.

**Correctness**

The system produces results that satisfy its functional requirements.

**Consistency**

The system maintains valid behavior and data relationships across operations and components.

**Dependability**

Users and dependent services can reasonably trust the system to perform its expected responsibilities.

**Recoverability**

The system can return to an acceptable operating state after a failure.

**Predictability**

The system behaves within understood limits, including during exceptional conditions.

**Data integrity**

The system protects data from corruption, unintended modification, and inconsistent updates.

# 🗁 Understanding Faults, Errors, and Failures

Fault, error, and failure describe different stages of a reliability problem.

* **Fault:** The underlying defect or abnormal condition.
* **Error:** An incorrect internal state caused by a fault.
* **Failure:** The system's externally observable inability to perform a required function.

For example:

1. A developer introduces an incorrect calculation in a payment service.
2. The incorrect calculation produces an invalid internal transaction amount.
3. The payment service charges the customer an incorrect amount.

The defect is the fault, the invalid amount is the error, and the incorrect charge is the failure.

```mermaid
flowchart TD
    A["Fault: Defective calculation"] --> B["Error: Invalid transaction amount"]
    B --> C["Failure: Incorrect customer charge"]
    C --> D["Business impact"]
```

Not every fault causes an error, and not every error becomes an externally visible failure.

Error detection, validation, isolation, and recovery mechanisms can prevent faults from propagating.

# 🗁 Fault Propagation

Fault propagation occurs when an initial fault produces errors that spread through connected components.

Consider an application with an API gateway, an order service, a payment service, and a database.

A database connection problem may cause the order service to fail. The order service may then return errors to the API gateway, affecting users and other dependent services.

```mermaid
flowchart TD
    A["Database connection fault"] --> B["Order service error"]
    B --> C["API gateway receives failed requests"]
    C --> D["Customer requests fail"]
    D --> E["Business operation disrupted"]
```

Reliability engineering attempts to prevent faults from spreading across component boundaries.

Common techniques include:

* Input validation.
* Error containment.
* Dependency isolation.
* Resource limits.
* Failure detection.
* Controlled recovery.
* Data integrity checks.

# 🗁 Types of Faults

Faults can be classified according to their duration and behavior.

**Transient faults**

Temporary faults that disappear after a short period.

Examples:

* Brief network interruptions.
* Temporary DNS resolution failures.
* Short-lived resource contention.

**Intermittent faults**

Faults that appear and disappear unpredictably.

Examples:

* An unstable network interface.
* A failing storage device.
* A concurrency defect triggered under specific timing conditions.

**Permanent faults**

Faults that persist until the underlying problem is corrected.

Examples:

* A damaged hardware component.
* A permanently invalid configuration.
* A defective software release.

Understanding fault categories helps determine appropriate detection and recovery strategies.

# 🗁 Failure Modes

A failure mode describes how a component or system can fail.

Common software failure modes include:

| Failure Mode | Description | Example |
|---|---|---|
| Crash | Component stops executing | Application process terminates |
| Omission | Expected operation does not occur | Message is never delivered |
| Timing | Operation happens too early or too late | API response exceeds deadline |
| Incorrect response | Component returns invalid output | Wrong account balance |
| Data corruption | Stored information becomes invalid | Corrupted database record |
| Unavailability | Component cannot serve requests | Database becomes inaccessible |
| Partial failure | Some operations succeed while others fail | Payment succeeds but order confirmation fails |

Identifying failure modes helps engineers define meaningful reliability requirements and test scenarios.

# 🗁 Cascading Failures

A cascading failure occurs when one component's failure triggers additional failures in dependent components.

For example:

1. A database becomes slow.
2. Application requests remain active while waiting for database responses.
3. Connection pools become exhausted.
4. Application workers become unavailable.
5. API requests begin failing.
6. Retries increase database traffic.
7. More components become overloaded.

```mermaid
flowchart TD
    A["Database slowdown"] --> B["Requests wait longer"]
    B --> C["Connection pool exhaustion"]
    C --> D["Application worker exhaustion"]
    D --> E["API failures"]
    E --> F["Additional retries"]
    F --> A
```

Cascading failures are especially dangerous in distributed systems because dependencies can amplify an initially limited problem.

# 🗁 Common-Cause Failures

A common-cause failure occurs when multiple components fail because of the same underlying event.

Examples include:

* Two application servers using the same faulty software release.
* Multiple database replicas depending on the same power supply.
* Redundant services hosted in the same failure-prone availability zone.
* Several services depending on one unavailable DNS provider.

Adding redundant components does not necessarily improve reliability when they share the same failure source.

Reliability analysis must consider both independent failures and shared dependencies.

# 🗁 Reliability Metrics

Reliability must be measurable to support engineering decisions.

Common metrics include failure rate, Mean Time Between Failures, Mean Time To Failure, Mean Time To Repair, and the probability of failure-free operation.

# 🗁 Failure Rate

Failure rate measures how frequently failures occur over a specified period.

A simple observed failure rate is:

\[
\lambda = \frac{\text{Number of failures}}{\text{Total operating time}}
\]

For example, if a service experiences four failures during 2,000 operating hours:

\[
\lambda = \frac{4}{2000} = 0.002
\]

The observed failure rate is 0.002 failures per operating hour.

This calculation assumes that the observation period and operating conditions are meaningful for the system being evaluated.

# 🗁 Mean Time Between Failures (MTBF)

MTBF measures the average operating time between failures of a repairable system.

\[
MTBF = \frac{\text{Total operating time}}{\text{Number of failures}}
\]

For example, if a repairable server operates for 2,000 hours and experiences four failures:

\[
MTBF = \frac{2000}{4} = 500 \text{ hours}
\]

The average operating time between failures is 500 hours.

MTBF is a statistical measure, not a guarantee that the next failure will occur after exactly 500 hours.

# 🗁 Mean Time To Failure (MTTF)

MTTF measures the average time until failure for a non-repairable component or system.

\[
MTTF = \frac{\text{Total operating time}}{\text{Number of failed units}}
\]

It is commonly used when evaluating components that are replaced rather than repaired.

Examples include certain hardware components and disposable system elements.

# 🗁 Mean Time To Repair (MTTR)

MTTR measures the average time required to repair a failed system and restore its operation.

\[
MTTR = \frac{\text{Total repair time}}{\text{Number of repairs}}
\]

For example, if four incidents require a total of eight hours to repair:

\[
MTTR = \frac{8}{4} = 2 \text{ hours}
\]

MTTR can be an important operational metric because shorter recovery times can improve availability.

Be precise about what MTTR means in a particular organization. It may refer to repair time, recovery time, or restoration time depending on the measurement policy.

# 🗁 Reliability Function

For a system with a constant failure rate and an exponential time-to-failure distribution, reliability can be modeled as:

\[
R(t) = e^{-\lambda t}
\]

Where:

* \(R(t)\) is the probability of failure-free operation through time \(t\).
* \(\lambda\) is the constant failure rate.
* \(t\) is the operating time.

For example, if the failure rate is 0.001 failures per hour and the system operates for 100 hours:

\[
R(100) = e^{-0.001 \times 100}
\]

\[
R(100) \approx 0.9048
\]

The modeled probability of failure-free operation over 100 hours is approximately 90.48%.

This model assumes a constant failure rate and may not accurately describe systems with changing failure behavior.

# 🗁 Reliability and Availability Calculations

Reliability and availability measure different properties.

For a repairable system under a simplified steady-state model:

\[
Availability = \frac{MTBF}{MTBF + MTTR}
\]

Suppose:

* MTBF = 500 hours.
* MTTR = 2 hours.

Then:

\[
Availability = \frac{500}{500 + 2}
\]

\[
Availability \approx 0.9960 = 99.60\%
\]

The system has approximately 99.60% modeled steady-state availability.

A system can have relatively high availability despite frequent failures if each failure is repaired quickly.

# 🗁 Repairable and Non-Repairable Systems

Reliability metrics should reflect the nature of the system.

| Characteristic | Repairable System | Non-Repairable System |
|---|---|---|
| Failure handling | Repaired and returned to service | Replaced or retired |
| Common metric | MTBF | MTTF |
| Example | Application server | Disposable hardware component |
| Operational concern | Failure frequency and recovery | Lifetime before failure |

The distinction matters when selecting metrics and interpreting reliability measurements.

# 🗁 Series Reliability Model

A series system requires every component in the critical path to operate successfully.

If any required component fails, the complete system fails.

For independent component failures:

\[
R_{series} = R_1 \times R_2 \times \cdots \times R_n
\]

For example, consider three independent components:

* API gateway reliability: 0.99.
* Application service reliability: 0.98.
* Database reliability: 0.99.

The overall series reliability is:

\[
R_{series} = 0.99 \times 0.98 \times 0.99
\]

\[
R_{series} \approx 0.9605
\]

The overall reliability is approximately 96.05%.

```mermaid
flowchart LR
    A["API Gateway"] --> B["Application Service"]
    B --> C["Database"]
    C --> D["Successful Request"]
```

This model assumes that all components are required and their failures are independent.

# 🗁 Parallel Reliability Model

A parallel system can continue operating when at least one of its redundant components remains functional.

For independent components, where either component can independently satisfy the requirement:

\[
R_{parallel} = 1 - \prod_{i=1}^{n}(1-R_i)
\]

For two independent components with reliability of 0.90 each:

\[
R_{parallel} = 1 - (1-0.90)^2
\]

\[
R_{parallel} = 0.99
\]

The modeled system reliability becomes 99%.

```mermaid
flowchart TD
    A["Incoming Request"] --> B["Load Balancer"]
    B --> C["Application Instance A"]
    B --> D["Application Instance B"]
    C --> E["Successful Service"]
    D --> E
```

This model assumes independent failures, effective routing or switching, and sufficient capacity in the surviving component.

Shared dependencies, configuration defects, and common infrastructure failures can reduce the actual benefit.

# 🗁 Reliability Engineering Lifecycle

Reliability engineering is a continuous process rather than a one-time implementation activity.

```mermaid
flowchart TD
    A["Define Reliability Requirements"] --> B["Identify Risks and Failure Modes"]
    B --> C["Design Reliability Controls"]
    C --> D["Implement and Integrate"]
    D --> E["Test and Validate"]
    E --> F["Deploy and Monitor"]
    F --> G["Analyze Incidents"]
    G --> H["Improve System Design"]
    H --> A
```

The lifecycle includes:

1. Define measurable reliability requirements.
2. Identify critical components and dependencies.
3. Analyze possible failures and their consequences.
4. Design appropriate prevention and recovery mechanisms.
5. Implement reliability controls.
6. Validate behavior through testing.
7. Monitor production operation.
8. Investigate incidents and implement improvements.

# 🗁 Reliability Requirements

Reliability requirements describe the expected operational behavior of a system.

Examples:

* The payment service must preserve transaction integrity.
* An order must not be lost after successful confirmation.
* A failed external dependency must not indefinitely block application workers.
* A database restore must meet defined recovery objectives.
* A service must detect and report unexpected failures.

Good reliability requirements should be measurable, testable, and connected to business impact.

# 🗁 Service-Level Indicators and Objectives

Reliability is often managed through service-level indicators and service-level objectives.

**Service-Level Indicator (SLI)**

An SLI is a quantitative measurement of service behavior.

Examples:

* Successful request ratio.
* Request latency.
* Transaction processing error rate.
* Data loss incidents.
* Message processing success rate.

**Service-Level Objective (SLO)**

An SLO is a target value for an SLI over a defined measurement window.

Example:

A payment API may have an SLO requiring 99.9% of valid requests to complete successfully over a rolling 30-day period.

SLIs and SLOs provide a practical way to connect reliability engineering with production service expectations.

# 🗁 Error Budgets

An error budget represents the amount of unreliability permitted by an SLO.

For example, an availability SLO of 99.9% allows an error budget of 0.1% over the measurement window.

The error budget helps teams balance feature development and operational stability.

When the budget is being consumed too quickly, an organization may prioritize reliability improvements, reduce risky deployments, or investigate recurring incidents.

An error budget is a management tool based on defined service objectives, not a guarantee that failures will remain within a particular limit.

# 🗁 Failure Mode and Effects Analysis (FMEA)

Failure Mode and Effects Analysis is a structured technique for identifying potential failures and evaluating their consequences.

A typical FMEA considers:

* **Failure mode:** How a component might fail.
* **Effect:** What happens when it fails.
* **Severity:** How serious the consequence is.
* **Occurrence:** How likely the failure is.
* **Detection:** How likely existing controls are to detect it.

A commonly used risk priority number is:

\[
RPN = Severity \times Occurrence \times Detection
\]

Each factor is assigned a score according to the organization's assessment scale.

Example:

| Failure Mode | Severity | Occurrence | Detection | RPN |
|---|---:|---:|---:|---:|
| Database connection loss | 8 | 5 | 3 | 120 |
| Invalid user input | 4 | 6 | 2 | 48 |
| Payment confirmation loss | 9 | 4 | 7 | 252 |

The payment confirmation problem receives the highest RPN in this example and deserves further investigation.

RPN is a prioritization aid, not an absolute measure of risk. Critical high-severity failures should not be ignored merely because their numerical score is lower.

# 🗁 Fault Tree Analysis (FTA)

Fault Tree Analysis is a top-down technique for identifying combinations of events that can produce an undesirable system-level failure.

It begins with a top event and decomposes it into contributing events using logical relationships.

* **AND gate:** All contributing events must occur.
* **OR gate:** Any contributing event can cause the parent event.

Example: An application becomes unavailable if both of its independent application instances fail, or if a shared critical network dependency fails.

```mermaid
flowchart TD
    A["Application Unavailable"]
    A --> B["OR"]
    B --> C["Both Instances Fail"]
    B --> D["Shared Network Fails"]
    C --> E["AND"]
    E --> F["Instance A Fails"]
    E --> G["Instance B Fails"]
```

Fault tree analysis helps reveal hidden dependencies and combinations of failures that may not be obvious from examining components individually.

# 🗁 Failure Domains and Single Points of Failure

A failure domain is a group of resources that can be affected by the same failure event.

Examples include:

* A physical server.
* A network switch.
* A rack.
* A data center.
* A cloud availability zone.
* A shared database cluster.

A single point of failure (SPOF) is a component whose failure can cause an unacceptable system-level failure because no adequate alternative exists.

Examples:

* One application server handling all traffic.
* One database without a recovery strategy.
* One network gateway serving an entire environment.
* One identity provider required by every critical service.

Reliability analysis should identify critical failure domains and determine whether their boundaries provide meaningful isolation.

# 🗁 Redundancy as a Reliability Technique

Redundancy means providing additional components or resources so that the system can continue functioning when one component fails.

Common examples include:

* Multiple application instances.
* Database replicas.
* Redundant network paths.
* Multiple power supplies.
* Backup infrastructure.

An N+1 configuration provides one additional component beyond the number required for normal operation.

For example, if a service needs three instances to handle its expected workload, an N+1 arrangement provides four instances.

Redundancy only improves reliability when the additional components can genuinely operate independently enough to protect against the relevant failure scenarios.

Detailed redundancy architectures are covered in the redundancy section.

# 🗁 Fault Detection, Isolation, and Recovery

Reliability engineering commonly uses three complementary activities.

**Detection**

Identify abnormal behavior or a component failure.

Examples:

* Request error monitoring.
* Dependency failure detection.
* Resource exhaustion alerts.
* Data consistency checks.

**Isolation**

Prevent the problem from affecting unrelated components.

Examples:

* Separate resource pools.
* Dependency boundaries.
* Process isolation.
* Controlled traffic routing.

**Recovery**

Restore an acceptable operating state.

Examples:

* Restarting a failed process.
* Restoring a database backup.
* Reprocessing a failed message.
* Rolling back an unsafe deployment.

```mermaid
flowchart TD
    A["System Operating"] --> B["Abnormal Condition Detected"]
    B --> C["Determine Failure Scope"]
    C --> D["Isolate Affected Component"]
    D --> E["Execute Recovery Procedure"]
    E --> F["Validate System State"]
    F --> G["Resume Normal Operation"]
    F --> H["Further Investigation"]
    H --> E
```

Recovery should include validation. Restarting a process does not necessarily mean that data integrity or business operations have been restored.

# 🗁 Observability and Reliability

Observability helps engineers understand the internal state of a system through its external outputs.

The three commonly used observability signals are:

**Logs**

Provide records of events and application behavior.

Useful for:

* Diagnosing exceptions.
* Investigating transaction failures.
* Understanding unexpected state changes.

**Metrics**

Provide numerical measurements over time.

Useful for:

* Tracking error rates.
* Monitoring resource utilization.
* Measuring latency.
* Detecting abnormal traffic patterns.

**Distributed traces**

Show how a request travels across multiple services.

Useful for:

* Finding slow dependencies.
* Identifying failed service calls.
* Understanding request propagation.

```mermaid
flowchart TD
    A["Production System"] --> B["Logs"]
    A --> C["Metrics"]
    A --> D["Distributed Traces"]
    B --> E["Observability Platform"]
    C --> E
    D --> E
    E --> F["Detection and Diagnosis"]
    F --> G["Engineering Action"]
```

Observability does not prevent every failure, but it helps teams detect, diagnose, and resolve reliability problems more effectively.

# 🗁 Reliability Testing

Reliability testing evaluates whether a system continues to meet its requirements under normal, abnormal, and prolonged operating conditions.

Important testing approaches include:

**Unit Testing**

Verifies the behavior of individual functions and components.

**Integration Testing**

Checks interactions between services, databases, message brokers, and external dependencies.

**System Testing**

Evaluates the complete application against its requirements.

**Fault Injection Testing**

Intentionally introduces failures to evaluate system behavior.

Examples:

* Simulating database connection loss.
* Interrupting network communication.
* Terminating an application process.
* Making an external service unavailable.

**Load Testing**

Evaluates system behavior under expected traffic volumes.

**Stress Testing**

Pushes a system beyond its expected operating capacity to discover failure behavior and limits.

**Soak Testing**

Runs a system under sustained load for an extended period to identify resource leaks and degradation.

**Chaos Engineering**

Uses controlled experiments to test assumptions about system behavior under failure conditions.

**Recovery Testing**

Verifies that recovery procedures restore service and preserve required data.

# 🗁 Incident Response and Postmortems

A production incident is an event that disrupts normal service behavior or violates an operational requirement.

A reliable engineering organization should have a structured incident response process.

Typical activities include:

1. Detect and acknowledge the incident.
2. Assess its scope and business impact.
3. Assign incident ownership.
4. Contain the immediate problem.
5. Restore affected services.
6. Validate data and operational correctness.
7. Communicate status to stakeholders.
8. Conduct a post-incident review.
9. Implement corrective actions.

A blameless postmortem focuses on understanding the technical and organizational conditions that allowed an incident to occur.

It should document:

* Incident timeline.
* Customer and business impact.
* Root causes and contributing factors.
* Detection gaps.
* Recovery effectiveness.
* Corrective and preventive actions.

The objective is to improve the system rather than simply identify an individual to blame.

# 🗁 Reliability Design Principles

Reliable systems benefit from deliberate design decisions.

**Fail Safely**

When a component fails, the system should avoid unsafe or incorrect behavior.

For example, a payment service should not mark a transaction as successful when its final outcome is unknown.

**Graceful Degradation**

When some functionality becomes unavailable, essential functionality should remain usable whenever possible.

**Bounded Retries**

Retry operations should have clear limits to avoid creating additional load during an outage.

**Timeout Boundaries**

Operations should have appropriate execution deadlines so that unavailable dependencies do not hold resources indefinitely.

**Bulkhead Isolation**

Separate resource pools and execution boundaries to reduce the impact of component failures.

**Circuit Breaker Controls**

Prevent repeated calls to a dependency that is consistently failing.

**Idempotent Operations**

Ensure that repeating an operation does not create unintended duplicate effects.

**Data Integrity Protection**

Use appropriate transactions, constraints, validation, and consistency controls.

**Backup and Recovery**

Maintain recoverable copies of important data and periodically verify restoration procedures.

**Capacity Headroom**

Avoid operating critical components permanently at their maximum capacity.

**Safe Deployment and Rollback**

Use controlled deployment strategies and maintain a practical path to restore a known-good release.

These principles are explored in greater depth throughout the reliability section.

# 🗁 Practical Example: Reliable E-Commerce Application

Consider an e-commerce platform with the following components:

* Web application.
* API gateway.
* Authentication service.
* Order service.
* Payment service.
* Inventory service.
* Database.
* Message broker.

A customer places an order and completes payment.

A reliable implementation should consider the following:

**Request validation**

Validate product identifiers, quantities, account permissions, and required request fields.

**Transaction integrity**

Prevent invalid order and payment state transitions.

**Duplicate request protection**

Use idempotency controls to avoid duplicate charges when a client retries a request.

**Dependency failures**

Handle unavailable payment gateways and inventory services without indefinitely blocking application resources.

**Message processing**

Ensure that failed messages can be detected, retried appropriately, and investigated.

**Data recovery**

Maintain backups and test restoration procedures.

**Monitoring**

Track order completion, payment failures, request latency, and processing errors.

**Incident recovery**

Provide procedures for investigating and correcting incomplete or inconsistent business operations.

```mermaid
flowchart TD
    A["Customer"] --> B["API Gateway"]
    B --> C["Order Service"]
    C --> D["Payment Service"]
    C --> E["Inventory Service"]
    C --> F["Message Broker"]
    F --> G["Notification Service"]
    C --> H["Database"]
    D --> H
    E --> H
    H --> I["Data Integrity and Recovery"]
```

The objective is not merely to keep every component running. It is to preserve correct business behavior when individual components or dependencies experience problems.

# 🗁 Practical Example: Reliable REST API

A REST API should be designed to behave predictably when requests are malformed, dependencies are slow, or clients repeat operations.

Important considerations include:

* Validate input before processing.
* Return consistent error responses.
* Apply request deadlines.
* Avoid uncontrolled retry behavior.
* Use idempotency for operations that may be repeated.
* Protect database transactions.
* Record meaningful operational metrics.
* Avoid exposing internal exceptions or sensitive information.

For example, a client may submit a payment request and lose its network connection before receiving the response.

The client cannot safely assume that the payment failed. The server may already have completed it.

An idempotency key allows the client to retry the same logical operation without creating an unintended second charge.

# 🗁 Common Reliability Anti-Patterns

Avoid these practices:

| Anti-Pattern | Consequence |
|---|---|
| Unlimited retries | Amplifies outages and overload |
| No execution deadlines | Resources remain blocked |
| Shared critical dependencies | Creates common failure points |
| Untested backups | Recovery may be impossible |
| Ignoring partial failures | Produces inconsistent business state |
| No failure monitoring | Problems remain undetected |
| Manual-only recovery | Increases restoration time |
| Excessive component coupling | Increases fault propagation |
| No capacity planning | Causes overload during traffic spikes |
| Deploying without rollback | Makes release failures harder to recover from |

# 🗁 Reliability Best Practices

* Define reliability requirements before implementation.
* Identify critical user journeys and business operations.
* Measure failure rates and recovery performance.
* Analyze system dependencies and failure domains.
* Identify and address single points of failure.
* Use failure analysis techniques for critical components.
* Protect data integrity at every processing boundary.
* Design recovery procedures before production incidents occur.
* Test backup restoration and disaster recovery.
* Apply controlled resource limits and isolation.
* Monitor application and infrastructure behavior.
* Test both normal operation and failure scenarios.
* Conduct blameless incident reviews.
* Prioritize improvements according to business risk.

# 🗁 Reliability Engineering Checklist

Use this checklist during system design and production readiness reviews.

**Requirements**

* [ ] Reliability requirements are documented.
* [ ] Critical business operations are identified.
* [ ] SLIs and SLOs are defined.
* [ ] Failure criteria are measurable.

**Architecture**

* [ ] Critical dependencies are documented.
* [ ] Single points of failure are identified.
* [ ] Failure domains are understood.
* [ ] Common-cause failures are considered.
* [ ] Component isolation is evaluated.

**Implementation**

* [ ] Input validation is implemented.
* [ ] Data integrity constraints are enforced.
* [ ] Critical operations handle duplicate requests safely.
* [ ] Error handling is consistent.
* [ ] Resource consumption is bounded.

**Testing**

* [ ] Unit and integration tests cover failure scenarios.
* [ ] Load and stress tests are performed.
* [ ] Recovery procedures are tested.
* [ ] Backup restoration is verified.
* [ ] Critical dependency failures are simulated.

**Operations**

* [ ] Logs, metrics, and traces are available.
* [ ] Important failures trigger appropriate alerts.
* [ ] Incident response procedures are documented.
* [ ] Recovery ownership is defined.
* [ ] Post-incident improvements are tracked.

# 🗁 Summary

Reliability is the probability that a system performs its required functions without failure over a specified period and under defined operating conditions.

Reliable software engineering requires more than preventing application crashes. It involves maintaining correct behavior, protecting data, managing dependencies, detecting failures, controlling their impact, and recovering safely.

Important concepts include:

* Faults, errors, and failures.
* Reliability metrics such as MTBF, MTTF, and failure rate.
* Reliability and availability models.
* Series and parallel reliability.
* Failure Mode and Effects Analysis.
* Fault Tree Analysis.
* Failure domains and single points of failure.
* Observability and reliability testing.
* Incident response and continuous improvement.

Reliability should be treated as an architectural requirement and an ongoing engineering responsibility, not as a feature added after a system has been deployed.

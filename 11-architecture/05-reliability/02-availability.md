# Availability

Availability is a critical quality attribute of software systems. It describes the degree to which a system is operational, accessible, and capable of delivering its required services when users or dependent systems need them.

A system can be technically running but still be unavailable if it cannot successfully perform its intended functions.

For example, a web application may respond to HTTP requests but fail to retrieve customer records because its database is inaccessible. From the user's perspective, the application is unavailable even though its web server is running.

Availability engineering focuses on minimizing service disruption, reducing recovery time, and ensuring that critical functionality remains accessible.

# 🗁 What Is Availability?

Availability is the proportion of time that a system is operational and capable of providing its required service.

It is commonly expressed as a percentage.

$$
Availability = \frac{Uptime}{Uptime + Downtime}
$$

Where:

* **Uptime:** Time during which the service meets its operational requirements.
* **Downtime:** Time during which the service cannot meet those requirements.

For example, if a service operates for 990 hours and experiences 10 hours of downtime:

$$
Availability = \frac{990}{990 + 10}
$$

$$
Availability = 0.99 = 99\%
$$

The service has 99% availability during the measured period.

Availability should always be evaluated against clearly defined service criteria. A server being powered on does not necessarily mean that its application is available.

# 🗁 Availability vs Reliability

Availability and reliability are related but measure different properties.

| Aspect | Availability | Reliability |
|---|---|---|
| Primary concern | Operational accessibility | Failure-free operation |
| Measurement | Percentage of available time | Probability of failure-free operation |
| Recovery impact | Strongly affected by recovery duration | Recovery does not erase an occurred failure |
| Typical metrics | Uptime, downtime, availability percentage | MTBF, MTTF, failure rate |
| Example | Service recovers quickly after a crash | Service operates for a long time without crashing |

Consider two systems:

* System A operates for 1,000 hours without failure.
* System B fails every 100 hours but recovers in one minute.

System A demonstrates stronger reliability over that period. System B may still achieve high availability because its recovery time is short.

# 🗁 Availability Components

Availability is influenced by several operational factors.

**Failure Frequency**

How often the system becomes unavailable.

**Failure Duration**

How long each service interruption lasts.

**Detection Time**

How quickly an operational problem is identified.

**Recovery Time**

How long it takes to restore the required service.

**Maintenance Time**

How much service interruption is caused by planned maintenance.

**Dependency Availability**

Whether external services and infrastructure required by the application are operational.

Reducing both the frequency and duration of outages generally improves availability.

# 🗁 Uptime and Downtime

Uptime is the period during which a service successfully provides its expected functionality.

Downtime is the period during which it cannot meet the defined service requirements.

Downtime can be classified into two major categories.

**Planned Downtime**

Scheduled service interruption for activities such as:

* Operating system upgrades.
* Database maintenance.
* Infrastructure replacement.
* Application deployment.
* Network configuration changes.

**Unplanned Downtime**

Unexpected service interruption caused by:

* Hardware failures.
* Software defects.
* Database outages.
* Network problems.
* Resource exhaustion.
* Security incidents.
* Configuration errors.

Organizations should define whether planned maintenance is included in their availability calculations and SLOs. Different reporting policies can produce different availability figures for the same service.

# 🗁 Availability Calculation

The basic availability formula is:

$$
A = \frac{U}{U+D}
$$

Where:

* \(A\) = Availability.
* \(U\) = Uptime.
* \(D\) = Downtime.

Availability can also be calculated using Mean Time Between Failures and Mean Time To Repair under a simplified steady-state repairable-system model:

$$
A = \frac{MTBF}{MTBF+MTTR}
$$

For example:

* MTBF = 720 hours.
* MTTR = 2 hours.

$$
A = \frac{720}{720+2}
$$

$$
A \approx 0.99723
$$

$$
A \approx 99.723\%
$$

This calculation assumes a stable operating environment and consistent definitions of failure and repair time.

# 🗁 Availability Percentage and Downtime

Availability percentages become more meaningful when translated into allowable downtime over a specific measurement period.

The following table assumes a 30-day month containing 720 hours and a 365-day year containing 8,760 hours.

| Availability | Monthly Downtime | Yearly Downtime |
|---|---:|---:|
| 90% | 72 hours | 876 hours |
| 95% | 36 hours | 438 hours |
| 99% | 7 hours 12 minutes | 87 hours 36 minutes |
| 99.5% | 3 hours 36 minutes | 43 hours 48 minutes |
| 99.9% | 43 minutes 12 seconds | 8 hours 45 minutes 36 seconds |
| 99.95% | 21 minutes 36 seconds | 4 hours 22 minutes 48 seconds |
| 99.99% | 4 minutes 19 seconds | 52 minutes 34 seconds |
| 99.999% | 25.9 seconds | 5 minutes 15 seconds |

Higher availability targets significantly reduce the permitted downtime.

The practical cost and complexity of achieving each additional nine should be evaluated against business requirements.

# 🗁 The Availability Nines

Availability targets are often described using the number of nines.

<box gap={3}>
  <box gap={1}>
    **99% — Two Nines**
    <title size="xl" color="default" tabularNums>7h 12m</title>
    <caption>Maximum downtime per 30-day month</caption>
  </box>
  <divider color="subtle"/>
  <box gap={1}>
    **99.9% — Three Nines**
    <title size="xl" color="default" tabularNums>43m 12s</title>
    <caption>Maximum downtime per 30-day month</caption>
  </box>
  <divider color="subtle"/>
  <box gap={1}>
    **99.99% — Four Nines**
    <title size="xl" color="default" tabularNums>4m 19s</title>
    <caption>Maximum downtime per 30-day month</caption>
  </box>
  <divider color="subtle"/>
  <box gap={1}>
    **99.999% — Five Nines**
    <title size="xl" color="default" tabularNums>25.9s</title>
    <caption>Maximum downtime per 30-day month</caption>
  </box>
</box>

Five-nines availability is a demanding objective. It typically requires significant investment in architecture, infrastructure, operations, monitoring, and recovery capabilities.

# 🗁 Availability Calculator

Use this calculator to estimate availability from measured uptime and downtime.

{@body const [uptime,setUptime] = DIL.useState("719")}
{@body const [downtime,setDowntime] = DIL.useState("1")}
{@body const u = Number(uptime)}
{@body const d = Number(downtime)}
{@body const valid = uptime.trim() !== "" && downtime.trim() !== "" && Number.isFinite(u) && Number.isFinite(d) && u >= 0 && d >= 0 && u+d > 0}
{@body const availability = valid ? u/(u+d)*100 : 0}
{@body const format = n => n.toFixed(5).replace(/0+$/,"").replace(/\.$/,"")}
<box border radius="lg" padding={3} gap={3}>
  <title size="lg">Availability calculator</title>
  <text color="secondary" size="xs">Enter uptime and downtime in the same unit, such as hours.</text>
  <box gap={1}>
    <label>Uptime</label>
    <input value={uptime} onChange={setUptime} inputType="number" placeholder="Enter uptime"/>
  </box>
  <box gap={1}>
    <label>Downtime</label>
    <input value={downtime} onChange={setDowntime} inputType="number" placeholder="Enter downtime"/>
  </box>
  {#if valid}
    <box background="surface-secondary" radius="md" padding={3} gap={1}>
      <caption>Calculated availability</caption>
      <title size="2xl" color="success" tabularNums>{format(availability)}%</title>
      <text color="secondary" size="sm">Total measured time: {format(u+d)} units</text>
    </box>
    <text color="secondary" size="xs">Calculation: uptime ÷ (uptime + downtime) × 100</text>
  {:else}
    <text color="danger" size="sm">Enter valid non-negative numbers with a positive total time.</text>
  {/if}
  <button color="secondary" variant="outline" block onClick={() => {setUptime("719");setDowntime("1")}}>Reset values</button>
</box>

# 🗁 Measuring Availability in Production

Production availability should be measured from the perspective of the service consumer whenever possible.

For example, monitoring only whether an application process is running can produce misleading results.

A process may be running while:

* Its database connections are exhausted.
* Its API endpoints return errors.
* Its authentication dependency is unavailable.
* Its requests exceed acceptable latency limits.
* Its responses contain invalid data.

A better availability measurement evaluates whether critical user operations can complete successfully.

# 🗁 Service-Level Indicators (SLIs)

A Service-Level Indicator is a quantitative measurement of a service's actual behavior.

Common availability-related SLIs include:

| SLI | Measurement |
|---|---|
| Successful request ratio | Successful requests divided by eligible requests |
| Failed request ratio | Failed requests divided by eligible requests |
| Service uptime | Time the service meets availability criteria |
| Endpoint availability | Successful health or synthetic checks |
| Transaction success rate | Completed valid transactions divided by attempted valid transactions |

For example, if an API receives 100,000 eligible requests and 99,950 succeed:

$$
Success\ Rate = \frac{99950}{100000}\times100
$$

$$
Success\ Rate = 99.95\%
$$

The success ratio is an indicator of service behavior, but the organization must define which responses count as successful and which requests are included.

# 🗁 Service-Level Objectives (SLOs)

A Service-Level Objective defines a target for an SLI over a specific measurement window.

Example:

A customer-facing API may have the following SLO:

* Successful request ratio: at least 99.9%.
* Measurement window: rolling 30 days.
* Eligible requests: valid customer requests.
* Exclusions: explicitly documented monitoring and test traffic.

A useful SLO should identify:

* The measured service.
* The indicator.
* The target.
* The measurement window.
* The calculation method.
* Any exclusions or special conditions.

An SLO is an internal engineering and operational objective.

# 🗁 Service-Level Agreements (SLAs)

A Service-Level Agreement is a formal agreement between a service provider and a customer or consumer.

It may define:

* Availability commitments.
* Support response times.
* Maintenance windows.
* Incident communication requirements.
* Service credits or other remedies.
* Measurement and reporting rules.

An SLA is generally contractual, whereas an SLO is an operational target.

A provider might offer a 99.9% contractual availability commitment while maintaining a higher internal SLO to provide operational margin.

# 🗁 Error Budgets and Availability

An error budget represents the amount of unreliability permitted by an SLO.

For an availability objective of 99.9%:

$$
Error\ Budget = 1 - 0.999
$$

$$
Error\ Budget = 0.001 = 0.1\%
$$

For a 30-day measurement period:

$$
Error\ Budget = 720 \times 0.001
$$

$$
Error\ Budget = 0.72\ hours
$$

That equals 43 minutes and 12 seconds of permitted downtime.

The error budget helps teams decide whether to prioritize feature delivery or reliability improvements.

# 🗁 Factors Affecting Availability

Availability depends on more than application code.

Important factors include:

**Hardware Reliability**

Physical servers, storage devices, power supplies, and network equipment can fail.

**Software Quality**

Defects, memory leaks, unhandled exceptions, and incorrect configurations can interrupt service.

**Network Connectivity**

Routing failures, DNS problems, packet loss, and network congestion can prevent users from reaching services.

**Database Availability**

Database failures, connection exhaustion, and maintenance operations can interrupt application functionality.

**External Dependencies**

Payment gateways, identity providers, cloud services, and third-party APIs can become unavailable.

**Deployment Practices**

Unsafe releases, failed migrations, and configuration changes can introduce outages.

**Operational Processes**

Insufficient monitoring, delayed incident response, and untested recovery procedures can increase downtime.

# 🗁 Measuring Downtime Correctly

Availability measurements require a consistent definition of when downtime begins and ends.

Consider a service that experiences the following incident:

* 10:00 — Database requests begin failing.
* 10:02 — Monitoring detects the problem.
* 10:05 — Engineers begin investigation.
* 10:20 — Database connectivity is restored.
* 10:25 — Application transactions are validated.

The service may become technically reachable at 10:20, but its business operations might not be fully restored until 10:25.

A measurement policy should define whether availability is restored when:

* The process responds.
* The endpoint responds successfully.
* Critical user operations work.
* Data integrity has been validated.

For customer-facing systems, measuring successful critical operations is often more meaningful than measuring process uptime alone.

# 🗁 Partial Availability

Partial availability occurs when some parts of a service work while others are unavailable.

Examples:

* Users can browse products but cannot complete checkout.
* Customers can view account information but cannot update it.
* The primary API works while report generation is unavailable.
* Existing users can access a service while new registrations fail.

A single service-wide availability percentage can hide these differences.

For systems with multiple critical functions, measure availability separately for important user journeys and service capabilities.

# 🗁 Dependency Availability

Modern applications depend on several infrastructure and software components.

For example, a request might require:

* DNS resolution.
* API gateway availability.
* Authentication service availability.
* Application service availability.
* Database availability.

If every component is required for the request to succeed, the system behaves like a series system.

Under the assumption of independent component availability:

$$
A_{system} = A_1 \times A_2 \times \cdots \times A_n
$$

Suppose a request depends on three components:

* API gateway: 99.99%.
* Application service: 99.9%.
* Database: 99.95%.

$$
A_{system} = 0.9999 \times 0.999 \times 0.9995
$$

$$
A_{system} \approx 99.84\%
$$

The combined availability is lower than the availability of any individual component.

This model is simplified. Real systems may have shared failure causes, dependencies that are not always required, and different recovery behavior.

# 🗁 Architecture Strategies for Improving Availability

Availability can be improved through architectural and operational decisions.

**Redundant Application Instances**

Run multiple application instances so that one instance can become unavailable without stopping the entire service.

**Load Balancing**

Distribute requests across healthy application instances.

**Database Replication**

Maintain additional database copies to support appropriate recovery or read operations.

**Geographic Distribution**

Deploy critical services across separate infrastructure locations when geographic failure isolation is required.

**Dependency Isolation**

Prevent one failing dependency from exhausting all resources in unrelated services.

**Graceful Degradation**

Preserve essential operations when optional capabilities become unavailable.

**Automated Recovery**

Use controlled mechanisms to restore service after detected failures.

**Safe Deployments**

Reduce deployment-related outages through gradual rollout, validation, and rollback procedures.

These techniques have different trade-offs involving cost, complexity, consistency, and operational effort.

# 🗁 Planned Maintenance and Availability

Maintenance is necessary to preserve system health, but poorly planned maintenance can create avoidable downtime.

Common practices include:

* Scheduling maintenance during low-traffic periods.
* Communicating planned interruptions.
* Using rolling upgrades where appropriate.
* Validating changes before production rollout.
* Maintaining rollback procedures.
* Avoiding simultaneous maintenance of redundant components.

A rolling deployment updates service instances gradually while keeping enough capacity available to serve requests.

```mermaid
flowchart TD
    A["Start Deployment"] --> B["Select Instance"]
    B --> C["Remove Instance from Traffic"]
    C --> D["Update Instance"]
    D --> E["Run Validation"]
    E --> F{"Healthy?"}
    F -->|Yes| G["Return Instance to Traffic"]
    F -->|No| H["Rollback or Investigate"]
    G --> I{"More Instances?"}
    I -->|Yes| B
    I -->|No| J["Deployment Complete"]
```

Rolling deployments can reduce downtime, but they require compatible application versions, careful database migration strategies, and adequate remaining capacity.

# 🗁 Availability Monitoring

Availability monitoring detects whether services are functioning as expected.

Common monitoring methods include:

**Infrastructure Monitoring**

Checks server health, CPU utilization, memory, disk capacity, and network performance.

**Application Monitoring**

Measures application errors, response times, throughput, and dependency behavior.

**Synthetic Monitoring**

Periodically executes predefined requests to verify critical service operations.

**Real User Monitoring**

Collects performance and availability information from actual user interactions.

**Dependency Monitoring**

Tracks the health of databases, message brokers, authentication services, and external APIs.

A useful monitoring strategy combines multiple methods rather than depending on one health indicator.

# 🗁 Synthetic Availability Checks

Synthetic monitoring uses automated requests to simulate user interactions.

For example, a synthetic test for an e-commerce service might:

1. Open the website.
2. Retrieve a product.
3. Authenticate a test account.
4. Add a product to a cart.
5. Verify that checkout is accessible.

A simple endpoint check can verify HTTP response status, but a multi-step synthetic test can provide stronger evidence that a critical business journey is working.

Synthetic checks should use controlled test data and avoid creating real customer transactions.

# 🗁 Availability Incident Lifecycle

Availability incidents should follow a structured operational process.

```mermaid
flowchart TD
    A["Service Interruption"] --> B["Detect Incident"]
    B --> C["Assess Impact"]
    C --> D["Notify Responsible Team"]
    D --> E["Investigate and Contain"]
    E --> F["Restore Service"]
    F --> G["Validate Critical Operations"]
    G --> H["Close Incident"]
    H --> I["Review and Improve"]
```

A successful incident response should restore the required service, validate its behavior, and identify actions that reduce the likelihood or impact of future outages.

# 🗁 Practical Example: E-Commerce Availability

Consider an e-commerce platform with the following customer operations:

* Browse products.
* Search inventory.
* Add products to a cart.
* Complete checkout.
* Track an order.

The platform might remain partially available during an inventory search outage.

However, if checkout becomes unavailable, the business impact may be significantly higher.

An effective availability strategy should therefore:

* Identify critical customer journeys.
* Define separate availability objectives where necessary.
* Monitor transaction completion.
* Track dependency failures.
* Protect checkout capacity.
* Validate payment and order consistency.
* Maintain documented recovery procedures.

Availability targets should reflect business impact rather than treating every endpoint as equally important.

# 🗁 Common Availability Anti-Patterns

| Anti-Pattern | Consequence |
|---|---|
| Monitoring only server uptime | Hides application-level failures |
| Ignoring external dependencies | Underestimates service outages |
| Undefined downtime criteria | Produces inconsistent reporting |
| No incident ownership | Delays recovery |
| Uncontrolled production deployments | Introduces avoidable outages |
| Single critical infrastructure component | Creates a single point of failure |
| Untested recovery procedures | Increases restoration uncertainty |
| One availability metric for all functions | Hides partial outages |
| No operational capacity margin | Makes traffic spikes dangerous |

# 🗁 Availability Best Practices

* Define availability from the user's perspective.
* Establish measurable SLIs and SLOs.
* Distinguish planned and unplanned downtime.
* Measure critical user journeys separately.
* Monitor application and infrastructure dependencies.
* Track failure frequency and recovery duration.
* Use synthetic checks for critical operations.
* Maintain appropriate capacity headroom.
* Adopt safe deployment and rollback practices.
* Document incident response procedures.
* Validate service behavior after recovery.
* Review availability trends and error-budget consumption.

# 🗁 Availability Checklist

**Requirements**

* [ ] Availability targets are documented.
* [ ] Critical user journeys are identified.
* [ ] SLIs and SLOs are defined.
* [ ] Downtime measurement rules are documented.
* [ ] Planned maintenance policies are established.

**Architecture**

* [ ] Critical dependencies are identified.
* [ ] Single points of failure are reviewed.
* [ ] Redundancy requirements are evaluated.
* [ ] Capacity headroom is considered.
* [ ] Partial availability scenarios are analyzed.

**Monitoring**

* [ ] Application availability is monitored.
* [ ] Infrastructure health is monitored.
* [ ] External dependencies are monitored.
* [ ] Synthetic checks cover important operations.
* [ ] Availability metrics are reviewed regularly.

**Operations**

* [ ] Incident ownership is established.
* [ ] Recovery procedures are documented.
* [ ] Deployment rollback is available.
* [ ] Service restoration is validated.
* [ ] Availability incidents are reviewed.

# 🗁 Summary

Availability measures how consistently a system remains operational and accessible when its services are needed.

It is commonly expressed as a percentage calculated from uptime and downtime.

Important concepts include:

* Uptime and downtime.
* Planned and unplanned maintenance.
* MTBF and MTTR.
* Availability percentages and the nines.
* Service-Level Indicators and Objectives.
* Service-Level Agreements.
* Error budgets.
* Dependency availability.
* Partial availability.
* Monitoring and incident management.

High availability requires coordinated architectural design, operational discipline, monitoring, and effective recovery procedures.

The goal is not simply to keep servers running. It is to ensure that users can successfully complete the operations that matter to them.

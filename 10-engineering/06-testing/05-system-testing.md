# System Testing

System testing is a software testing level that evaluates a complete, integrated application against its specified functional and non-functional requirements.

Unlike unit testing, which focuses on individual units, and integration testing, which focuses on interactions between components, system testing examines the behavior of the complete system.

It verifies whether the application works as an integrated product in an environment that resembles its intended deployment environment.

System testing helps identify defects involving:

* Complete business workflows.
* Application configuration.
* Component interactions.
* Authentication and authorization.
* Data processing.
* Performance.
* Security.
* Reliability.
* Compatibility.
* Recovery and availability.

# 🗁 Learning Objectives

By the end of this document, you should be able to:

* Explain system testing and its purpose.
* Distinguish system testing from unit and integration testing.
* Understand functional and non-functional system testing.
* Design system-level test scenarios.
* Test complete business workflows.
* Understand system testing environments.
* Evaluate performance, security, and reliability.
* Identify system testing strategies and common problems.
* Understand the relationship between system testing and acceptance testing.

# 🗁 What Is System Testing?

System testing evaluates the complete application as a whole.

Consider an e-commerce application containing:

* Frontend application.
* Backend API.
* Authentication service.
* Product catalog.
* Shopping cart.
* Order management.
* Payment integration.
* Database.
* Notification service.

Individual components may pass their unit and integration tests, but the complete application can still contain defects.

For example, an order may be successfully created, but the application might fail to update inventory or send a confirmation notification.

System testing verifies that the complete workflow behaves according to the requirements.

# 🗁 Position in the Software Testing Lifecycle

System testing is commonly performed after integration testing and before acceptance testing.

```mermaid
flowchart TD
    A["Unit Testing"] --> B["Integration Testing"]
    B --> C["System Testing"]
    C --> D["Acceptance Testing"]
    D --> E["Release"]
```

Each level addresses a different testing scope:

| Testing Level | Main Focus |
|---|---|
| Unit Testing | Individual functions, classes, and components |
| Integration Testing | Communication between connected components |
| System Testing | Complete application behavior |
| Acceptance Testing | Whether the system satisfies user and business acceptance criteria |

The exact testing sequence may vary depending on the development methodology and project requirements.

# 🗁 System Testing vs. Integration Testing

| Aspect | Integration Testing | System Testing |
|---|---|---|
| Scope | Connected components | Complete application |
| Main objective | Verify component interactions | Verify system requirements |
| Test environment | Controlled integration environment | Production-like environment |
| Business workflows | Usually limited | End-to-end system workflows |
| Infrastructure | Selected dependencies | Complete required environment |
| Test perspective | Technical component boundaries | Overall system behavior |

Example:

**Integration testing**

Verifies that the order service correctly saves an order in the database.

**System testing**

Verifies that a customer can log in, select products, add them to a cart, complete checkout, receive an order confirmation, and view the order in their account.

# 🗁 Scope of System Testing

System testing should cover the application's important functional and non-functional requirements.

**Functional scope**

* User registration.
* Authentication.
* Authorization.
* Business workflows.
* Data validation.
* CRUD operations.
* Reporting.
* Notifications.
* Error handling.
* External system interactions.

**Non-functional scope**

* Performance.
* Scalability.
* Reliability.
* Availability.
* Security.
* Compatibility.
* Usability.
* Accessibility.
* Recovery.
* Maintainability.

Not every project needs every category. The testing scope should reflect business requirements, technical architecture, and risk.

# 🗁 Functional System Testing

Functional system testing verifies that the complete application performs its specified business operations.

Example: An employee management application may require:

* Employee registration.
* Employee profile management.
* Department assignment.
* Attendance recording.
* Leave requests.
* Leave approval.
* Salary calculation.
* Report generation.

A system-level test should verify that these operations work correctly through the application interfaces and connected services.

# 🗁 Example: Employee Leave Management Workflow

Consider an employee requesting leave.

Expected workflow:

1. Employee authenticates.
2. Employee opens the leave request form.
3. Employee selects a leave type.
4. Employee specifies the leave dates.
5. System validates available leave balance.
6. Employee submits the request.
7. Manager receives a notification.
8. Manager approves or rejects the request.
9. System updates the leave balance when appropriate.
10. Employee receives the final status.

```mermaid
flowchart TD
    A["Employee Login"] --> B["Open Leave Form"]
    B --> C["Enter Leave Details"]
    C --> D["Validate Leave Balance"]
    D --> E{"Valid Request?"}
    E -->|No| F["Display Validation Error"]
    E -->|Yes| G["Submit Request"]
    G --> H["Notify Manager"]
    H --> I["Manager Reviews Request"]
    I --> J{"Approved?"}
    J -->|Yes| K["Update Leave Balance"]
    J -->|No| L["Mark as Rejected"]
    K --> M["Notify Employee"]
    L --> M
```

A system test should verify the complete workflow, including the resulting data and user-visible status.

# 🗁 Non-Functional System Testing

Non-functional system testing evaluates how well the application operates rather than only what functionality it provides.

Common categories include:

* Performance testing.
* Load testing.
* Stress testing.
* Security testing.
* Usability testing.
* Compatibility testing.
* Reliability testing.
* Recovery testing.
* Scalability testing.

These categories may also be performed as specialized testing activities with their own plans and environments.

# 🗁 Performance Testing

Performance testing evaluates application responsiveness, throughput, and resource consumption under defined workloads.

Important metrics include:

| Metric | Description |
|---|---|
| Response Time | Time required to complete a request |
| Throughput | Number of operations processed per unit of time |
| Latency | Delay before a response or operation completes |
| CPU Usage | Processor consumption |
| Memory Usage | Application memory consumption |
| Error Rate | Percentage of failed operations |
| Concurrent Users | Number of users operating simultaneously |

Example performance requirements:

* 95% of API requests should complete within 500 milliseconds under the defined workload.
* The application should support 1,000 concurrent users.
* The error rate should remain below the agreed threshold.
* CPU and memory usage should remain within operational limits.

These values are examples, not universal performance standards.

# 🗁 Load Testing

Load testing evaluates application behavior under an expected or anticipated workload.

Example scenario:

```text
Concurrent users: 500
Test duration: 15 minutes
Request rate: 100 requests/second
Target: 95% of requests below 500 ms
```

The purpose is to determine whether the application can handle normal expected demand.

# 🗁 Stress Testing

Stress testing evaluates application behavior beyond normal operating capacity.

It helps identify:

* Breaking points.
* Resource exhaustion.
* Failure behavior.
* Recovery characteristics.
* Data integrity problems under pressure.

Example:

Gradually increase concurrent users from 500 to 5,000 and observe when response times, error rates, or resource consumption exceed acceptable thresholds.

# 🗁 Scalability Testing

Scalability testing evaluates how effectively an application handles increasing workload when additional resources are provided.

Two common scaling approaches are:

**Vertical scaling**

Increase the resources of an individual server.

Examples:

* More CPU cores.
* More RAM.
* Faster storage.

**Horizontal scaling**

Add more application instances or servers.

Examples:

* Multiple backend instances.
* Container replicas.
* Distributed workers.

# 🗁 Security System Testing

Security testing evaluates whether the complete application protects data, resources, and operations against unauthorized access and other security threats.

Important areas include:

* Authentication.
* Authorization.
* Session management.
* Input validation.
* Access control.
* Data confidentiality.
* Secure communication.
* File upload security.
* API security.
* Audit logging.

Example scenarios:

| Scenario | Expected Behavior |
|---|---|
| Unauthenticated user accesses protected page | Access denied |
| Normal user accesses administrator endpoint | Forbidden |
| Invalid login credentials | Authentication rejected |
| Expired session accesses protected resource | Reauthentication required |
| User requests another user's private record | Access denied |

Security testing should verify both application behavior and the effectiveness of its security controls.

# 🗁 Compatibility Testing

Compatibility testing verifies that an application behaves correctly across supported environments.

Possible dimensions include:

**Browser compatibility**

* Chrome.
* Firefox.
* Safari.
* Edge.

**Operating system compatibility**

* Windows.
* Linux.
* macOS.
* Android.
* iOS.

**Device compatibility**

* Desktop.
* Laptop.
* Tablet.
* Mobile phone.

**Environment compatibility**

* Different database versions.
* Supported runtime versions.
* Different deployment configurations.
* Different network conditions.

The supported compatibility matrix should be defined by project requirements.

# 🗁 Usability and Accessibility Testing

Usability testing evaluates whether users can interact with the application effectively.

It examines:

* Navigation.
* Interface consistency.
* Form clarity.
* Error messages.
* Workflow efficiency.
* Information presentation.

Accessibility testing evaluates whether people with different abilities can use the application.

Important areas include:

* Keyboard navigation.
* Screen reader compatibility.
* Semantic HTML.
* Accessible labels.
* Color contrast.
* Focus visibility.
* Alternative text.
* Accessible form validation.

For web applications, automated accessibility tools can identify some issues, but manual evaluation is also important.

# 🗁 Reliability Testing

Reliability testing evaluates whether the system performs consistently over a specified period under defined operating conditions.

It can identify:

* Unexpected crashes.
* Memory leaks.
* Resource exhaustion.
* Intermittent failures.
* Data corruption.
* Background job failures.
* Unstable dependencies.

For example, a long-running application may initially work correctly but gradually consume more memory until it becomes unresponsive.

Reliability testing helps detect these long-term operational problems.

# 🗁 Recovery Testing

Recovery testing verifies whether the application can recover from failures.

Possible scenarios include:

* Application process termination.
* Database connection interruption.
* Server restart.
* Network interruption.
* Storage failure.
* Worker process failure.
* Temporary dependency unavailability.

A recovery test should verify:

* Whether the application resumes operation.
* Whether transactions remain consistent.
* Whether messages are lost or duplicated.
* Whether incomplete operations are handled correctly.
* Whether data can be restored when required.

# 🗁 System Testing Test Design

A system test should begin with a clear requirement and a measurable expected result.

A useful test case structure includes:

| Field | Description |
|---|---|
| Test Case ID | Unique identifier |
| Test Scenario | What is being tested |
| Requirement ID | Related requirement |
| Preconditions | Required initial conditions |
| Test Data | Input values |
| Test Steps | Actions performed |
| Expected Result | Required outcome |
| Actual Result | Observed outcome |
| Status | Pass, fail, or blocked |
| Priority | Business importance |
| Defect Reference | Related defect identifier |

Example:

| Field | Value |
|---|---|
| Test Case ID | SYS-LOGIN-001 |
| Test Scenario | Valid user login |
| Preconditions | Registered active account |
| Test Data | Valid email and password |
| Test Steps | Open login page, enter credentials, submit |
| Expected Result | User is authenticated and redirected |
| Priority | High |

# 🗁 Positive and Negative Testing

System testing should cover both expected and unexpected user behavior.

**Positive testing**

Verifies that the application works with valid inputs and supported workflows.

Examples:

* Valid login.
* Successful payment.
* Valid employee registration.
* Successful report generation.

**Negative testing**

Verifies that the application handles invalid inputs and failure conditions correctly.

Examples:

* Invalid credentials.
* Missing required fields.
* Unauthorized requests.
* Invalid payment details.
* Unsupported file uploads.
* Insufficient account balance.

Both are necessary to establish confidence in the complete system.

# 🗁 Boundary and Decision Testing

System-level test design can use techniques such as:

**Boundary-value analysis**

Tests values near the limits of accepted input.

For example, if a leave request permits a maximum of 30 days, test:

* 29 days.
* 30 days.
* 31 days.

**Equivalence partitioning**

Divides input data into groups expected to behave similarly.

For example, an age field may have:

* Valid values.
* Values below the minimum.
* Values above the maximum.
* Non-numeric values.

**Decision-table testing**

Verifies combinations of conditions and resulting actions.

Example:

| Leave Balance Available | Manager Approval | Expected Result |
|---|---|---|
| Yes | Approved | Leave granted |
| Yes | Rejected | Leave rejected |
| No | Approved | Request rejected by balance rule |
| No | Rejected | Request rejected |

These techniques help create systematic test scenarios rather than relying only on informal examples.

# 🗁 System Testing Environment

A system testing environment should represent the production architecture closely enough to validate important system behavior.

Typical components include:

```mermaid
flowchart TD
    A["System Test Runner"] --> B["Frontend Application"]
    B --> C["Backend API"]
    C --> D[("Test Database")]
    C --> E["Authentication Service"]
    C --> F["Notification Service"]
    C --> G["Payment Sandbox"]
    C --> H["File Storage"]
```

Environment considerations:

* Application version.
* Runtime configuration.
* Database engine and version.
* Network configuration.
* Authentication setup.
* External service sandboxes.
* Test accounts.
* Logging and monitoring.
* Infrastructure resources.

A production-like environment reduces the risk of environment-specific defects escaping testing.

# 🗁 Test Environment Configuration

Keep environment-specific settings outside application source code.

Example:

```env
NODE_ENV=test
PORT=4000
DATABASE_URL=postgresql://test_user:test_password@localhost:5432/app_test
PAYMENT_API_URL=http://localhost:5001
```

The actual values should come from the test environment configuration and secret-management system.

Never reuse production credentials or production database connections in destructive test scenarios.

# 🗁 System Testing and Test Automation

Automating system tests makes it possible to repeat important workflows consistently.

Common automation tools include:

| Tool | Primary Use |
|---|---|
| Playwright | Browser automation and web application testing |
| Cypress | Browser-based application testing |
| Selenium | Browser automation |
| Appium | Mobile application automation |
| k6 | Performance and load testing |
| JMeter | Load and performance testing |
| OWASP ZAP | Web application security testing |

Select tools according to the application architecture, testing objectives, and team capabilities.

# 🗁 System Testing Workflow

A practical system testing workflow:

```mermaid id="o4z9vf"
flowchart TD
    A["Analyze System Requirements"] --> B["Define Testing Scope"]
    B --> C["Identify Risks"]
    C --> D["Prepare Test Cases"]
    D --> E["Configure Test Environment"]
    E --> F["Prepare Test Data"]
    F --> G["Execute System Tests"]
    G --> H["Record Results"]
    H --> I{"Defects Found?"}
    I -->|Yes| J["Report and Prioritize Defects"]
    J --> K["Fix Defects"]
    K --> L["Perform Retesting"]
    L --> G
    I -->|No| M["Evaluate Exit Criteria"]
    M --> N["Prepare Test Summary"]
```

# 🗁 Defect Management

A defect should be recorded with sufficient information for developers and testers to reproduce and investigate it.

A useful defect report includes:

* Defect ID.
* Summary.
* Environment.
* Application version.
* Preconditions.
* Reproduction steps.
* Expected result.
* Actual result.
* Screenshots or logs.
* Severity.
* Priority.
* Assigned owner.

Example:

```text
Defect ID: BUG-1042

Title:
Order confirmation email is not delivered.

Environment:
System Testing

Preconditions:
A registered user has completed checkout.

Steps:
1. Log in.
2. Add a product to the cart.
3. Complete checkout.
4. Check the registered email inbox.

Expected:
An order confirmation email is delivered.

Actual:
The order is created, but no confirmation email is received.

Severity:
Major

Priority:
High
```

# 🗁 Severity vs. Priority

Severity describes the technical or business impact of a defect.

Priority describes how urgently the defect should be addressed.

| Severity | Example |
|---|---|
| Critical | Application-wide failure or severe data loss |
| High | Important business operation unavailable |
| Medium | Significant functionality affected with a workaround |
| Low | Minor visual or functional issue |

Priority depends on release schedules, business requirements, and operational risk. A low-severity issue can still receive high priority if it affects an important release requirement.

# 🗁 Entry and Exit Criteria

Entry criteria define the conditions required before system testing begins.

Examples:

* Required features are implemented.
* Integration testing has reached an acceptable result.
* Test environment is available.
* Test cases are reviewed.
* Test data is prepared.
* Critical blockers are resolved.

Exit criteria define when system testing can be considered complete.

Examples:

* All critical test scenarios have been executed.
* Required pass-rate targets have been achieved.
* No unresolved release-blocking defects remain.
* Important non-functional requirements have been evaluated.
* Failed tests have been investigated.
* Test results have been documented.
* Outstanding risks have been accepted by authorized stakeholders.

Criteria should be agreed upon before test execution.

# 🗁 System Testing in Agile Development

In Agile projects, system testing is performed continuously as features are integrated into the product.

A typical cycle:

```mermaid
flowchart TD
    A["Sprint Planning"] --> B["Develop Features"]
    B --> C["Unit Tests"]
    C --> D["Integration Tests"]
    D --> E["System Tests"]
    E --> F{"Acceptance Criteria Met?"}
    F -->|No| G["Fix and Improve"]
    G --> C
    F -->|Yes| H["Sprint Review"]
    H --> I["Release Readiness"]
```

Automated regression tests help ensure that new changes do not break previously working functionality.

System testing should not be postponed until the end of the project when continuous integration and delivery are expected.

# 🗁 System Testing Best Practices

* Derive test scenarios from documented requirements.
* Prioritize critical business workflows.
* Include positive and negative scenarios.
* Test realistic combinations of application components.
* Use production-like environments where practical.
* Keep test data controlled and repeatable.
* Verify security and authorization boundaries.
* Include performance and reliability requirements.
* Automate stable, repetitive scenarios.
* Keep test results traceable to requirements.
* Investigate failures rather than simply rerunning tests.
* Retest corrected defects.
* Perform regression testing after significant changes.
* Document known limitations and residual risks.

# 🗁 Common System Testing Mistakes

**Testing only happy paths**

A system may work for valid inputs but fail under invalid conditions.

**Ignoring non-functional requirements**

A functionally correct application may still be unusable because of poor performance, security weaknesses, or instability.

**Using unrealistic environments**

Differences in infrastructure and configuration can hide production defects.

**Insufficient test data**

Poorly designed data may prevent important workflows from being exercised.

**Unclear acceptance criteria**

Without measurable expected results, test outcomes become subjective.

**Ignoring regression risks**

A fix for one issue may introduce defects in another workflow.

**Over-reliance on automation**

Automated tests cannot replace every form of exploratory, usability, and security evaluation.

# 🗁 Practical Exercise

Design system tests for an e-commerce application.

The application supports:

* User registration.
* User login.
* Product browsing.
* Product search.
* Shopping cart.
* Checkout.
* Payment processing.
* Order tracking.
* Email notifications.

Create test cases for these scenarios:

| Test Scenario | Expected Result |
|---|---|
| Register with valid information | Account created |
| Register with an existing email | Duplicate registration rejected |
| Login with valid credentials | User authenticated |
| Search for an existing product | Matching products displayed |
| Add an available product to cart | Cart updated |
| Checkout with valid details | Order created |
| Checkout with insufficient payment | Payment rejected |
| Access another user's order | Access denied |
| Track an existing order | Correct order status displayed |
| Complete checkout | Confirmation notification delivered |

Additional tasks:

* Identify the most critical business workflow.
* Define positive and negative scenarios.
* Specify test environment requirements.
* Define entry and exit criteria.
* Create a defect report for one simulated failure.
* Identify which scenarios should be automated.

# 🗁 System Testing Checklist

* [ ] Requirements and acceptance criteria reviewed.
* [ ] Testing scope defined.
* [ ] Critical workflows identified.
* [ ] Positive scenarios prepared.
* [ ] Negative scenarios prepared.
* [ ] Boundary conditions included.
* [ ] Non-functional requirements considered.
* [ ] Production-like test environment configured.
* [ ] Test data prepared.
* [ ] Authentication and authorization tested.
* [ ] External service interactions tested.
* [ ] Performance and reliability evaluated where required.
* [ ] Defects recorded and prioritized.
* [ ] Retesting completed.
* [ ] Regression testing performed.
* [ ] Exit criteria evaluated.
* [ ] Test summary documented.

# 🗁 Knowledge Check

**What is system testing?**

Testing the complete integrated application against its functional and non-functional requirements.

**How is system testing different from integration testing?**

Integration testing focuses on component interactions, while system testing evaluates the complete application's behavior.

**What is the difference between functional and non-functional testing?**

Functional testing verifies what the application does. Non-functional testing evaluates qualities such as performance, reliability, usability, and security.

**What is load testing?**

Evaluating application behavior under an expected workload.

**What is stress testing?**

Evaluating system behavior beyond normal operating capacity to identify breaking points and recovery characteristics.

**Why are entry and exit criteria important?**

They establish objective conditions for starting and completing a testing phase.

**What is regression testing?**

Re-executing relevant tests to verify that changes have not broken previously working functionality.

# 🗁 Key Takeaways

* System testing evaluates a complete integrated application.
* It verifies both functional and non-functional requirements.
* It follows unit and integration testing in the common testing lifecycle.
* Complete business workflows are important system testing scenarios.
* Performance, security, compatibility, reliability, and recovery are important testing areas.
* Production-like environments improve confidence in system behavior.
* Clear test cases and measurable expected results improve test quality.
* Defect management and traceability support effective testing.
* Entry and exit criteria establish objective testing boundaries.
* System testing should be continuous and integrated into modern development workflows.

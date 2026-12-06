# Testing

Software testing is a fundamental software engineering discipline used to evaluate whether an application behaves as expected and satisfies its requirements.

Testing helps developers identify defects, verify functionality, validate system behavior, and reduce the risk of failures before software reaches users.

It is not limited to finding bugs. Testing also provides confidence when changing existing code, refactoring systems, introducing new features, and maintaining software over time.

### 🖆 Learning Objectives

By the end of this section, you should be able to:

* Explain the purpose and principles of software testing.
* Understand different testing levels and types.
* Distinguish between manual and automated testing.
* Understand the test pyramid and testing strategies.
* Design meaningful test cases.
* Evaluate test results and investigate failures.
* Apply testing practices throughout the software development lifecycle.
* Understand how testing supports software quality and reliability.

# 🗁 Why Software Testing Matters

Software defects can cause incorrect results, security vulnerabilities, financial losses, service interruptions, and poor user experiences.

Testing helps identify problems before they become expensive or damaging.

### 🖆 Benefits of Software Testing

**Improved software quality**

Testing verifies that implemented functionality behaves according to requirements.

**Early defect detection**

Finding defects during development generally makes them easier and less expensive to resolve.

**Regression prevention**

Automated tests help detect when new changes break existing functionality.

**Increased reliability**

Repeated verification improves confidence that software behaves consistently.

**Better maintainability**

A reliable test suite makes refactoring and architectural changes safer.

**Requirement validation**

Testing helps determine whether the software satisfies functional and non-functional requirements.

**Improved security**

Security-focused testing can expose vulnerabilities, weak authorization controls, and unsafe input handling.

### 🖆 Cost of Defect Detection

The cost of fixing a defect generally increases when it is discovered later in the software lifecycle.

For example:

* A requirement misunderstanding may be inexpensive to correct during planning.
* A coding defect may require implementation changes.
* A production defect may require emergency investigation, rollback, data correction, and customer communication.

This is why testing should begin early and continue throughout development.

# 🗁 What Is Software Testing?

Software testing is the process of evaluating software through execution, inspection, or analysis to identify defects and verify that specified requirements are satisfied.

Testing can involve:

* Executing application code with controlled inputs.
* Comparing actual results with expected results.
* Inspecting source code and configuration.
* Validating APIs and database behavior.
* Measuring performance under different workloads.
* Evaluating security controls.
* Checking usability and accessibility.

### 🖆 Verification and Validation

Verification and validation are related but distinct quality activities.

| Verification | Validation |
|---|---|
| Are we building the product correctly? | Are we building the correct product? |
| Checks conformance to specifications | Checks whether the product meets user needs |
| May include reviews and static analysis | Often includes execution and acceptance testing |
| Focuses on implementation correctness | Focuses on intended outcomes |

Both are necessary for delivering reliable software.

### 🖆 Testing and Debugging

Testing and debugging are complementary activities.

| Testing | Debugging |
|---|---|
| Identifies failures and defects | Investigates and resolves defects |
| Compares actual and expected behavior | Finds the underlying cause |
| Produces test results | Produces a diagnosis and potential fix |
| Can be performed by developers and testers | Usually performed by developers or engineers |

A failing test identifies unexpected behavior. Debugging helps determine why that behavior occurred.

# 🗁 Software Testing Terminology

Understanding common testing terminology helps developers communicate precisely.

### 🖆 Test Case

A test case describes a specific condition, input, execution procedure, and expected result.

Example:

```text
Test Case: Valid user login

Preconditions:
- A registered user exists.
- The account is active.

Input:
- Valid email address.
- Correct password.

Action:
- Submit the login form.

Expected Result:
- Authentication succeeds.
- A valid session is established.
- The user is redirected to the dashboard.
```

### 🖆 Test Suite

A test suite is a collection of related test cases.

For example, an authentication test suite may include:

* Successful login.
* Incorrect password.
* Unknown email address.
* Locked account.
* Expired session.
* Password reset.

### 🖆 Test Scenario

A test scenario describes a broader functionality or situation that needs verification.

Example:

```text
Scenario:
Verify the complete user registration workflow.
```

### 🖆 Test Data

Test data consists of the input values and application records used during testing.

Examples:

* User accounts.
* Product records.
* Payment details using provider test environments.
* Invalid email addresses.
* Boundary values.
* Empty input values.

### 🖆 Expected Result

The expected result describes the behavior that should occur when a test is executed.

### 🖆 Actual Result

The actual result describes what happened during execution.

A test may fail when the actual result does not match the expected result.

### 🖆 Test Environment

A test environment is the infrastructure and configuration in which testing occurs.

It may include:

* Operating system.
* Runtime version.
* Application build.
* Database.
* Network configuration.
* External services.
* Environment variables.
* Test accounts.

### 🖆 Test Oracle

A test oracle is a source or mechanism used to determine whether an observed result is correct.

Examples include:

* Explicit requirements.
* Business rules.
* Mathematical calculations.
* Reference implementations.
* Expected API responses.
* Domain-specific specifications.

# 🗁 Testing Principles

Software testing follows several established principles that help make testing effective.

### 🖆 Testing Shows the Presence of Defects

Testing can demonstrate that defects exist, but it cannot prove that software contains no defects.

A passing test suite provides evidence of correctness within the tested conditions.

### 🖆 Exhaustive Testing Is Impossible

Testing every possible input, state, and execution path is usually impractical.

For example, even a simple function accepting arbitrary strings has an enormous input space.

Developers should prioritize:

* High-risk functionality.
* Important business workflows.
* Boundary conditions.
* Frequently used features.
* Security-sensitive operations.
* Previously defective areas.

### 🖆 Early Testing Saves Time and Cost

Testing requirements, designs, and code early helps detect problems before they spread into other components.

### 🖆 Defects Cluster Together

A relatively small number of components often contain a large proportion of discovered defects.

Frequently changed, complex, and poorly understood modules deserve additional testing attention.

### 🖆 Pesticide Paradox

Running the same tests repeatedly eventually becomes less effective at discovering new defects.

Test suites should evolve as the application changes.

Add new cases for:

* Newly introduced functionality.
* Previously discovered defects.
* New edge conditions.
* Changing business rules.
* Emerging security risks.

### 🖆 Testing Is Context-Dependent

Testing strategy depends on the type of application.

For example:

* Banking software requires strong financial correctness and security.
* Real-time systems require timing and reliability verification.
* E-commerce platforms require transaction and integration testing.
* Embedded software may require hardware-specific testing.

### 🖆 Absence-of-Errors Fallacy

Software can be free from known defects and still fail to satisfy user requirements.

Testing must evaluate both technical correctness and business suitability.

# 🗁 Testing Activities Across the Development Lifecycle

Testing is not a single activity performed after implementation.

It should be integrated into the software development lifecycle.

```mermaid
flowchart TD
    A[Requirements] --> B[Requirement Review]
    B --> C[System Design]
    C --> D[Design Review]
    D --> E[Implementation]
    E --> F[Code Review and Static Analysis]
    F --> G[Automated Tests]
    G --> H[Integration and System Testing]
    H --> I[Acceptance Testing]
    I --> J[Deployment]
    J --> K[Production Monitoring]
    K --> L[Feedback and Improvement]
    L --> B
```

### 🖆 Requirements Phase

Testing activities include:

* Reviewing requirements for ambiguity.
* Identifying acceptance criteria.
* Defining expected behavior.
* Identifying risks.
* Planning test coverage.

### 🖆 Design Phase

Testing activities include:

* Reviewing architecture.
* Evaluating interface contracts.
* Identifying integration risks.
* Planning test environments.
* Defining testability requirements.

### 🖆 Implementation Phase

Testing activities include:

* Writing unit tests.
* Running static analysis.
* Performing code reviews.
* Testing error handling.
* Validating edge cases.

### 🖆 Integration Phase

Testing activities include:

* Verifying component interactions.
* Testing APIs.
* Checking database integration.
* Validating external service communication.

### 🖆 Deployment Phase

Testing activities include:

* Smoke testing.
* Deployment verification.
* Configuration validation.
* Database migration verification.
* Health-check validation.

### 🖆 Maintenance Phase

Testing activities include:

* Regression testing.
* Production defect reproduction.
* Performance testing.
* Security verification.
* Compatibility testing.

# 🗁 Categories of Software Testing

Software testing can be classified in several ways.

### 🖆 Manual Testing

Manual testing involves a person executing test procedures without relying on an automated test script to perform the verification.

Examples:

* Manually testing a registration form.
* Checking responsive layouts.
* Exploring user workflows.
* Evaluating usability.

Manual testing is useful for exploratory and subjective evaluation.

### 🖆 Automated Testing

Automated testing uses software tools and scripts to execute tests and evaluate results.

Examples:

* Unit tests.
* API tests.
* Integration tests.
* Browser automation.
* Regression test suites.

Automation is especially valuable for repeatable verification.

### 🖆 Static Testing

Static testing examines software artifacts without executing the application.

Examples:

* Code reviews.
* Requirement reviews.
* Static code analysis.
* Type checking.
* Linting.
* Security analysis of source code.

### 🖆 Dynamic Testing

Dynamic testing evaluates software by executing it with selected inputs.

Examples:

* Unit testing.
* API testing.
* Integration testing.
* End-to-end testing.
* Performance testing.

### 🖆 Functional Testing

Functional testing verifies what the application does.

Examples:

* User authentication.
* Product search.
* Order creation.
* Payment processing.
* Password reset.

### 🖆 Non-Functional Testing

Non-functional testing evaluates how well the application operates.

Examples:

* Performance.
* Security.
* Reliability.
* Scalability.
* Accessibility.
* Usability.
* Compatibility.

# 🗁 Testing Levels

Testing levels describe the scope at which software is evaluated.

### 🖆 Unit Testing

Unit testing verifies small, isolated units of code.

Examples:

* A utility function.
* A calculation.
* A validation function.
* A class method.

### 🖆 Integration Testing

Integration testing verifies interactions between components.

Examples:

* Application service and database.
* Authentication service and identity provider.
* Backend API and external payment provider.

### 🖆 System Testing

System testing evaluates the complete integrated application against its requirements.

Examples:

* Complete order processing.
* User account management.
* Application-wide permissions.

### 🖆 Acceptance Testing

Acceptance testing determines whether software satisfies agreed business and user requirements.

Examples:

* Customer acceptance testing.
* User acceptance testing.
* Business acceptance testing.

# 🗁 Testing Types

Different testing types target different quality characteristics and failure conditions.

### 🖆 Smoke Testing

Smoke testing performs a small set of critical checks to determine whether a build is sufficiently stable for further testing.

Example checks:

* Application starts.
* Login endpoint responds.
* Database connection works.
* Main dashboard loads.

### 🖆 Sanity Testing

Sanity testing checks whether a specific change or bug fix works as expected.

It is generally narrower than a full regression test suite.

### 🖆 Regression Testing

Regression testing checks whether existing functionality still works after code or configuration changes.

### 🖆 Re-Testing

Re-testing executes previously failing test cases again after a defect has been fixed.

### 🖆 Exploratory Testing

Exploratory testing combines learning, test design, and execution.

The tester investigates application behavior and adapts test cases based on observations.

### 🖆 Compatibility Testing

Compatibility testing verifies that software works across supported environments.

Examples:

* Browsers.
* Operating systems.
* Devices.
* Runtime versions.
* Database versions.

### 🖆 Performance Testing

Performance testing measures system behavior under different workloads.

It includes:

* Load testing.
* Stress testing.
* Spike testing.
* Endurance testing.
* Scalability testing.

### 🖆 Security Testing

Security testing evaluates whether application security controls work correctly.

Examples:

* Authentication testing.
* Authorization testing.
* Input validation testing.
* Session management testing.
* Vulnerability assessment.

# 🗁 Testing Tools and Frameworks

Testing tools help developers create, execute, and maintain tests.

### 🖆 JavaScript and TypeScript

| Tool | Primary purpose |
|---|---|
| Node.js Test Runner | Built-in test execution |
| Jest | JavaScript testing framework |
| Vitest | Fast testing framework for modern JavaScript projects |
| Mocha | JavaScript test framework |
| Chai | Assertion library |
| Testing Library | User-oriented UI component testing |
| Playwright | Browser automation and end-to-end testing |
| Cypress | Browser-based application testing |
| Supertest | HTTP assertion testing |

### 🖆 Python

| Tool | Primary purpose |
|---|---|
| pytest | Python testing framework |
| unittest | Built-in testing framework |
| Hypothesis | Property-based testing |
| coverage.py | Code coverage measurement |
| Selenium | Browser automation |

### 🖆 Other Testing Tools

| Tool | Primary purpose |
|---|---|
| Postman | API development and testing |
| Newman | Postman collection execution |
| JMeter | Performance and load testing |
| k6 | Performance testing |
| OWASP ZAP | Web application security testing |
| Selenium | Cross-browser automation |

Tool selection should depend on the application's technology, architecture, requirements, and team workflow.

# 🗁 Testing in Continuous Integration

Continuous Integration (CI) automatically builds and verifies software changes.

A CI pipeline can execute multiple testing stages whenever developers push code or create a pull request.

```mermaid
flowchart TD
    A[Developer Pushes Code] --> B[Install Dependencies]
    B --> C[Static Analysis]
    C --> D[Unit Tests]
    D --> E[Integration Tests]
    E --> F[Build Application]
    F --> G[End-to-End Tests]
    G --> H{All Checks Pass?}
    H -->|Yes| I[Allow Merge or Continue Pipeline]
    H -->|No| J[Report Failure]
    J --> K[Developer Investigates]
```

### 🖆 Benefits of CI Testing

* Detects defects earlier.
* Provides consistent verification.
* Reduces manual testing effort.
* Prevents known failures from entering protected branches.
* Provides feedback for every change.
* Supports frequent and safer releases.

### 🖆 Example CI Test Commands

For a Node.js project:

```bash
npm install
npm run lint
npm test
npm run build
```

A project may also run:

```bash
npm run test:integration
npm run test:e2e
```

The actual commands depend on the scripts configured in `package.json`.

# 🗁 Practical Example: Testing a Login Feature

Consider a login feature that accepts an email address and password.

### 🖆 Define Expected Behavior

The feature should:

* Authenticate valid users.
* Reject incorrect passwords.
* Reject unknown accounts.
* Reject malformed email addresses.
* Handle locked accounts.
* Avoid exposing sensitive authentication details.

### 🖆 Identify Test Cases

| Test case | Input | Expected behavior |
|---|---|---|
| Valid credentials | Correct email and password | Authentication succeeds |
| Invalid password | Correct email, wrong password | Authentication fails |
| Unknown account | Unregistered email | Authentication fails |
| Invalid email | Malformed email | Validation error |
| Empty password | Empty value | Validation error |
| Locked account | Locked user credentials | Authentication denied |

### 🖆 Test Different Levels

**Unit testing**

Test password validation and authentication-related utility functions.

**Integration testing**

Verify the authentication service interacts correctly with the user repository.

**System testing**

Verify the complete login workflow, including session creation.

**Acceptance testing**

Confirm that the login behavior satisfies business requirements.

# 🗁 Practical Exercises

### 🖆 Exercise: Build a Testing Strategy

Choose a small application, such as a task manager.

Identify:

* Critical features.
* Important business rules.
* Unit testing candidates.
* Integration points.
* End-to-end workflows.
* Non-functional requirements.

Create a testing strategy for the application.

### 🖆 Exercise: Write Test Cases

Create a registration form with the following fields:

* Name.
* Email.
* Password.
* Confirm password.

Write test cases for:

* Valid registration.
* Empty fields.
* Invalid email.
* Weak password.
* Password mismatch.
* Duplicate email.
* Boundary-length inputs.

### 🖆 Exercise: Add Automated Tests

Create a simple JavaScript utility function.

Tasks:

* Write unit tests.
* Test valid inputs.
* Test invalid inputs.
* Test boundary conditions.
* Run the tests from the command line.
* Introduce a defect and verify that the tests detect it.

### 🖆 Exercise: Integrate Testing into CI

Create a basic CI pipeline that:

* Installs dependencies.
* Runs linting.
* Executes unit tests.
* Builds the application.
* Reports failures.

# 🗁 Key Takeaways

* Software testing verifies application behavior and helps identify defects.
* Testing should be integrated throughout the software development lifecycle.
* Verification checks conformance to specifications; validation checks whether the product meets user needs.
* Exhaustive testing is generally impractical, so testing must be prioritized.
* Manual and automated testing serve complementary purposes.
* Static and dynamic testing examine software in different ways.
* Unit, integration, system, and acceptance testing operate at different levels.
* Functional and non-functional testing address different quality requirements.
* CI pipelines automate repeatable verification.
* Effective testing improves reliability, maintainability, and confidence in software changes.

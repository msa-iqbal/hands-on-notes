# Requirements in System Design

Requirements define what a software system must accomplish, the conditions under which it must operate, and the constraints that influence its implementation.

They establish the foundation for system design decisions. Before selecting an architecture, database, communication protocol, or infrastructure platform, engineers must understand the problem the system is expected to solve.

Poorly understood requirements often lead to incorrect architecture, unnecessary complexity, performance problems, security gaps, and expensive redesigns.

This document explains how to identify, gather, analyze, document, prioritize, validate, and manage software requirements during system design.

# 🗁 What Are Software Requirements?

A software requirement is a documented capability, behavior, quality expectation, or constraint that a system must satisfy.

Requirements communicate expectations between stakeholders and the engineering team.

Consider an online banking application.

Its requirements might include:

* Customers can authenticate securely.
* Customers can view account balances.
* Customers can transfer money.
* Transactions must preserve financial consistency.
* Sensitive information must be protected.
* The system must support expected transaction volumes.
* Banking operations must be auditable.

Each requirement influences the system's architecture and implementation.

### 🖆 Why Requirements Matter

Requirements help engineers:

* Understand business objectives.
* Identify system boundaries.
* Define expected functionality.
* Establish measurable quality targets.
* Estimate system capacity.
* Identify technical and operational constraints.
* Select appropriate technologies.
* Evaluate design alternatives.
* Define testing and acceptance criteria.
* Prevent unnecessary features and rework.

### 🖆 Requirements as the Foundation of System Design

```mermaid
flowchart TD
    A["Business Problem"] --> B["Stakeholder Needs"]
    B --> C["Requirements Gathering"]
    C --> D["Requirements Analysis"]
    D --> E["Requirements Specification"]
    E --> F["System Design"]
    F --> G["Implementation"]
    G --> H["Testing and Validation"]
    H --> I["Deployment"]
```

Requirements should remain traceable throughout the software development lifecycle.

# 🗁 Types of Requirements

Software requirements can be classified into several categories.

### 🖆 Functional Requirements

Functional requirements describe what the system must do.

Examples:

* Users can create accounts.
* Users can log in.
* Customers can place orders.
* Administrators can manage products.
* The system can generate invoices.
* Users can reset forgotten passwords.

These requirements define the system's features and observable behavior.

### 🖆 Non-Functional Requirements

Non-functional requirements describe how well the system must operate or what quality characteristics it must satisfy.

Examples:

* API responses should complete within an agreed latency target.
* The system should support a defined number of concurrent users.
* Sensitive data must be encrypted.
* The service must meet an availability objective.
* The system should recover within a defined recovery time.

These requirements influence architecture, infrastructure, implementation, and operational practices.

### 🖆 Business Requirements

Business requirements describe the organizational objectives that justify building the system.

Examples:

* Reduce order-processing time.
* Increase online sales.
* Improve customer retention.
* Automate manual workflows.
* Reduce operational costs.

Business requirements explain why the system is needed.

### 🖆 User Requirements

User requirements describe what users need to accomplish with the system.

Examples:

* A customer needs to track an order.
* An administrator needs to manage inventory.
* A support agent needs to view customer activity.

They help translate business objectives into user-facing capabilities.

### 🖆 System Requirements

System requirements describe the detailed capabilities, behavior, interfaces, and constraints that the complete software system must satisfy.

Examples:

* The API must validate incoming order requests.
* The database must preserve transaction integrity.
* The authentication service must verify credentials.
* The notification service must process delivery requests.

### 🖆 Technical Requirements

Technical requirements define specific technology, integration, platform, or infrastructure constraints.

Examples:

* The application must integrate with an existing identity provider.
* The service must support PostgreSQL.
* The deployment environment must use Linux containers.
* The API must expose HTTPS endpoints.

Technical requirements should be justified rather than introduced merely because a technology is familiar.

### 🖆 Regulatory and Compliance Requirements

These requirements arise from applicable laws, industry regulations, contractual obligations, and organizational policies.

Examples:

* Data retention rules.
* Financial audit requirements.
* Privacy requirements.
* Access-control policies.
* Data residency obligations.

Their applicability depends on the system's industry, users, data, and operating jurisdictions.

# 🗁 Requirements Hierarchy

Requirements can be organized from high-level business goals to detailed implementation constraints.

```mermaid
flowchart TD
    A["Business Requirements"] --> B["Stakeholder Requirements"]
    B --> C["User Requirements"]
    C --> D["System Requirements"]
    D --> E["Software Requirements"]
    E --> F["Implementation and Acceptance Criteria"]
```

For example:

**Business requirement:** Increase online sales.

**User requirement:** Customers should be able to purchase products online.

**System requirement:** The system must support product browsing, cart management, checkout, and payment processing.

**Software requirement:** The order API must validate cart contents and create an order using the defined order-processing workflow.

Each level provides more detail while maintaining alignment with the original business objective.

# 🗁 Stakeholders in Requirements Engineering

Stakeholders are individuals or organizations that influence, use, operate, maintain, or are affected by the system.

Identifying stakeholders helps ensure that important requirements are not overlooked.

### 🖆 Business Owners

Business owners define organizational objectives, expected outcomes, budgets, and priorities.

### 🖆 End Users

End users explain how they interact with the system and what problems they need to solve.

### 🖆 Product Managers

Product managers translate business objectives and user needs into product capabilities and priorities.

### 🖆 Software Architects

Software architects evaluate requirements and determine how they influence system structure and architectural decisions.

### 🖆 Developers

Developers identify implementation considerations, dependencies, technical limitations, and development complexity.

### 🖆 QA Engineers

QA engineers help translate requirements into test scenarios, acceptance criteria, and quality checks.

### 🖆 Operations and Infrastructure Teams

Operations teams define deployment, monitoring, availability, backup, recovery, and infrastructure requirements.

### 🖆 Security Teams

Security specialists identify authentication, authorization, encryption, privacy, threat, and compliance requirements.

# 🗁 Requirements Gathering Techniques

Requirements gathering, also called requirements elicitation, is the process of discovering stakeholder needs and system expectations.

No single technique works for every project. A combination of methods often produces better results.

### 🖆 Interviews

Interviews involve direct conversations with stakeholders.

They help uncover:

* Business objectives.
* User workflows.
* Existing problems.
* Expected features.
* Operational constraints.
* Hidden assumptions.

Interviews can be structured, semi-structured, or open-ended.

### 🖆 Workshops

Workshops bring multiple stakeholders together to discuss requirements and resolve disagreements.

They are useful for:

* Defining project scope.
* Identifying dependencies.
* Prioritizing requirements.
* Mapping business processes.
* Agreeing on acceptance criteria.

### 🖆 Questionnaires and Surveys

Questionnaires collect information from a larger group of stakeholders.

They are particularly useful when users are geographically distributed or when quantitative feedback is needed.

### 🖆 Observation

Observation involves studying how users perform existing tasks.

It can reveal undocumented workflows, repetitive operations, usability issues, and practical constraints that stakeholders may not mention during interviews.

### 🖆 Document Analysis

Existing documentation can reveal important system requirements.

Sources include:

* Business process documents.
* Existing API specifications.
* Database schemas.
* System architecture documents.
* Operational procedures.
* Regulatory policies.
* Legacy application documentation.

### 🖆 Prototyping

Prototyping creates an early representation of a proposed system.

Examples include:

* Wireframes.
* Clickable interface prototypes.
* API mockups.
* Proof-of-concept implementations.
* Architecture prototypes.

Prototypes help stakeholders validate assumptions before significant implementation work begins.

### 🖆 Use Cases

Use cases describe interactions between actors and a system to achieve specific goals.

Example:

**Use case:** Place an order.

* Actor: Customer.
* Preconditions: Customer is authenticated and the cart contains products.
* Main flow: Validate cart, calculate total, create order, and initiate payment.
* Alternative flow: Reject the request if an item is unavailable.
* Postcondition: The order is recorded with an appropriate status.

### 🖆 User Stories

User stories express requirements from the perspective of a user.

A common format is:

"As a [user], I want [capability], so that [benefit]."

Example:

"As a customer, I want to track my order so that I can know when it will arrive."

A user story should be accompanied by acceptance criteria that describe when the requirement is considered complete.

# 🗁 Requirements Analysis

Requirements analysis examines gathered requirements to determine whether they are complete, consistent, feasible, clear, and testable.

### 🖆 Requirement Classification

Group requirements into appropriate categories:

* Functional.
* Non-functional.
* Business.
* User.
* Technical.
* Regulatory.
* Operational.

Classification makes requirements easier to organize and trace.

### 🖆 Requirement Decomposition

Large requirements should be divided into smaller, manageable requirements.

For example:

**Parent requirement:** Customers must be able to manage orders.

Subrequirements:

* Create an order.
* View order details.
* Cancel eligible orders.
* Track order status.
* View order history.

Decomposition helps define implementation scope and testing boundaries.

### 🖆 Dependency Identification

Some requirements depend on others.

For example:

* Order tracking depends on order creation.
* Payment confirmation depends on payment processing.
* Inventory reservation depends on product availability.

Dependencies should be documented because they influence implementation order and system architecture.

### 🖆 Feasibility Analysis

Evaluate whether requirements can be implemented within the available constraints.

Consider:

* Technical feasibility.
* Financial feasibility.
* Operational feasibility.
* Schedule feasibility.
* Legal and regulatory feasibility.

### 🖆 Conflict Resolution

Stakeholders may have conflicting expectations.

For example:

* Users want unrestricted access.
* Security teams require strict authentication.
* Business owners want low operating costs.
* Operations teams require redundant infrastructure.

Engineers must identify these conflicts and negotiate acceptable solutions.

# 🗁 Requirements Prioritization

Not every requirement has equal importance.

Prioritization helps teams allocate resources to the capabilities that provide the greatest value.

### 🖆 MoSCoW Prioritization

MoSCoW divides requirements into four categories.

| Priority | Meaning | Example |
|---|---|---|
| Must Have | Essential for release | Secure login |
| Should Have | Important but not immediately critical | Order tracking |
| Could Have | Useful if resources permit | Product recommendations |
| Won't Have | Excluded from the current scope | Advanced loyalty analytics |

The Won't Have category should be understood as excluded from the current scope, not necessarily rejected forever.

### 🖆 Priority Based on Business Value

Requirements can also be evaluated using:

* Business impact.
* User value.
* Implementation effort.
* Technical risk.
* Dependencies.
* Regulatory importance.

A useful prioritization exercise compares expected value with delivery cost.

### 🖆 Priority Is Not the Same as Complexity

A technically difficult requirement may be essential, while a simple feature may provide little business value.

Prioritization should consider importance, urgency, risk, and dependencies rather than implementation difficulty alone.

# 🗁 Requirements Documentation

Requirements should be documented in a consistent and accessible format.

A Software Requirements Specification (SRS) is a common document used to describe system expectations.

### 🖆 Typical SRS Structure

```text
Software Requirements Specification
│
├── Introduction
│   ├── Purpose
│   ├── Scope
│   └── Definitions
│
├── Overall Description
│   ├── Product Perspective
│   ├── User Classes
│   └── Operating Environment
│
├── Functional Requirements
│
├── Non-Functional Requirements
│
├── External Interface Requirements
│
├── Data Requirements
│
├── Constraints and Assumptions
│
├── Dependencies
│
└── Acceptance Criteria
```

### 🖆 Requirement Identification

Assign each requirement a unique identifier.

Example:

```text
FR-001: Users can register an account.
FR-002: Users can authenticate using valid credentials.
FR-003: Customers can create orders.

NFR-001: API latency must meet the defined performance target.
NFR-002: Sensitive information must be encrypted.
NFR-003: The service must meet its availability objective.
```

Unique identifiers improve traceability, review, and change management.

### 🖆 Requirement Quality

A good requirement should be:

* Clear.
* Specific.
* Necessary.
* Consistent.
* Feasible.
* Verifiable.
* Traceable.
* Unambiguous.

Avoid vague statements such as:

"The application should be fast."

A better requirement is:

"95% of product-search requests should complete within 300 milliseconds under the specified test workload."

The exact target should come from stakeholder expectations and workload analysis rather than arbitrary selection.

# 🗁 Acceptance Criteria

Acceptance criteria define the conditions that must be satisfied for a requirement or feature to be accepted.

They make requirements measurable and testable.

### 🖆 Example: User Login

Requirement:

Users must be able to authenticate using valid credentials.

Acceptance criteria:

* A valid email address and password authenticate successfully.
* Invalid credentials produce an appropriate error.
* Passwords are never returned in API responses.
* Repeated failed attempts follow the defined security policy.
* Successful authentication creates the expected session or token.

### 🖆 Given-When-Then Format

Acceptance criteria can use the Given-When-Then structure.

```gherkin
Feature: User Login

Scenario: Successful login
  Given a registered user with valid credentials
  When the user submits the login request
  Then the system authenticates the user
  And returns the expected authentication response

Scenario: Invalid credentials
  Given a registered user
  When the user submits an incorrect password
  Then the system rejects the request
  And returns an appropriate error
```

This structure connects business expectations with testable system behavior.

# 🗁 Requirements Traceability

Requirements traceability establishes relationships between requirements and other development artifacts.

It helps verify that every requirement is implemented and tested.

### 🖆 Traceability Relationships

```mermaid
flowchart TD
    A["Business Objective"] --> B["Requirement"]
    B --> C["Architecture Decision"]
    C --> D["System Component"]
    D --> E["Implementation"]
    E --> F["Test Case"]
    F --> G["Acceptance Result"]
```

### 🖆 Requirements Traceability Matrix

A Requirements Traceability Matrix (RTM) tracks requirement coverage.

| Requirement ID | Requirement | Design Component | Test Case | Status |
|---|---|---|---|---|
| FR-001 | User registration | User Service | TC-001 | Covered |
| FR-002 | User authentication | Auth Service | TC-002 | Covered |
| FR-003 | Order creation | Order Service | TC-003 | In Progress |
| NFR-001 | Performance target | API and Database | TC-004 | Pending |

Traceability is particularly valuable in complex systems, regulated environments, and projects with frequent requirement changes.

# 🗁 Requirements Validation and Verification

Requirements must be reviewed before they become the foundation for implementation.

### 🖆 Requirements Validation

Validation asks:

"Are we defining the correct system?"

It checks whether requirements represent actual stakeholder needs.

Validation techniques include:

* Stakeholder reviews.
* Prototypes.
* Use-case walkthroughs.
* Acceptance criteria reviews.
* Business process validation.

### 🖆 Requirements Verification

Verification asks:

"Are the requirements documented correctly?"

It checks whether requirements are clear, complete, consistent, feasible, and testable.

Verification techniques include:

* Document inspections.
* Consistency checks.
* Completeness reviews.
* Ambiguity analysis.
* Traceability checks.

### 🖆 Validation vs Verification

| Aspect | Validation | Verification |
|---|---|---|
| Main question | Are these the right requirements? | Are requirements specified correctly? |
| Focus | Stakeholder needs | Requirement quality |
| Concern | Business correctness | Documentation correctness |
| Techniques | Prototypes and stakeholder reviews | Inspections and consistency checks |

Both activities are necessary.

# 🗁 Requirements Management

Requirements can change as business priorities, user expectations, technology, and operating conditions evolve.

Requirements management controls these changes throughout the project.

### 🖆 Requirement Changes

Common reasons for changes include:

* New business objectives.
* Updated regulations.
* User feedback.
* Technical discoveries.
* Security issues.
* Infrastructure limitations.
* Market changes.

### 🖆 Change Management Process

```mermaid
flowchart TD
    A["Change Request"] --> B["Record Request"]
    B --> C["Analyze Impact"]
    C --> D["Estimate Cost and Risk"]
    D --> E{"Approve Change?"}
    E -->|Yes| F["Update Requirements"]
    E -->|No| G["Reject or Defer"]
    F --> H["Update Design and Tests"]
    H --> I["Implement and Validate"]
```

### 🖆 Impact Analysis

Before approving a change, evaluate its effect on:

* Existing functionality.
* System architecture.
* Database schema.
* API contracts.
* Security controls.
* Performance.
* Testing.
* Delivery schedule.
* Operating costs.

### 🖆 Versioning Requirements

For evolving systems, maintain requirement history.

A useful record includes:

* Requirement identifier.
* Current description.
* Previous description.
* Change reason.
* Requesting stakeholder.
* Approval status.
* Effective version.
* Related design and test references.

# 🗁 Common Requirements Engineering Mistakes

### 🖆 Ambiguous Requirements

Vague requirements lead to different interpretations.

Replace subjective descriptions with measurable expectations wherever possible.

### 🖆 Missing Stakeholders

Ignoring operations, security, support, or end users can result in incomplete requirements.

### 🖆 Scope Creep

Uncontrolled additions increase complexity and threaten delivery commitments.

Use an explicit change-management process.

### 🖆 Conflicting Requirements

Different stakeholders may request incompatible behavior.

Identify conflicts early and document agreed decisions.

### 🖆 Unrealistic Expectations

Requirements should be evaluated against technical, financial, and operational constraints.

### 🖆 Missing Non-Functional Requirements

A system may provide all expected features but still fail because performance, security, availability, or recovery expectations were ignored.

### 🖆 No Acceptance Criteria

Without acceptance criteria, stakeholders and developers may disagree about whether a feature is complete.

### 🖆 Poor Traceability

Requirements that are not connected to design and tests can be overlooked during implementation or modification.

# 🗁 Practical Example: Requirements for an E-Commerce System

Consider a platform where customers purchase products online.

### 🖆 Business Requirements

* Increase online sales.
* Reduce manual order processing.
* Improve customer experience.
* Provide real-time inventory visibility.

### 🖆 User Requirements

* Customers can browse products.
* Customers can search and filter products.
* Customers can add items to a cart.
* Customers can place orders.
* Customers can track shipments.
* Administrators can manage products and inventory.

### 🖆 Functional Requirements

| ID | Requirement |
|---|---|
| FR-001 | Users can register and authenticate |
| FR-002 | Users can browse products |
| FR-003 | Users can search and filter products |
| FR-004 | Users can manage shopping carts |
| FR-005 | Users can create orders |
| FR-006 | The system can process payments |
| FR-007 | The system can update inventory |
| FR-008 | Users can view order status |

### 🖆 Non-Functional Requirements

| ID | Requirement |
|---|---|
| NFR-001 | Search responses must satisfy the agreed latency target |
| NFR-002 | Sensitive customer data must be protected |
| NFR-003 | The platform must support the expected peak workload |
| NFR-004 | Payment operations must preserve transaction correctness |
| NFR-005 | The system must provide operational monitoring |
| NFR-006 | Backup and recovery procedures must be defined |

### 🖆 System Boundary

```mermaid
flowchart TD
    C["Customer"] --> E["E-Commerce Platform"]
    A["Administrator"] --> E
    E --> P["Payment Provider"]
    E --> S["Shipping Provider"]
    E --> N["Notification Provider"]
    E --> I["Inventory Management"]
    E --> D[("Application Database")]
```

This diagram identifies the platform's users and external dependencies without prescribing the internal implementation.

# 🗁 Practical Exercises

### 🖆 Exercise: Gather Requirements

Choose a system such as:

* Library management system.
* Hospital appointment system.
* Online learning platform.
* Inventory management system.
* Banking application.

Identify at least five stakeholders and gather requirements from their perspectives.

### 🖆 Exercise: Classify Requirements

For an online learning platform, classify the following:

* Students can enroll in courses.
* Course pages should load within a defined latency target.
* Instructors can upload learning materials.
* Student records must be protected.
* The platform must support a specified number of concurrent learners.

### 🖆 Exercise: Write Acceptance Criteria

Create Given-When-Then acceptance criteria for:

* User registration.
* Password reset.
* Product checkout.
* Order cancellation.

### 🖆 Exercise: Create a Traceability Matrix

Choose ten requirements and map each one to:

* A design component.
* An implementation module.
* A test case.
* A completion status.

# 🗁 Requirements Review Checklist

Use this checklist before finalizing a requirements specification.

* [ ] Business objectives are documented.
* [ ] Stakeholders are identified.
* [ ] System scope and boundaries are clear.
* [ ] Functional requirements are documented.
* [ ] Non-functional requirements are measurable.
* [ ] Technical and operational constraints are identified.
* [ ] Dependencies are documented.
* [ ] Requirements are prioritized.
* [ ] Acceptance criteria are defined.
* [ ] Requirements are reviewed with stakeholders.
* [ ] Requirements are traceable to design and tests.
* [ ] A change-management process is established.

# 🗁 Knowledge Check

1. What is a software requirement?
2. What is the difference between business and user requirements?
3. How do functional and non-functional requirements differ?
4. What is requirements elicitation?
5. Which techniques can be used to gather requirements?
6. Why is requirements decomposition useful?
7. What is MoSCoW prioritization?
8. What makes a requirement measurable and testable?
9. What is a Requirements Traceability Matrix?
10. How do validation and verification differ?
11. Why is change management important?
12. What is the purpose of acceptance criteria?

# 🗁 Key Takeaways

* Requirements establish the foundation for system design.
* Business, user, functional, non-functional, technical, and regulatory requirements describe different aspects of system expectations.
* Stakeholder identification helps prevent missing requirements.
* Interviews, workshops, observation, document analysis, and prototyping are useful elicitation techniques.
* Requirements analysis evaluates completeness, consistency, feasibility, and dependencies.
* Prioritization helps teams focus on the most valuable and necessary capabilities.
* Clear acceptance criteria make requirements testable.
* Traceability connects requirements to architecture, implementation, and testing.
* Validation and verification improve requirement quality.
* Requirements management controls changes throughout the system lifecycle.

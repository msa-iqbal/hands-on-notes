# Code Review Checklist

A code review checklist is a structured set of questions and verification points that reviewers use to evaluate proposed software changes.

It helps developers review code consistently, avoid overlooking important quality attributes, and focus on issues that could affect correctness, security, performance, and maintainability.

A checklist is not a replacement for engineering judgment. It is a practical guide that should be adapted to the project's architecture, technology stack, and risk level.

# 🗁 Learning Objectives

After completing this document, you should be able to:

* Understand the purpose of a code review checklist.
* Evaluate code changes systematically.
* Identify functional, security, and performance problems.
* Review tests, APIs, database changes, and configuration.
* Prioritize review findings by severity.
* Build reusable checklists for development teams.

# 🗁 Why Use a Code Review Checklist?

Without a structured approach, reviewers may concentrate on familiar topics while overlooking other important areas.

For example, a reviewer might examine naming conventions and formatting but miss an authorization vulnerability.

A checklist helps prevent this by providing consistent review coverage.

Benefits include:

* Consistent review standards.
* Reduced likelihood of overlooked defects.
* Better security and reliability.
* Improved review efficiency.
* Easier onboarding of new reviewers.
* More predictable approval decisions.
* Better documentation of engineering expectations.

# 🗁 General Code Review Checklist

This checklist covers the most common review areas.

**Requirements and scope**

* [ ] Does the implementation satisfy the stated requirement?
* [ ] Does the change solve the actual problem?
* [ ] Are acceptance criteria addressed?
* [ ] Are unrelated modifications excluded?
* [ ] Are important assumptions documented?
* [ ] Are backward compatibility requirements considered?

**Code correctness**

* [ ] Is the business logic correct?
* [ ] Are conditions and calculations accurate?
* [ ] Are boundary conditions handled?
* [ ] Are null and undefined values handled appropriately?
* [ ] Are empty collections handled correctly?
* [ ] Are invalid inputs rejected appropriately?
* [ ] Are asynchronous operations handled correctly?
* [ ] Are race conditions or concurrency problems possible?

**Readability and maintainability**

* [ ] Are names meaningful?
* [ ] Are functions focused?
* [ ] Is unnecessary complexity avoided?
* [ ] Is duplicated logic minimized?
* [ ] Are abstractions appropriate?
* [ ] Is the code organized consistently?
* [ ] Are comments accurate and useful?
* [ ] Can another developer understand the implementation?

**Error handling**

* [ ] Are expected errors handled?
* [ ] Are unexpected failures handled safely?
* [ ] Are error messages meaningful?
* [ ] Are errors propagated appropriately?
* [ ] Are sensitive details excluded from error responses?
* [ ] Are resources released when failures occur?

**Security**

* [ ] Is untrusted input validated?
* [ ] Is authorization enforced on protected operations?
* [ ] Is authentication handled correctly?
* [ ] Are secrets excluded from source code?
* [ ] Are sensitive values protected?
* [ ] Are database queries safe?
* [ ] Are file uploads and downloads handled securely?
* [ ] Are security-sensitive operations logged appropriately?

**Performance**

* [ ] Are unnecessary database queries avoided?
* [ ] Are expensive operations justified?
* [ ] Are large collections processed efficiently?
* [ ] Are appropriate indexes available?
* [ ] Are caching decisions appropriate?
* [ ] Are memory allocations reasonable?
* [ ] Are network requests minimized where practical?

# 🗁 Functional Correctness Checklist

Functional correctness should be one of the highest priorities during review.

Check the following:

* [ ] Does the code implement the expected behavior?
* [ ] Are all required execution paths covered?
* [ ] Are conditional branches correct?
* [ ] Are default values appropriate?
* [ ] Are invalid states prevented?
* [ ] Are business rules enforced?
* [ ] Are date and time calculations correct?
* [ ] Are numeric calculations accurate?
* [ ] Are transaction boundaries correct?
* [ ] Are side effects intentional?
* [ ] Are retries and duplicate operations handled safely?

Example:

```typescript
function calculateDiscount(
  price: number,
  discount: number
): number {
  return price - price * discount;
}
```

Potential review findings:

* The discount range is not validated.
* Negative prices are accepted.
* Non-finite numeric values are accepted.
* The expected currency precision is undefined.

A reviewer should ask whether these cases are covered by the business requirements and implementation tests.

# 🗁 Edge Case Checklist

Edge cases are conditions that occur at the boundaries of expected input or system behavior.

Common examples:

| Category | Cases to Consider |
|---|---|
| Strings | Empty, whitespace-only, unusually long |
| Numbers | Zero, negative, maximum, minimum, non-finite |
| Arrays | Empty, single item, very large |
| Objects | Missing properties, null values, unexpected fields |
| Dates | Leap years, timezone changes, invalid dates |
| Files | Empty files, large files, unsupported formats |
| Network | Timeout, connection failure, duplicate requests |
| Concurrency | Simultaneous updates, race conditions |
| Authentication | Expired sessions, invalid credentials |
| Authorization | Access to another user's resources |

Checklist:

* [ ] Empty input is handled.
* [ ] Boundary values are handled.
* [ ] Invalid values are rejected.
* [ ] Missing properties are considered.
* [ ] Duplicate requests are considered.
* [ ] Timezone-sensitive behavior is verified.
* [ ] Large input does not cause unexpected resource consumption.

# 🗁 Security Review Checklist

Security review should reflect the application's threat model and the sensitivity of the affected functionality.

**Authentication**

* [ ] Are protected endpoints authenticated?
* [ ] Are tokens and sessions validated?
* [ ] Are token expiration and revocation handled?
* [ ] Are credentials protected?
* [ ] Are authentication errors handled safely?

**Authorization**

* [ ] Are permissions checked on the server?
* [ ] Is resource ownership verified?
* [ ] Are administrative operations restricted?
* [ ] Can users access other users' data?
* [ ] Are privilege escalation paths prevented?

**Input and output**

* [ ] Is user input validated?
* [ ] Are SQL injection risks addressed?
* [ ] Is output encoding appropriate?
* [ ] Are file paths protected against traversal?
* [ ] Are uploaded files validated?
* [ ] Is sensitive information excluded from responses?

**Secrets and dependencies**

* [ ] Are API keys and credentials stored securely?
* [ ] Are secrets excluded from logs?
* [ ] Are dependency changes justified?
* [ ] Are known vulnerabilities evaluated?
* [ ] Are third-party integrations trusted and configured appropriately?

**Application security**

* [ ] Are CSRF protections appropriate for the authentication model?
* [ ] Are CORS policies sufficiently restrictive?
* [ ] Are rate limits applied where needed?
* [ ] Are security headers configured appropriately?
* [ ] Are sensitive operations auditable?

# 🗁 API Review Checklist

API changes can affect frontend applications, mobile clients, external integrations, and other backend services.

**API design**

* [ ] Are endpoint names consistent?
* [ ] Are HTTP methods used appropriately?
* [ ] Are status codes meaningful?
* [ ] Are request and response schemas clear?
* [ ] Are validation errors consistent?
* [ ] Are pagination and filtering handled appropriately?

**Compatibility**

* [ ] Could existing consumers break?
* [ ] Are required fields changing?
* [ ] Are response types changing?
* [ ] Are deprecated fields handled appropriately?
* [ ] Is versioning necessary?
* [ ] Are API documentation and examples updated?

**Security**

* [ ] Is authentication required where appropriate?
* [ ] Is authorization checked for each protected resource?
* [ ] Are sensitive fields excluded?
* [ ] Are request sizes and rates controlled?

# 🗁 Database Review Checklist

Database changes require careful review because mistakes can affect data integrity, availability, and application compatibility.

**Schema changes**

* [ ] Are table and column names consistent?
* [ ] Are data types appropriate?
* [ ] Are nullability constraints correct?
* [ ] Are primary keys and foreign keys appropriate?
* [ ] Are unique constraints required?
* [ ] Are indexes justified?

**Queries**

* [ ] Are queries correct?
* [ ] Are unnecessary queries avoided?
* [ ] Are joins appropriate?
* [ ] Is pagination efficient?
* [ ] Are query parameters handled safely?
* [ ] Could queries create performance bottlenecks?

**Transactions and migrations**

* [ ] Are related operations transactionally consistent?
* [ ] Are migrations safe for existing data?
* [ ] Is data loss possible?
* [ ] Is rollback or recovery considered?
* [ ] Could the migration lock large tables?
* [ ] Is deployment ordering compatible with the application version?

# 🗁 Testing Review Checklist

Tests provide evidence that the implementation behaves as expected.

**Test coverage**

* [ ] Are new features covered by tests?
* [ ] Are modified behaviors tested?
* [ ] Are important edge cases covered?
* [ ] Are failure scenarios tested?
* [ ] Are regression tests included when necessary?

**Test quality**

* [ ] Are test names descriptive?
* [ ] Are assertions meaningful?
* [ ] Are tests deterministic?
* [ ] Are tests independent?
* [ ] Are external dependencies controlled appropriately?
* [ ] Are test fixtures understandable?
* [ ] Are mocks used only where appropriate?

**Test execution**

* [ ] Do relevant tests pass?
* [ ] Are flaky tests investigated?
* [ ] Are integration tests updated?
* [ ] Are end-to-end tests needed?
* [ ] Are test commands documented?

# 🗁 Architecture and Design Checklist

Review changes in the context of the larger application.

* [ ] Does the implementation respect architectural boundaries?
* [ ] Are responsibilities assigned to appropriate components?
* [ ] Is coupling kept manageable?
* [ ] Are dependencies pointing in appropriate directions?
* [ ] Are interfaces and contracts clear?
* [ ] Are abstractions justified?
* [ ] Are design patterns used appropriately?
* [ ] Is duplicated business logic introduced?
* [ ] Are existing conventions followed?
* [ ] Are architectural decisions documented when necessary?

For larger changes, consider whether the implementation should be accompanied by an architecture decision record (ADR).

# 🗁 Performance Review Checklist

Performance problems can emerge from seemingly small changes.

**Application performance**

* [ ] Are expensive computations necessary?
* [ ] Are loops and collection operations efficient?
* [ ] Are unnecessary object allocations avoided?
* [ ] Are blocking operations appropriate?
* [ ] Are caching strategies correct?

**Database performance**

* [ ] Are indexes used appropriately?
* [ ] Are N+1 query problems avoided?
* [ ] Are large result sets handled efficiently?
* [ ] Are queries likely to use appropriate execution plans?

**Network performance**

* [ ] Are unnecessary API calls avoided?
* [ ] Are request timeouts configured?
* [ ] Are payload sizes reasonable?
* [ ] Are retries bounded?
* [ ] Are duplicate requests controlled?

Performance claims should be supported by measurements or a clear understanding of the affected workload when the risk justifies it.

# 🗁 Logging and Observability Checklist

A production application needs enough operational visibility to diagnose failures.

* [ ] Are important operations observable?
* [ ] Are errors logged with useful context?
* [ ] Are secrets and personal data excluded from logs?
* [ ] Are log levels appropriate?
* [ ] Are correlation or trace identifiers propagated where needed?
* [ ] Are important metrics available?
* [ ] Are alerts needed for the affected behavior?
* [ ] Can failures be diagnosed without exposing sensitive information?

# 🗁 Configuration and Dependency Checklist

Configuration and dependency changes can affect the entire deployment environment.

**Configuration**

* [ ] Are new environment variables documented?
* [ ] Are default values safe?
* [ ] Are production and development settings separated?
* [ ] Are secrets managed outside source control?
* [ ] Are configuration changes backward compatible?

**Dependencies**

* [ ] Is each new dependency necessary?
* [ ] Is the dependency actively maintained?
* [ ] Is its license acceptable?
* [ ] Are known vulnerabilities evaluated?
* [ ] Are version constraints appropriate?
* [ ] Is the lockfile updated?
* [ ] Could the dependency introduce unnecessary bundle or runtime overhead?

# 🗁 Documentation Review Checklist

Documentation should accurately reflect the current implementation.

* [ ] Are public APIs documented?
* [ ] Are configuration changes documented?
* [ ] Are setup instructions still accurate?
* [ ] Are examples executable or otherwise correct?
* [ ] Are architecture diagrams updated?
* [ ] Are breaking changes documented?
* [ ] Are changelog entries necessary?
* [ ] Are operational procedures updated?

# 🗁 Deployment and Operations Checklist

Review changes that affect application deployment and operation.

* [ ] Are deployment steps understood?
* [ ] Are required environment variables available?
* [ ] Are migrations ordered safely?
* [ ] Are health checks affected?
* [ ] Are rollback procedures available?
* [ ] Are feature flags needed?
* [ ] Are resource requirements changed?
* [ ] Are monitoring and alerting affected?
* [ ] Are infrastructure permissions appropriate?

# 🗁 Severity and Priority Classification

Not all review findings have the same impact.

A useful classification system:

| Priority | Meaning | Example |
|---|---|---|
| P0 | Critical | Exposes sensitive data or causes severe system compromise |
| P1 | High | Incorrect authorization or serious data corruption |
| P2 | Medium | Important functional defect with limited impact |
| P3 | Low | Minor maintainability or readability improvement |
| Informational | No required change | Clarification or optional suggestion |

The precise priority definitions should be established by the team.

A review comment should make its urgency clear.

Example:

```text
[P1] This query does not restrict records to the
authenticated user. It may expose other users' data.
Please enforce resource ownership before returning
the result.
```

# 🗁 Review Decision Checklist

Before approving a pull request, answer these questions:

* [ ] Do I understand the purpose of this change?
* [ ] Does the implementation satisfy the requirement?
* [ ] Have I examined the important execution paths?
* [ ] Have I considered relevant security risks?
* [ ] Are tests appropriate for the change?
* [ ] Are blocking findings resolved?
* [ ] Have I considered compatibility and deployment impact?
* [ ] Do the required automated checks pass?
* [ ] Are repository approval requirements satisfied?

An approval should represent a meaningful technical assessment, not merely completion of a workflow step.

# 🗁 Practical Example: Reviewing an Express Endpoint

Consider the following implementation:

```typescript
import express from "express";

const app = express();

app.use(express.json());

app.get("/users/:id", async (req, res) => {
  const user = await db.users.findById(req.params.id);

  res.json(user);
});
```

A reviewer should investigate several concerns:

**Authentication**

Is the endpoint protected by authentication middleware?

**Authorization**

Can one user retrieve another user's profile?

**Input validation**

Is the supplied identifier validated?

**Error handling**

What happens if the database query fails?

**Missing records**

Does the endpoint return an appropriate `404` response?

**Data exposure**

Does the response include password hashes, internal metadata, or other sensitive fields?

**Testing**

Are unauthorized access, missing users, invalid identifiers, and database failures tested?

The checklist helps identify these concerns systematically instead of reviewing only the endpoint's syntax.

# 🗁 Building a Project-Specific Checklist

A generic checklist is a starting point. Each team should adapt it to its engineering environment.

For example:

**Frontend application**

Emphasize:

* Accessibility.
* Browser compatibility.
* Rendering performance.
* State management.
* Responsive behavior.
* Client-side security.
* User experience.

**Backend application**

Emphasize:

* API contracts.
* Authentication and authorization.
* Database access.
* Transaction handling.
* Error handling.
* Logging.
* Scalability.

**Infrastructure repository**

Emphasize:

* Permissions.
* Network exposure.
* Secrets management.
* Resource limits.
* Availability.
* Backup and recovery.
* Deployment safety.

**Security-sensitive application**

Emphasize:

* Threat modeling.
* Access control.
* Cryptographic operations.
* Audit logging.
* Data protection.
* Dependency security.
* Abuse prevention.

# 🗁 Practical Exercise

Perform a review of a small pull request from one of your projects.

Use the following process:

* [ ] Read the pull request description.
* [ ] Identify the intended requirement.
* [ ] Inspect every changed file.
* [ ] Apply the general correctness checklist.
* [ ] Apply relevant security checks.
* [ ] Review test coverage.
* [ ] Examine API or database changes where applicable.
* [ ] Identify performance and compatibility risks.
* [ ] Classify findings by priority.
* [ ] Write clear and actionable review comments.
* [ ] Decide whether the change is ready for approval.

Create a reusable checklist for your primary technology stack and store it in the project repository.

# 🗁 Knowledge Check

**What is the purpose of a code review checklist?**

To provide consistent review coverage and reduce the chance of overlooking important problems.

**Should every checklist item apply to every pull request?**

No. Reviewers should select relevant items based on the change and its risk.

**Why are authorization checks important?**

They prevent users from accessing resources or performing operations beyond their permissions.

**Why should database migrations receive special attention?**

They can affect data integrity, availability, compatibility, and recovery.

**What is the difference between a blocking finding and an informational comment?**

A blocking finding must be resolved before approval, while an informational comment communicates context without necessarily requiring a change.

**Should a reviewer approve a pull request when a critical issue remains unresolved?**

No. Critical issues must be resolved before approval according to the project's review policy.

# 🗁 Key Takeaways

* A code review checklist provides a repeatable framework for evaluating changes.
* Functional correctness, security, and maintainability are core review priorities.
* Edge cases deserve explicit attention.
* APIs, databases, tests, configuration, and deployment changes require appropriate review.
* Review findings should be prioritized according to impact and severity.
* A generic checklist should be adapted to the project's architecture and risk profile.
* Approval should reflect a meaningful technical assessment.
* A checklist supports engineering judgment rather than replacing it.

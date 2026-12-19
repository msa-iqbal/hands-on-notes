# Code Review

Code review is a software engineering practice in which developers examine proposed code changes before they are integrated into a shared codebase.

The purpose is to improve software quality, detect defects, maintain architectural consistency, share technical knowledge, and ensure that changes satisfy project requirements.

Code review is not simply about finding mistakes or approving another developer's work. It is a collaborative quality-control process that helps teams maintain reliable and maintainable software.

### 🖆 Why Code Review Matters

Code review helps teams:

* Detect bugs before they reach production.
* Improve readability and maintainability.
* Identify security vulnerabilities.
* Verify business requirements.
* Enforce coding standards.
* Reduce unnecessary complexity.
* Identify performance problems.
* Share knowledge across the development team.
* Preserve architectural consistency.
* Improve confidence in software changes.

# 🗁 Code Review Fundamentals

### 🖆 What Is Being Reviewed?

A code review may examine:

* Source code.
* Automated tests.
* Configuration changes.
* Database migrations.
* API contracts.
* Infrastructure definitions.
* Dependency updates.
* Documentation.
* Build and deployment scripts.

The review scope should reflect the complete change, not just the main source-code file.

### 🖆 Code Review Participants

Common participants include:

| Participant | Responsibility |
|---|---|
| Author | Implements the change and responds to feedback |
| Reviewer | Examines the change and provides feedback |
| Maintainer | Ensures project standards and architectural consistency |
| Technical Lead | Reviews important design and technical decisions |
| QA Engineer | Evaluates testability and quality implications |
| Security Engineer | Reviews security-sensitive changes |

A single person may perform multiple responsibilities depending on team size.

### 🖆 Code Review Goals

A useful review should answer these questions:

* Does the change solve the intended problem?
* Is the implementation correct?
* Are edge cases handled?
* Are appropriate tests included?
* Is the code understandable?
* Does the change follow architectural conventions?
* Are security and performance implications considered?
* Is documentation updated where necessary?

# 🗁 Code Review Types

### 🖆 Self-Review

The author examines their own changes before requesting review.

Self-review helps identify:

* Unnecessary modifications.
* Debugging statements.
* Incomplete implementations.
* Missing tests.
* Formatting problems.
* Accidental file changes.

### 🖆 Peer Review

A developer reviews another developer's changes.

Peer review encourages collaboration, knowledge sharing, and early defect detection.

### 🖆 Formal Code Review

A structured process with defined roles, procedures, documentation, and approval requirements.

Formal reviews are common in regulated environments and safety-critical systems.

### 🖆 Pull Request Review

A reviewer examines proposed changes through a pull request or merge request in a version-control platform.

Common platforms include GitHub, GitLab, and Bitbucket.

### 🖆 Pair Programming

Two developers work together on the same implementation, often using driver and navigator roles.

Although it is not identical to asynchronous code review, it provides continuous review during development.

# 🗁 Code Review Workflow

```mermaid
flowchart TD
    A["Developer implements change"] --> B["Run local checks and tests"]
    B --> C["Self-review changes"]
    C --> D["Create pull request"]
    D --> E["Reviewer examines changes"]
    E --> F{"Issues found?"}
    F -->|Yes| G["Provide review feedback"]
    G --> H["Author updates implementation"]
    H --> I["Run tests again"]
    I --> E
    F -->|No| J["Approve changes"]
    J --> K["Merge into target branch"]
    K --> L["CI and deployment workflow"]
```

### 🖆 Step-by-Step Process

1. Implement a focused change.
2. Run relevant automated tests.
3. Perform a self-review.
4. Create a pull request with a clear description.
5. Assign appropriate reviewers.
6. Review the code and its surrounding context.
7. Record actionable feedback.
8. Update the implementation where necessary.
9. Re-run relevant tests and checks.
10. Approve and merge the change according to project policy.

# 🗁 Code Review Principles

### 🖆 Review the Problem Before the Code

Understand the purpose of the change before evaluating its implementation.

Review:

* Requirements.
* Acceptance criteria.
* Related issues.
* Existing system behavior.
* Architectural constraints.

Without context, a technically valid implementation may still solve the wrong problem.

### 🖆 Focus on Correctness

Verify that the code behaves as intended.

Consider:

* Normal execution.
* Boundary conditions.
* Invalid input.
* Error handling.
* State transitions.
* Concurrency.
* Data consistency.

### 🖆 Prioritize Important Issues

Not every issue deserves equal attention.

Prioritize:

1. Security vulnerabilities.
2. Data loss and corruption risks.
3. Incorrect business behavior.
4. Major reliability problems.
5. Significant performance problems.
6. Maintainability and architectural concerns.
7. Minor style and naming improvements.

Automated formatting and linting should handle many mechanical issues before human review.

### 🖆 Review the Smallest Practical Change

Smaller changes are easier to understand, validate, discuss, and merge.

A focused pull request generally provides better feedback than one containing unrelated refactoring, formatting, dependency updates, and feature development.

### 🖆 Be Constructive

Feedback should explain the issue and its impact.

Prefer:

> This operation may return an incorrect result when the collection is empty. Could we handle that case explicitly?

Avoid:

> This implementation is bad.

Good review feedback focuses on the code rather than the author.

# 🗁 Reviewing Code Correctness

### 🖆 Logic and Business Rules

Verify:

* Conditions are correct.
* Calculations are accurate.
* State transitions are valid.
* Requirements are implemented completely.
* Business rules are not duplicated inconsistently.

### 🖆 Edge Cases

Check how the code behaves with:

* Empty collections.
* Missing values.
* Null and undefined.
* Invalid input.
* Duplicate records.
* Large datasets.
* Unexpected state.
* Boundary values.

### 🖆 Error Handling

Examine whether:

* Errors are handled at appropriate boundaries.
* Exceptions preserve useful context.
* Sensitive information is not exposed.
* Failures are logged appropriately.
* Resources are released after failures.
* Retry behavior is safe and bounded.

### 🖆 Concurrency and Transactions

For concurrent systems, examine:

* Race conditions.
* Shared mutable state.
* Transaction boundaries.
* Locking behavior.
* Idempotency.
* Duplicate processing.
* Consistency guarantees.

### 🖆 API Compatibility

For API changes, verify:

* Request and response contracts.
* Status codes.
* Validation behavior.
* Authentication requirements.
* Authorization rules.
* Pagination and filtering.
* Backward compatibility.

# 🗁 Reviewing Code Quality

### 🖆 Readability

Code should communicate its intent clearly.

Look for:

* Meaningful names.
* Clear function responsibilities.
* Consistent formatting.
* Appropriate abstraction.
* Understandable control flow.

### 🖆 Maintainability

Consider whether future developers can safely modify the implementation.

Check for:

* Excessive coupling.
* Duplicate logic.
* Hidden dependencies.
* Unnecessary complexity.
* Inappropriate abstraction.
* Difficult-to-test components.

### 🖆 SOLID Principles

Review whether the implementation introduces obvious violations of important design principles.

* Single Responsibility Principle.
* Open-Closed Principle.
* Liskov Substitution Principle.
* Interface Segregation Principle.
* Dependency Inversion Principle.

Not every small change requires an architectural redesign. Evaluate principles in the context of the affected system.

### 🖆 Code Duplication

Identify repeated logic that may produce inconsistent behavior when requirements change.

However, avoid introducing abstractions merely to eliminate a few similar lines. The abstraction should improve clarity and maintainability.

# 🗁 Reviewing Tests

Tests are part of the change and deserve the same attention as production code.

### 🖆 Test Coverage

Check whether tests cover:

* Main behavior.
* Boundary conditions.
* Invalid input.
* Error scenarios.
* Regression cases.
* Important integration points.

### 🖆 Test Quality

Review whether tests are:

* Deterministic.
* Independent.
* Readable.
* Focused.
* Meaningfully asserted.
* Free from unnecessary implementation coupling.

### 🖆 Missing Tests

A code change without appropriate tests may introduce behavior that cannot be verified reliably.

For example, a new payment validation rule should include tests for both accepted and rejected payment conditions.

# 🗁 Reviewing Security

Security-sensitive changes deserve additional attention.

### 🖆 Input Validation

Verify that untrusted input is validated at appropriate boundaries.

Consider:

* SQL injection.
* Cross-site scripting.
* Command injection.
* Path traversal.
* Server-side request forgery.
* Unsafe deserialization.

### 🖆 Authentication and Authorization

Verify that:

* Protected resources require authentication.
* Users can access only permitted resources.
* Administrative actions require appropriate permissions.
* Session and token handling are secure.
* Authorization checks are performed on the server.

### 🖆 Secrets and Sensitive Data

Look for:

* Hardcoded credentials.
* Exposed API keys.
* Passwords in logs.
* Sensitive data in error responses.
* Insecure storage of tokens.
* Unnecessary personal data collection.

### 🖆 Dependency Security

Review dependency changes for:

* Known vulnerabilities.
* Unexpected package additions.
* Unnecessary permissions.
* Unmaintained libraries.
* License compatibility.
* Version compatibility.

Automated security tools can support this process but do not replace human review.

# 🗁 Reviewing Performance

Performance problems can be introduced by seemingly small changes.

### 🖆 Algorithmic Complexity

Consider the time and space complexity of new algorithms.

For example, nested loops over large collections may introduce quadratic complexity.

```typescript
for (const user of users) {
  for (const order of orders) {
    if (order.userId === user.id) {
      // Process matching order
    }
  }
}
```

If both collections are large, this approach may be expensive.

A lookup map may be more appropriate:

```typescript
const ordersByUser = new Map<string, Order[]>();

for (const order of orders) {
  const existing = ordersByUser.get(order.userId) ?? [];

  existing.push(order);
  ordersByUser.set(order.userId, existing);
}
```

### 🖆 Database Performance

Review:

* Query count.
* N+1 query problems.
* Missing indexes.
* Unnecessary data retrieval.
* Pagination.
* Expensive joins.
* Transaction duration.

### 🖆 Resource Management

Check for:

* Memory leaks.
* Unclosed connections.
* Unreleased file handles.
* Excessive object creation.
* Unnecessary background tasks.
* Resource-intensive operations.

Performance concerns should be evaluated against realistic workloads rather than assumptions alone.

# 🗁 Reviewing Documentation

Documentation changes are important when code changes affect how software is used or operated.

Check whether the change requires updates to:

* README files.
* API documentation.
* Architecture documentation.
* Configuration examples.
* Environment variable references.
* Deployment instructions.
* Migration guides.
* Changelogs.
* Runbooks.

Documentation should describe actual behavior rather than intended but unimplemented behavior.

# 🗁 Pull Request Review

A pull request is a request to integrate proposed changes into a target branch.

### 🖆 Pull Request Description

A useful pull request description should include:

* Summary of the change.
* Problem being solved.
* Implementation approach.
* Important design decisions.
* Testing performed.
* Screenshots or recordings when useful.
* Breaking changes.
* Deployment or migration considerations.

Example:

```markdown
# Add Order Cancellation

## Summary

Adds support for cancelling eligible orders.

## Problem

Customers currently cannot cancel orders after creation.

## Implementation

- Adds an order cancellation service.
- Validates order cancellation eligibility.
- Records cancellation timestamps.
- Prevents cancellation of completed orders.

## Testing

- Added unit tests for cancellation rules.
- Added integration tests for order persistence.
- Verified completed orders cannot be cancelled.

## Breaking Changes

None.
```

### 🖆 Review Comments

A review comment should identify:

* The relevant code.
* The problem.
* Why it matters.
* A suggested improvement where useful.

Example:

> This query loads every order before filtering by customer. For large datasets, this could increase memory usage significantly. Could we move the filter into the database query?

### 🖆 Review Statuses

Common review outcomes include:

| Status | Meaning |
|---|---|
| Approve | Changes are acceptable |
| Request changes | Important issues must be addressed |
| Comment | Feedback is provided without a formal approval decision |

Exact status names and behavior vary by platform.

# 🗁 Code Review Automation

Automation can reduce manual review effort and enforce consistent quality checks.

### 🖆 Static Analysis

Static analysis examines code without executing the application.

Examples include:

* ESLint.
* TypeScript compiler.
* SonarQube.
* Semgrep.

### 🖆 Automated Formatting

Formatters reduce style-related discussions.

Examples:

* Prettier.
* Black.
* gofmt.

### 🖆 Automated Testing

CI pipelines can execute:

* Unit tests.
* Integration tests.
* End-to-end tests.
* Type checks.
* Build verification.

### 🖆 Dependency Scanning

Dependency scanners identify known vulnerabilities in project dependencies.

### 🖆 Review Automation Workflow

```mermaid
flowchart TD
    A["Pull request created"] --> B["Run formatter checks"]
    B --> C["Run linting"]
    C --> D["Run type checks"]
    D --> E["Run automated tests"]
    E --> F["Run security scans"]
    F --> G["Publish CI results"]
    G --> H["Human code review"]
    H --> I{"Required checks and reviews pass?"}
    I -->|No| J["Update code"]
    J --> A
    I -->|Yes| K["Merge change"]
```

Automation should handle repeatable checks so reviewers can focus on design, correctness, and important risks.

# 🗁 Common Code Review Problems

### 🖆 Large Pull Requests

Large changes require more time and make important issues easier to miss.

Improvement:

* Split unrelated changes.
* Separate refactoring from feature work.
* Use smaller, incremental pull requests.

### 🖆 Superficial Approval

Approving changes without understanding them weakens the review process.

Improvement:

* Read the requirements.
* Inspect important implementation paths.
* Examine tests and risk areas.
* Ask questions when necessary.

### 🖆 Style Discussions

Repeated debates about formatting waste review time.

Improvement:

* Establish project conventions.
* Use automated formatting.
* Configure linters consistently.

### 🖆 Delayed Reviews

Long review delays interrupt development and increase integration conflicts.

Improvement:

* Set review expectations.
* Keep pull requests focused.
* Assign reviewers deliberately.
* Review small changes promptly.

### 🖆 Personal or Aggressive Feedback

Personal criticism damages collaboration and discourages discussion.

Improvement:

* Discuss technical consequences.
* Use respectful language.
* Explain reasoning.
* Separate the code from the person who wrote it.

# 🗁 Practical Code Review Checklist

### 🖆 Functionality

* [ ] Does the implementation satisfy the requirements?
* [ ] Are business rules correct?
* [ ] Are edge cases handled?
* [ ] Is error handling appropriate?
* [ ] Are state transitions valid?

### 🖆 Code Quality

* [ ] Are names meaningful?
* [ ] Are functions focused?
* [ ] Is unnecessary duplication avoided?
* [ ] Is complexity reasonable?
* [ ] Does the code follow project conventions?

### 🖆 Testing

* [ ] Are relevant tests included?
* [ ] Are important boundary cases covered?
* [ ] Are assertions meaningful?
* [ ] Are tests deterministic?
* [ ] Do existing tests still pass?

### 🖆 Security

* [ ] Is untrusted input validated?
* [ ] Are authorization checks correct?
* [ ] Are secrets protected?
* [ ] Is sensitive information handled appropriately?
* [ ] Are dependencies acceptable?

### 🖆 Performance

* [ ] Are algorithms appropriate?
* [ ] Are database queries efficient?
* [ ] Are resources managed correctly?
* [ ] Are unnecessary operations avoided?

### 🖆 Documentation and Delivery

* [ ] Is relevant documentation updated?
* [ ] Are configuration changes documented?
* [ ] Are database migrations included?
* [ ] Is the pull request description clear?
* [ ] Are CI checks passing?

# 🗁 Practical Exercise

Perform a code review on a deliberately problematic implementation.

### 🖆 Example Implementation

```typescript
interface User {
  id: string;
  email: string;
  active: boolean;
}

function getActiveUserEmails(users: User[]): string[] {
  const result: string[] = [];

  for (const user of users) {
    if (user.active == true) {
      result.push(user.email);
    }
  }

  console.log("Users processed:", users);

  return result;
}
```

### 🖆 Review Tasks

Identify potential problems involving:

1. Equality operator usage.
2. Logging of user data.
3. Function naming and clarity.
4. Handling of invalid input.
5. Whether the function's behavior is sufficiently documented.
6. Whether tests cover active and inactive users.
7. Whether logging belongs in this function.

### 🖆 Possible Improved Implementation

```typescript
interface User {
  id: string;
  email: string;
  active: boolean;
}

export function getActiveUserEmails(
  users: readonly User[]
): string[] {
  return users
    .filter((user) => user.active)
    .map((user) => user.email);
}
```

The revised implementation avoids unnecessary logging, uses a read-only input contract, and expresses the transformation clearly.

### 🖆 Additional Exercise

Create a pull request in a practice Git repository.

1. Implement a small feature.
2. Add automated tests.
3. Create a descriptive pull request.
4. Review the changes as another developer.
5. Leave at least three constructive comments.
6. Update the implementation.
7. Complete the review and merge the changes.

# 🗁 Knowledge Check

### 🖆 Questions

1. What is the purpose of code review?
2. What is the difference between self-review and peer review?
3. Why should pull requests remain focused?
4. What should reviewers understand before examining implementation details?
5. Why should reviewers focus on observable behavior and correctness?
6. What security issues should reviewers look for?
7. Why are automated formatting tools useful?
8. What information should a pull request description contain?
9. What is the difference between approval and a request for changes?
10. Why should feedback be constructive?
11. Can automated tests replace human code review?
12. Why should performance and database queries be reviewed?

### 🖆 Answers

1. Code review improves correctness, maintainability, security, and consistency before changes are integrated.
2. Self-review is performed by the author; peer review is performed by another developer.
3. Focused changes are easier to understand, test, discuss, and merge.
4. The problem, requirements, acceptance criteria, and relevant system context.
5. They ensure the implementation delivers the intended behavior without unnecessary coupling to internal details.
6. Injection vulnerabilities, authorization flaws, exposed secrets, unsafe data handling, and vulnerable dependencies.
7. They enforce consistent formatting and reduce unnecessary review discussions.
8. A summary, problem statement, implementation details, testing, and important compatibility or deployment considerations.
9. Approval indicates acceptance; requesting changes means important issues must be resolved.
10. Constructive feedback improves the code while maintaining productive collaboration.
11. No. Automated checks complement human judgment but cannot fully evaluate design and contextual trade-offs.
12. Changes can introduce expensive queries, inefficient algorithms, and excessive resource consumption.

# 🗁 Key Takeaways

* Code review is a collaborative software quality practice.
* Review requirements before evaluating implementation details.
* Prioritize correctness, security, reliability, and maintainability.
* Keep pull requests focused and understandable.
* Review tests, documentation, and configuration alongside source code.
* Examine boundary conditions and failure behavior.
* Evaluate database operations and performance risks.
* Use automation for repeatable quality checks.
* Provide clear, actionable, respectful feedback.
* Treat code review as knowledge sharing, not merely an approval step.

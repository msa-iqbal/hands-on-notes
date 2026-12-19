# Code Review Basics

Code review is the systematic examination of source code by one or more developers other than the original author, or by the author during self-review, before or after changes are integrated into a software project.

The primary purpose is to evaluate whether a code change is correct, understandable, maintainable, secure, and consistent with the project's engineering standards.

Code review is an essential software engineering practice. It helps teams detect defects early, improve implementation quality, share technical knowledge, and maintain a consistent codebase.

# 🗁 Learning Objectives

After completing this document, you should be able to:

* Explain what code review is and why development teams use it.
* Identify the responsibilities of authors and reviewers.
* Understand common code review approaches.
* Evaluate code changes using engineering quality attributes.
* Distinguish code review from testing and static analysis.
* Recognize common code review mistakes.
* Apply a structured approach to reviewing code.

# 🗁 What Is Code Review?

Code review is a quality assurance activity in which developers examine proposed code changes to identify problems and provide feedback before those changes become part of the shared codebase.

It commonly happens through a pull request (PR) or merge request (MR).

A typical example:

1. A developer creates a feature branch.
2. The developer implements a change.
3. The developer creates a pull request.
4. Other developers inspect the changes.
5. Reviewers provide comments or request modifications.
6. The author updates the implementation.
7. Reviewers approve the changes.
8. The changes are merged into the target branch.

Code review is not simply checking whether code works. It also evaluates whether the implementation is appropriate for the project's long-term needs.

# 🗁 Primary Goals of Code Review

**Defect detection**

Identify potential bugs, incorrect assumptions, missing conditions, and unexpected behavior before the code reaches production.

**Maintainability**

Ensure that code is understandable, organized, and reasonably easy to modify.

**Security**

Identify insecure practices, such as improper authorization checks, unsafe input handling, exposed credentials, and vulnerable data processing.

**Knowledge sharing**

Help developers understand unfamiliar parts of the system and learn from alternative implementation approaches.

**Consistency**

Maintain shared conventions for naming, architecture, error handling, testing, and documentation.

**Architectural integrity**

Ensure that changes follow established architectural boundaries and do not introduce unnecessary coupling.

# 🗁 Benefits of Code Review

| Benefit | Description |
|---|---|
| Early defect detection | Finds implementation problems before integration or production |
| Improved readability | Encourages understandable and maintainable code |
| Security improvement | Identifies security weaknesses and unsafe assumptions |
| Knowledge distribution | Shares domain and technical knowledge across the team |
| Consistency | Encourages common engineering conventions |
| Reduced maintenance cost | Prevents avoidable technical debt |
| Better collaboration | Encourages discussion and shared ownership |
| Architectural protection | Helps preserve system boundaries and design decisions |

Code review does not guarantee defect-free software. Its effectiveness depends on reviewer knowledge, review depth, change complexity, and the quality of the review process.

# 🗁 Roles and Responsibilities

**Author**

The author is the developer responsible for the proposed changes.

Responsibilities include:

* Understanding the requirements.
* Implementing the change.
* Writing or updating relevant tests.
* Performing self-review before requesting feedback.
* Providing a clear pull request description.
* Explaining important design decisions.
* Responding to reviewer feedback.
* Updating the implementation when necessary.

**Reviewer**

The reviewer evaluates the proposed changes independently.

Responsibilities include:

* Understanding the purpose and scope of the change.
* Checking functional correctness.
* Identifying potential defects and risks.
* Evaluating tests and documentation.
* Considering maintainability and architectural consistency.
* Providing clear and constructive feedback.
* Approving or requesting changes based on project standards.

**Maintainer**

A maintainer oversees the long-term health of a repository or project.

Responsibilities may include:

* Enforcing contribution standards.
* Approving changes to critical components.
* Maintaining architectural consistency.
* Resolving disagreements.
* Managing repository permissions and branch protection.

**Technical Lead or Architect**

A technical lead or architect may review changes that affect system design, infrastructure, security boundaries, or important architectural decisions.

**QA and Security Specialists**

Depending on the project, QA engineers and security specialists may participate in reviews involving complex testing requirements, sensitive data, authentication, authorization, or security-critical functionality.

# 🗁 Types of Code Review

**Self-review**

The author examines their own changes before requesting review.

It helps identify obvious problems, unnecessary modifications, debugging code, missing tests, and accidental changes.

**Peer review**

One or more developers examine another developer's implementation.

This is one of the most common approaches in collaborative software development.

**Pair programming**

Two developers work together on the same implementation, usually with one writing code and the other reviewing and discussing it continuously.

**Formal inspection**

A structured review process involving defined roles, preparation, review sessions, defect recording, and follow-up activities.

Formal inspections are particularly useful in regulated or safety-critical environments.

**Asynchronous pull request review**

Developers review changes independently through repository platforms such as GitHub, GitLab, or Bitbucket.

This approach supports distributed teams and allows reviewers to provide feedback without being available simultaneously.

# 🗁 Core Principles of Effective Code Review

**Understand the context first**

Read the requirements, issue description, pull request summary, and relevant architectural documentation before examining implementation details.

A technically valid implementation may still solve the wrong problem.

**Keep changes focused**

Smaller changes are generally easier to understand and review.

A pull request should ideally address one coherent task rather than combine unrelated modifications.

**Prioritize correctness**

Review functional behavior before focusing on formatting or stylistic preferences.

A naming inconsistency is less important than an authorization vulnerability or incorrect business calculation.

**Review risk, not just line count**

A small change to authentication logic may require more attention than a large change involving generated files.

**Evaluate the complete change**

Review more than the main source file. Consider:

* Tests
* Configuration
* Database migrations
* API contracts
* Dependency changes
* Documentation
* Deployment configuration
* Monitoring and logging

**Provide constructive feedback**

Comments should explain the problem, its impact, and where appropriate, a possible improvement.

**Avoid personal criticism**

Review the implementation rather than the developer.

**Verify assumptions**

Do not assume that a function, dependency, API, or database operation behaves in a particular way without checking its actual contract.

# 🗁 What Should Reviewers Examine?

| Review Area | Questions to Ask |
|---|---|
| Functional correctness | Does the implementation satisfy the requirements? |
| Edge cases | What happens with empty, invalid, or unexpected inputs? |
| Error handling | Are failures handled appropriately? |
| Security | Are authentication, authorization, and input validation correct? |
| Performance | Could the implementation create unnecessary resource consumption? |
| Architecture | Does the change respect existing system boundaries? |
| API compatibility | Could existing consumers break? |
| Database | Are queries, indexes, constraints, and migrations appropriate? |
| Testing | Are important behaviors and failure scenarios covered? |
| Observability | Are meaningful logs, metrics, and traces available where needed? |
| Documentation | Are relevant instructions and contracts updated? |
| Maintainability | Can another developer understand and modify the code? |

Not every change requires the same level of scrutiny. Review depth should reflect the potential impact of failure.

# 🗁 Code Review Process

A typical pull request review follows this workflow:

```mermaid
flowchart TD
    A["Requirement or Issue"] --> B["Author Implements Change"]
    B --> C["Author Performs Self-Review"]
    C --> D["Create Pull Request"]
    D --> E["Reviewer Examines Changes"]
    E --> F{"Problems Found?"}
    F -->|Yes| G["Provide Review Feedback"]
    G --> H["Author Updates Code"]
    H --> E
    F -->|No| I["Approve Pull Request"]
    I --> J["Merge Changes"]
    J --> K["Monitor Integrated Change"]
```

The workflow may differ between organizations. Some teams require multiple approvals, automated quality checks, or additional security reviews before merging.

# 🗁 Code Review vs Testing vs Static Analysis

These practices complement one another, but they serve different purposes.

| Practice | Primary Purpose | Example |
|---|---|---|
| Code review | Human examination of implementation and design | Identifying incorrect business logic |
| Unit testing | Verifying individual units of behavior | Checking a function's output |
| Integration testing | Verifying interactions between components | Testing database repository behavior |
| End-to-end testing | Verifying complete user workflows | Completing an order through an application |
| Static analysis | Automatically identifying code problems | Detecting unused variables or unsafe patterns |

Testing demonstrates behavior under selected conditions. Static analysis detects patterns that tools are configured to recognize. Code review adds human reasoning about requirements, design, assumptions, and maintainability.

A strong engineering workflow uses all three where appropriate.

# 🗁 Practical Example: Reviewing TypeScript Code

Consider a function responsible for calculating an order total.

**Initial implementation**

```typescript
interface OrderItem {
  price: number;
  quantity: number;
}

function calculateTotal(items: OrderItem[]): number {
  let total = 0;

  for (const item of items) {
    total += item.price * item.quantity;
  }

  return total;
}
```

At first glance, the implementation appears straightforward. However, a reviewer should investigate its assumptions.

Potential problems:

* Negative prices are accepted.
* Negative quantities are accepted.
* `NaN` values can produce invalid results.
* Infinite values are not rejected.
* An empty order returns zero without an explicit business decision.

**Reviewer feedback**

> The calculation assumes that every price and quantity is valid. Could we validate these values before calculating the total? Negative quantities or non-finite numbers could produce incorrect order amounts.

**Improved implementation**

```typescript
interface OrderItem {
  price: number;
  quantity: number;
}

function calculateTotal(items: OrderItem[]): number {
  if (items.length === 0) {
    throw new Error("An order must contain at least one item.");
  }

  let total = 0;

  for (const item of items) {
    if (!Number.isFinite(item.price) || item.price < 0) {
      throw new Error("Item price must be a non-negative finite number.");
    }

    if (!Number.isInteger(item.quantity) || item.quantity <= 0) {
      throw new Error("Item quantity must be a positive integer.");
    }

    total += item.price * item.quantity;
  }

  if (!Number.isFinite(total)) {
    throw new Error("Order total is outside the supported numeric range.");
  }

  return total;
}
```

**Additional review considerations**

The improved implementation handles several invalid inputs, but a complete review should also ask:

* Is an empty order actually invalid according to the business requirements?
* Should prices use integer minor currency units rather than floating-point arithmetic?
* Are currency and tax calculations handled elsewhere?
* Should validation errors use domain-specific error classes?
* Are these validation scenarios covered by automated tests?

This demonstrates an important principle: code review evaluates both implementation details and the assumptions behind them.

# 🗁 Risk-Based Code Review

Review effort should be proportional to the consequences of a defect.

| Change Type | Suggested Review Focus |
|---|---|
| Documentation update | Accuracy, clarity, and completeness |
| UI styling change | Visual behavior and accessibility |
| Business logic change | Requirements, calculations, and edge cases |
| Database migration | Data integrity, rollback, and performance |
| Authentication change | Identity verification and session handling |
| Authorization change | Access boundaries and privilege escalation |
| Payment processing | Monetary accuracy, idempotency, and transaction safety |
| Infrastructure change | Availability, security, and deployment impact |

A change that affects sensitive data, financial transactions, or system availability deserves deeper review and potentially specialist approval.

# 🗁 Common Code Review Anti-Patterns

**Rubber-stamp approval**

Approving changes without examining them properly.

This creates the appearance of quality control without providing meaningful protection.

**Nitpicking**

Focusing excessively on minor stylistic preferences while overlooking important correctness or design problems.

**Reviewing oversized pull requests**

Large, unrelated changes increase cognitive load and make defects harder to identify.

**Personal criticism**

Making feedback about the author instead of the code.

**Unclear feedback**

Writing comments such as "This is wrong" without explaining the problem or expected behavior.

**Reviewer overload**

Assigning too many changes to reviewers without considering their workload or expertise.

**Approval without context**

Approving a change without understanding its requirements, dependencies, or potential impact.

**Ignoring tests and documentation**

Reviewing only the implementation while overlooking missing test cases, outdated documentation, or unsafe configuration changes.

# 🗁 Practical Exercise

Imagine that a developer submits a pull request containing the following function:

```typescript
function applyDiscount(price: number, discount: number): number {
  return price - price * discount;
}
```

Perform a code review.

Consider these questions:

* What range should `discount` support?
* Should negative prices be accepted?
* What should happen when `discount` is greater than one?
* What happens if either argument is `NaN` or `Infinity`?
* Should the result be rounded?
* Does the function need currency-specific handling?
* Which test cases should accompany this change?

Write at least three review comments that explain concrete risks and propose improvements.

# 🗁 Code Review Checklist

Before approving a change, consider the following:

**Requirements and scope**

* [ ] The change addresses the intended requirement.
* [ ] The pull request has a clear description.
* [ ] Unrelated modifications are excluded.

**Implementation**

* [ ] The logic is correct and understandable.
* [ ] Edge cases are considered.
* [ ] Errors are handled appropriately.
* [ ] Naming and organization are consistent.
* [ ] Unnecessary complexity is avoided.

**Security and performance**

* [ ] Input validation is appropriate.
* [ ] Authentication and authorization are correct where relevant.
* [ ] Sensitive information is not exposed.
* [ ] Performance implications are acceptable.

**Testing and documentation**

* [ ] Relevant tests are included or updated.
* [ ] Important failure scenarios are covered.
* [ ] Documentation is updated where necessary.
* [ ] Configuration and migration changes are reviewed.

**Review outcome**

* [ ] Feedback is clear and constructive.
* [ ] Blocking issues are resolved.
* [ ] Required automated checks have passed.
* [ ] Approval follows repository policies.

# 🗁 Knowledge Check

**What is the primary purpose of code review?**

To evaluate code changes for correctness, maintainability, security, and consistency before integration.

**Who is responsible for performing self-review?**

The author of the proposed changes.

**Why should pull requests remain focused?**

Focused changes reduce cognitive load and make implementation problems easier to identify.

**Does code review replace automated testing?**

No. Code review and automated testing complement one another.

**Should every code change receive the same review depth?**

No. Review effort should reflect complexity, risk, and potential impact.

**What makes feedback constructive?**

It identifies a specific problem, explains its impact, and provides a useful direction for improvement without criticizing the developer personally.

# 🗁 Key Takeaways

* Code review is a collaborative software quality practice.
* It improves correctness, maintainability, security, and knowledge sharing.
* Authors and reviewers have distinct but complementary responsibilities.
* Reviewers should understand the requirements before examining implementation details.
* Small, focused changes are generally easier to review.
* Correctness and risk should take priority over minor stylistic preferences.
* Tests, configuration, database migrations, and documentation are part of the review scope.
* Code review complements testing and static analysis.
* Effective feedback is specific, respectful, and actionable.
* Review depth should be proportional to the risk of the proposed change.

# 🗁 Further Learning

* GitHub documentation: Pull request reviews
* GitLab documentation: Merge request reviews
* Google's Engineering Practices: Code Review
* Microsoft's Engineering Fundamentals: Code Reviews

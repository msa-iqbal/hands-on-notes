# Giving Feedback

Giving feedback is an essential part of collaborative software development and code review. It allows reviewers to communicate problems, suggest improvements, clarify technical decisions, and help authors produce better software.

Effective feedback focuses on improving the implementation rather than judging the developer.

A good reviewer explains what needs attention, why it matters, and how the author can investigate or resolve the concern.

Poorly communicated feedback can create confusion, unnecessary disagreements, and delayed development. Clear, respectful, and actionable feedback makes code review more productive.

# 🗁 Learning Objectives

After completing this document, you should be able to:

* Understand the principles of constructive technical feedback.
* Distinguish useful feedback from unhelpful criticism.
* Write clear and actionable review comments.
* Communicate technical concerns with appropriate priority.
* Handle disagreements professionally.
* Recognize when to ask questions instead of demanding changes.
* Improve collaboration between authors and reviewers.

# 🗁 Why Feedback Matters

Code review is not only a defect-detection process. It is also a communication and learning activity.

Good feedback helps teams:

* Identify implementation problems.
* Improve code readability and maintainability.
* Prevent security and reliability issues.
* Share technical knowledge.
* Clarify requirements and assumptions.
* Encourage consistent engineering practices.
* Reduce repeated mistakes.
* Build trust between developers.

The quality of feedback directly affects the usefulness of a review.

# 🗁 Principles of Constructive Feedback

**Focus on the code, not the person**

Discuss the implementation and its consequences rather than making judgments about the developer.

Avoid:

```text
You don't understand how authentication works.
```

Prefer:

```text
This endpoint does not currently verify resource ownership.
Could we derive the user identity from the authenticated
request context before returning the profile?
```

**Be specific**

Identify the exact problem instead of making vague statements.

Avoid:

```text
This function needs improvement.
```

Prefer:

```text
This function currently handles validation, database access,
and notification delivery. Separating these responsibilities
would make the behavior easier to test and maintain.
```

**Explain the impact**

A reviewer should explain why an issue matters.

Avoid:

```text
Add validation here.
```

Prefer:

```text
The endpoint accepts an unrestricted page size. A very large
value could produce expensive database queries and excessive
memory consumption. Please enforce a reasonable maximum.
```

**Make feedback actionable**

Whenever possible, suggest a practical direction for improvement.

Avoid:

```text
This implementation is not good.
```

Prefer:

```text
Could we use a database transaction for these two updates?
If the second update fails, the first update may already have
changed the account balance.
```

**Be respectful**

Use professional language, even when the implementation contains serious defects.

**Prioritize important issues**

Do not allow minor stylistic observations to obscure correctness, security, or data integrity problems.

**Acknowledge good decisions**

Recognize useful implementation choices when they are relevant.

Example:

```text
Good use of the repository interface here. It keeps the
service independent of the database implementation.
```

# 🗁 The Anatomy of a Good Review Comment

A useful review comment generally contains three elements:

1. Observation: Identify the specific concern.
2. Impact: Explain the consequence.
3. Recommendation: Suggest what should happen next.

Example:

```text
Observation:
The database update is not awaited.

Impact:
The endpoint may return before the persistence operation
completes, and failures may not be handled correctly.

Recommendation:
Please await the update and add a test covering persistence
failure.
```

Not every comment needs all three elements explicitly. Simple issues may require only a short correction, while complex concerns need more explanation.

# 🗁 Feedback Categories

Different comments serve different purposes.

**Blocking feedback**

Identifies a problem that must be resolved before merging.

Example:

```text
[Blocking] This endpoint allows users to retrieve records
belonging to other accounts. Please enforce ownership
authorization before returning the result.
```

**Suggestion**

Recommends an improvement that is not necessarily mandatory.

Example:

```text
[Suggestion] Consider extracting this validation logic
into a shared helper because it is used by several services.
```

**Question**

Requests clarification about an implementation decision.

Example:

```text
[Question] Is the timeout intentionally different from
the other external service clients?
```

**Nitpick**

Points out a minor issue that does not affect correctness.

Example:

```text
[Nit] Could we rename this variable to make its purpose
more explicit?
```

**Praise**

Recognizes a useful implementation or design decision.

Example:

```text
Nice approach. Using an explicit result type makes the
error-handling behavior much easier to understand.
```

# 🗁 Prioritize Feedback

A review should communicate which issues matter most.

A common priority model is:

| Priority | Meaning | Example |
|---|---|---|
| P0 | Critical | Severe security compromise or major data exposure |
| P1 | High | Broken authorization or serious data corruption |
| P2 | Medium | Important functional defect |
| P3 | Low | Minor readability or maintainability concern |
| Informational | No required change | Clarification or optional observation |

The project should define its own severity criteria.

Do not assign a high priority merely because you strongly prefer a different implementation.

# 🗁 Writing Clear Review Comments

Consider the following examples.

**Example: Missing input validation**

Weak:

```text
Validate this.
```

Improved:

```text
Could we validate the requested quantity before calculating
the total? Negative quantities currently produce invalid
order values.
```

**Example: Possible SQL injection**

Weak:

```text
Security issue.
```

Improved:

```text
This query appears to interpolate user-controlled input
directly into SQL. Please use parameterized queries so the
input cannot change the query structure.
```

**Example: Missing transaction**

Weak:

```text
Use a transaction.
```

Improved:

```text
These operations update related financial records. If one
update succeeds and the next fails, the database may contain
an inconsistent state. Please consider wrapping them in a
transaction.
```

**Example: Unnecessary complexity**

Weak:

```text
This is too complicated.
```

Improved:

```text
The nested conditions make the eligibility rules difficult
to follow. Could we extract the individual conditions into
named predicates?
```

**Example: Missing tests**

Weak:

```text
Add tests.
```

Improved:

```text
Could we add tests for an expired session and an invalid
token? These are important failure paths for this endpoint.
```

# 🗁 Use Questions When Appropriate

A question is often better than a direct instruction when the reviewer lacks context.

For example:

```text
Is this operation intentionally allowed to continue when
the notification service is unavailable?
```

This allows the author to explain the design decision.

However, do not use questions to disguise a clearly identified blocking defect.

When a real security or correctness issue is present, communicate it directly.

# 🗁 Separate Requirements from Preferences

Not every alternative implementation is an improvement.

Distinguish between:

**Objective defect**

The implementation violates a requirement or creates an identifiable risk.

**Engineering improvement**

The implementation works but could be more maintainable or efficient.

**Personal preference**

The reviewer simply prefers another style or approach.

For example, choosing `map()` instead of a `for...of` loop is often a stylistic decision unless there is a concrete difference in behavior, readability, or performance.

Reviewers should avoid blocking changes solely because of personal preferences that are not part of project standards.

# 🗁 Feedback on Architecture and Design

Architectural feedback often requires more explanation than a line-level comment.

Example:

```text
This service currently depends directly on the HTTP request
object. That couples the business logic to the transport layer.

Could we pass the required user context as an explicit
argument instead? This would make the service easier to test
and reuse from background jobs.
```

When reviewing architectural decisions:

* Explain the affected boundary.
* Identify the coupling or dependency problem.
* Describe the long-term consequence.
* Suggest a suitable alternative.
* Reference relevant architecture documentation when available.

For substantial architectural concerns, a separate design discussion or architecture decision record may be more appropriate than a long inline discussion.

# 🗁 Feedback on Security Issues

Security feedback should be direct, precise, and focused on risk.

Example:

```text
[High] This handler accepts an account ID from the request
without verifying that the authenticated user owns the
account. This could expose another user's financial data.

Please enforce ownership authorization before accessing
the requested account.
```

Avoid vague security comments such as:

```text
This might be insecure.
```

Identify the trust boundary, missing control, and possible consequence.

For sensitive vulnerabilities, follow the organization's private security reporting process rather than exposing exploit details in a public discussion.

# 🗁 Feedback on Performance Issues

Performance feedback should identify the likely source of inefficiency.

Example:

```text
This loop performs one database query for every order.
With a large result set, it may create an N+1 query problem.

Could we load the related customers in one query or use
the ORM's supported eager-loading mechanism?
```

When possible, provide supporting evidence:

* Query execution plans.
* Benchmark results.
* Profiling information.
* Request traces.
* Memory measurements.

Avoid declaring code slow based only on personal assumptions.

# 🗁 Feedback on Tests

Test-related feedback should explain which behavior is not adequately verified.

Example:

```text
The current test covers successful payment processing,
but it does not cover a declined payment.

Could we add a failure-path test to verify that the order
does not incorrectly transition to the completed state?
```

Review:

* Missing test scenarios.
* Weak assertions.
* Tests coupled to implementation details.
* Unnecessary mocking.
* Flaky test behavior.
* Missing regression coverage.

# 🗁 Handling Feedback Disagreements

Technical disagreements are a normal part of code review.

A productive discussion should focus on evidence and engineering trade-offs.

Follow this approach:

1. Understand the reviewer's concern.
2. Explain the implementation decision.
3. Refer to requirements or established conventions.
4. Compare alternative approaches.
5. Discuss consequences and trade-offs.
6. Use a small experiment or benchmark when useful.
7. Involve a maintainer when a decision cannot be reached.

Example:

```text
Reviewer:
Could we use a database transaction for these operations?

Author:
The operations are intentionally independent because
the notification update is not part of the financial
transaction.

Reviewer:
That makes sense. I was concerned about partial financial
updates. Could we keep the balance changes transactional
and execute the notification after the transaction commits?

Author:
Agreed. I will update the implementation accordingly.
```

The objective is a better engineering decision, not winning an argument.

# 🗁 Feedback Delivery Methods

Code review feedback can be communicated through several channels.

**Inline comments**

Useful for specific problems associated with individual lines.

**Pull request summaries**

Useful for explaining broader architectural, security, or testing concerns.

**Review discussions**

Useful for questions requiring multiple responses.

**Pair programming sessions**

Useful for complex problems that are easier to solve collaboratively.

**Team discussions**

Useful for recurring issues or improvements to shared engineering standards.

Choose the communication method based on complexity and urgency.

# 🗁 Common Feedback Mistakes

**Vague criticism**

Comments do not identify the actual issue.

**Personal language**

Feedback attacks the developer rather than discussing the implementation.

**Excessive nitpicking**

Minor preferences receive more attention than meaningful defects.

**Unexplained demands**

Reviewers request changes without explaining the technical reason.

**Unnecessary repetition**

The same issue is reported multiple times without adding useful context.

**Overly long comments**

Simple issues are buried in unnecessary explanations.

**Sarcasm and hostile language**

The review becomes an argument instead of a technical discussion.

**Unclear severity**

The author cannot determine which comments must be addressed before merging.

# 🗁 Giving Feedback Across Experience Levels

Reviewers should adapt explanations to the context without lowering technical standards.

**Junior developers**

* Explain unfamiliar concepts.
* Provide relevant examples.
* Distinguish required changes from optional improvements.
* Encourage questions.
* Avoid overwhelming the author with unrelated feedback.

**Experienced developers**

* Focus on technical correctness and trade-offs.
* Discuss architectural implications.
* Reference project conventions.
* Avoid overexplaining familiar concepts.

**Cross-team contributors**

* Provide relevant system context.
* Link architecture or API documentation.
* Explain ownership boundaries.
* Clarify deployment and compatibility expectations.

The objective is to make feedback understandable and useful to its recipient.

# 🗁 Feedback Templates

These templates can help standardize review comments.

**Blocking issue**

```text
[Blocking] This implementation currently __________.

The impact is __________.

Please update it to __________ before merging.
```

**Suggestion**

```text
[Suggestion] Consider __________.

This could improve __________.

The current implementation is functional, but this
alternative may be easier to maintain.
```

**Question**

```text
[Question] Could you clarify why __________?

I want to understand whether this behavior is intentional
or whether another approach would better satisfy the requirement.
```

**Test coverage**

```text
Could we add a test for __________?

This scenario is important because __________.
```

**Security concern**

```text
[High] This operation currently __________.

It may allow __________.

Please enforce __________ before this operation proceeds.
```

# 🗁 Practical Exercise

Review the following implementation:

```typescript
async function deleteUser(userId: string) {
  await db.user.delete({
    where: { id: userId }
  });

  await emailService.send(
    "admin@example.com",
    `User ${userId} deleted`
  );

  return {
    success: true
  };
}
```

Identify at least four review concerns.

Consider:

* Is the caller authorized to delete the user?
* What happens if the user does not exist?
* What happens if email delivery fails?
* Is the deletion operation auditable?
* Should deletion and notification be coupled?
* Are there related records or retention requirements?
* Could the operation require a transaction or an outbox pattern?

Write one blocking comment, one question, and one suggestion.

Make each comment specific, explain its impact, and provide a useful next step.

# 🗁 Knowledge Check

**What are the three main elements of an effective review comment?**

Observation, impact, and recommendation.

**Why should reviewers focus on the code rather than the developer?**

Because technical feedback should improve the implementation without turning review into personal criticism.

**When should a reviewer ask a question instead of requesting a change?**

When important context is missing or the reviewer's understanding of the design decision is incomplete.

**Should a personal coding preference block a pull request?**

No. A change should be blocked for objective defects, significant risks, or violations of agreed engineering standards.

**Why should security feedback be direct?**

Because unclear security comments may prevent authors from understanding and addressing important vulnerabilities.

**How should a technical disagreement be resolved?**

Through evidence, requirements, engineering trade-offs, experiments where useful, and escalation to an appropriate maintainer when necessary.

# 🗁 Key Takeaways

* Good feedback improves both software quality and team collaboration.
* Review comments should be specific, respectful, and actionable.
* Explain the impact of an issue rather than simply demanding a change.
* Distinguish blocking defects from suggestions and personal preferences.
* Use questions when context is missing.
* Prioritize security, correctness, and data integrity.
* Support performance claims with evidence where possible.
* Handle disagreements through technical discussion.
* Adapt explanations to the recipient's experience and context.
* The goal of feedback is to improve the implementation, not to criticize its author.

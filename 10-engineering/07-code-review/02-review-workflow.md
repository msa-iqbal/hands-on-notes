# Code Review Workflow

A code review workflow is a structured sequence of activities that developers follow to submit, examine, improve, approve, and integrate code changes.

A well-defined workflow makes code reviews predictable, efficient, and consistent. It also ensures that important quality checks are completed before changes become part of the shared codebase.

Most modern development teams use pull requests (PRs) or merge requests (MRs) to coordinate this process.

# 🗁 Learning Objectives

After completing this document, you should be able to:

* Explain the stages of a code review workflow.
* Prepare changes for review.
* Create effective pull requests.
* Understand reviewer responsibilities and approval states.
* Manage review comments and requested changes.
* Integrate automated checks into the review process.
* Handle conflicts and review disagreements.
* Apply workflow improvements to collaborative development.

# 🗁 Overview of the Code Review Workflow

A typical code review workflow consists of these stages:

* Requirement analysis
* Branch creation
* Implementation
* Local verification
* Self-review
* Pull request creation
* Reviewer assignment
* Automated quality checks
* Human review
* Feedback resolution
* Approval
* Merge and post-merge verification

# 🗁 Workflow Architecture

```mermaid
flowchart TD
    A["Understand Requirement"] --> B["Create Feature Branch"]
    B --> C["Implement Changes"]
    C --> D["Run Local Tests"]
    D --> E["Perform Self-Review"]
    E --> F{"Ready for Review?"}
    F -->|No| C
    F -->|Yes| G["Create Pull Request"]
    G --> H["Assign Reviewers"]
    H --> I["Run Automated Checks"]
    I --> J{"Checks Passed?"}
    J -->|No| K["Fix CI Failures"]
    K --> I
    J -->|Yes| L["Human Code Review"]
    L --> M{"Changes Requested?"}
    M -->|Yes| N["Update Implementation"]
    N --> I
    M -->|No| O["Approve Pull Request"]
    O --> P["Merge Changes"]
    P --> Q["Post-Merge Verification"]
```

# 🗁 Requirement Analysis

Before writing code, understand what needs to change.

Identify:

* The problem being solved.
* Expected application behavior.
* Functional requirements.
* Non-functional requirements.
* Relevant system components.
* Dependencies and integration points.
* Potential security and performance implications.
* Acceptance criteria.

For example, consider a requirement:

> Add an endpoint that allows authenticated users to retrieve their own profile.

Before implementation, clarify:

* Which authentication mechanism is used?
* How is the current user identified?
* Which profile fields are publicly accessible?
* Can administrators retrieve other users' profiles?
* What should happen when the account does not exist?
* Are rate limits or audit logs required?

Clear requirements help reviewers evaluate whether the implementation solves the correct problem.

# 🗁 Create a Feature Branch

Developers should normally implement changes in a dedicated branch rather than directly modifying the main integration branch.

Example:

```bash
git switch main
git pull origin main
git switch -c feature/user-profile-endpoint
```

A branch isolates the proposed change and provides a convenient unit for review.

Common branch naming conventions:

```text
feature/user-profile-endpoint
bugfix/incorrect-order-total
refactor/payment-service
hotfix/session-validation
docs/api-authentication
```

The exact naming convention should follow repository standards.

# 🗁 Implement the Changes

Implement the requirement while keeping the change focused.

Good implementation practices include:

* Follow existing architecture and coding conventions.
* Avoid unrelated modifications.
* Write small, understandable functions.
* Handle expected errors.
* Validate untrusted input.
* Avoid exposing sensitive information.
* Add or update automated tests.
* Update documentation when necessary.

Avoid mixing unrelated refactoring, dependency upgrades, formatting changes, and feature development into one pull request unless they are genuinely required together.

# 🗁 Run Local Verification

Before requesting review, verify that the implementation works as expected.

Typical checks include:

**Run automated tests**

```bash
npm test
```

**Run linting**

```bash
npm run lint
```

**Run type checking**

```bash
npx tsc --noEmit
```

**Build the application**

```bash
npm run build
```

**Inspect the Git changes**

```bash
git status
git diff
git diff --check
```

These commands are examples for a Node.js and TypeScript project. Actual commands depend on the repository's tooling.

Local verification reduces avoidable review cycles.

# 🗁 Perform Self-Review

Self-review is the author's final inspection before submitting changes.

Review the complete diff rather than relying only on memory of what was implemented.

Check for:

* Debugging statements.
* Unused imports and variables.
* Accidental file modifications.
* Hardcoded secrets or credentials.
* Incorrect error messages.
* Missing validation.
* Missing tests.
* Unnecessary dependencies.
* Incomplete documentation.
* Inconsistent naming.
* Unexpected API changes.

Useful Git commands:

```bash
git diff
git diff --stat
git diff --check
git status --short
```

A useful self-review question is:

> If another developer saw this change without knowing my implementation process, would they understand what changed and why?

# 🗁 Create a Pull Request

After local verification, push the feature branch and create a pull request.

```bash
git push -u origin feature/user-profile-endpoint
```

A pull request should provide enough information for reviewers to understand the change without repeatedly asking the author for context.

# 🗁 Pull Request Description

A good pull request description usually contains:

**Title**

A concise explanation of the change.

Example:

```text
feat: add authenticated user profile endpoint
```

**Summary**

Explain what changed and why.

**Related issue**

Link the issue, task, or requirement associated with the change.

**Implementation details**

Describe important technical decisions, architectural changes, or dependencies.

**Testing**

Explain which tests and verification commands were executed.

**Screenshots or recordings**

Include visual evidence when the change affects user interfaces.

**Risk and deployment notes**

Mention migrations, configuration changes, compatibility concerns, and deployment requirements.

Example template:

```markdown
## Summary

Adds an authenticated endpoint for retrieving the current user's profile.

## Related Issue

Closes #123

## Changes

- Adds GET /api/users/me.
- Uses the authenticated user identity.
- Returns the permitted profile fields.
- Adds unit and integration tests.

## Testing

- npm test
- npm run lint
- npm run build

## Risks

No database migration is required.

## Screenshots

Not applicable.
```

# 🗁 Assign Reviewers

Assign reviewers who understand the affected components or have relevant technical expertise.

Consider:

* Code ownership.
* Domain knowledge.
* Architectural responsibility.
* Security expertise.
* Database expertise.
* Current reviewer workload.

Avoid assigning reviewers only because they are available. A reviewer should have enough context to evaluate the proposed changes.

For critical changes, the repository may require multiple approvals or approval from designated code owners.

# 🗁 Automated Quality Checks

Most development teams integrate automated checks into their pull request workflow.

These checks are commonly executed through Continuous Integration (CI).

Typical checks include:

| Check | Purpose |
|---|---|
| Build | Confirms that the application can be built |
| Unit tests | Verifies individual units of behavior |
| Integration tests | Verifies interactions between components |
| Linting | Detects style and code-quality problems |
| Type checking | Detects type-related errors |
| Security scanning | Identifies known vulnerabilities and unsafe patterns |
| Dependency scanning | Detects vulnerable dependencies |
| Coverage checks | Measures test coverage against configured thresholds |
| Formatting | Enforces consistent source formatting |

Example GitHub Actions workflow:

```yaml
name: Pull Request Checks

on:
  pull_request:
    branches:
      - main

jobs:
  quality-checks:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: npm

      - name: Install dependencies
        run: npm ci

      - name: Run lint
        run: npm run lint

      - name: Run tests
        run: npm test

      - name: Build application
        run: npm run build
```

The workflow should use versions and configurations approved by the project. Production repositories should also apply their dependency update and supply-chain security policies.

# 🗁 Human Review

After automated checks pass, reviewers examine the proposed changes.

A reviewer should:

* Read the pull request description.
* Understand the requirement.
* Examine the complete diff.
* Evaluate correctness and edge cases.
* Check security-sensitive operations.
* Inspect tests and documentation.
* Identify architectural concerns.
* Ask questions where context is missing.
* Provide actionable feedback.

A review should not be reduced to checking whether automated checks passed. CI cannot fully evaluate business intent, design quality, or every possible system-level consequence.

# 🗁 Review Comment Categories

Review comments should communicate the importance and nature of the issue.

Common categories include:

**Blocking issue**

A problem that must be resolved before merging.

Example:

```text
[Blocking] This endpoint returns another user's profile
when a user identifier is supplied. Please derive the
identity from the authenticated session.
```

**Suggestion**

An improvement that is useful but may not be mandatory.

```text
[Suggestion] Consider extracting this validation logic
into a reusable helper because the same rule is used
by several endpoints.
```

**Question**

A request for clarification.

```text
[Question] Is this timeout intentionally different
from the other service clients?
```

**Nitpick**

A minor style or readability observation.

```text
[Nit] The variable name could be more descriptive.
```

Some teams use labels such as `[P0]`, `[P1]`, `[P2]`, and `[P3]` to communicate severity. Their exact meanings should be defined by the project.

# 🗁 Respond to Review Feedback

The author should examine every comment carefully.

A typical response process:

1. Read the review comment.
2. Understand the underlying concern.
3. Determine whether the feedback is valid.
4. Update the implementation when necessary.
5. Add or modify tests.
6. Run the relevant verification checks.
7. Push the updated commits.
8. Reply to the reviewer with a concise explanation.
9. Request another review when appropriate.

Example response:

```text
Reviewer:
The endpoint should not accept a user ID from the request.
It should use the authenticated user's identity.

Author:
Updated the endpoint to derive the user ID from the
authentication context. Added a test verifying that
a client cannot request another user's profile.
```

Avoid treating review feedback as a personal disagreement. The goal is to improve the implementation.

# 🗁 Update the Pull Request

After making requested changes:

```bash
git add .
git commit -m "fix: use authenticated user identity"
git push
```

The existing pull request normally updates automatically when new commits are pushed to its source branch.

Depending on repository settings, previously submitted approvals may become stale after new commits.

Reviewers should inspect the updated changes and confirm that their concerns have been resolved.

# 🗁 Resolve Review Comments

Review comments should be resolved when the discussion has reached an appropriate conclusion.

A comment can be resolved when:

* The requested change has been implemented.
* The concern has been addressed with a valid explanation.
* The reviewer confirms that the issue is no longer relevant.

Do not resolve blocking discussions merely to make the pull request appear complete.

Unresolved discussions may indicate outstanding work or a disagreement that requires a decision.

# 🗁 Handle Review Disagreements

Technical disagreements are normal in software engineering.

Examples include:

* Choosing between inheritance and composition.
* Selecting an abstraction boundary.
* Deciding whether a helper should be shared.
* Choosing a database access strategy.
* Balancing performance against maintainability.

A productive disagreement process:

1. Explain the technical concern.
2. Refer to requirements or engineering standards.
3. Compare the alternatives.
4. Discuss trade-offs.
5. Use a small experiment or benchmark when useful.
6. Involve a maintainer or technical lead when necessary.
7. Document significant architectural decisions.

Avoid prolonged debates about personal preferences when the existing implementation already satisfies project requirements.

# 🗁 Approval and Merge

A pull request can be approved when:

* The implementation satisfies the requirement.
* Blocking review comments are resolved.
* Required automated checks pass.
* Required approvals are obtained.
* Repository policies are satisfied.

Common merge strategies include:

**Merge commit**

Preserves the branch history and creates a merge commit.

**Squash and merge**

Combines the pull request's commits into one commit on the target branch.

**Rebase and merge**

Replays commits onto the target branch without creating a merge commit.

The appropriate strategy depends on repository history conventions and team preferences.

# 🗁 Post-Merge Verification

Merging is not necessarily the end of the workflow.

After integration, teams may need to:

* Verify deployment pipelines.
* Run post-merge tests.
* Monitor application health.
* Check logs and error rates.
* Validate database migrations.
* Confirm that the feature works in the target environment.
* Roll back or disable the change if a serious issue occurs.

For high-risk changes, use progressive delivery techniques such as canary deployments or feature flags.

# 🗁 Pull Request States

A pull request commonly moves through several states.

| State | Meaning |
|---|---|
| Draft | Work is still in progress |
| Open | Ready for review |
| Review requested | Reviewers have been assigned |
| Changes requested | Author must address review feedback |
| Approved | Required reviewers have approved |
| Checks pending | Automated checks are still running |
| Checks failed | One or more required checks failed |
| Merged | Changes have been integrated |
| Closed | Pull request closed without merging |

Exact state names and behavior vary between repository platforms.

# 🗁 Review Workflow in GitHub

A typical GitHub workflow:

1. Create a feature branch.
2. Commit and push changes.
3. Open a pull request.
4. Add a title and description.
5. Assign reviewers.
6. Wait for automated checks.
7. Review comments and requested changes.
8. Push fixes.
9. Obtain required approvals.
10. Merge the pull request.

Useful GitHub features include:

* Pull request reviews.
* Draft pull requests.
* Suggested changes.
* Review assignments.
* Required status checks.
* Branch protection rules.
* CODEOWNERS.
* Conversation resolution requirements.

# 🗁 Review Workflow in GitLab

A typical GitLab workflow uses merge requests.

It includes:

* Creating a source branch.
* Opening a merge request.
* Assigning reviewers.
* Running GitLab CI/CD pipelines.
* Reviewing inline discussions.
* Updating the source branch.
* Obtaining approvals.
* Merging after required checks pass.

GitLab also supports approval rules, protected branches, and merge request policies.

# 🗁 Common Workflow Problems

| Problem | Impact | Improvement |
|---|---|---|
| Large pull requests | Difficult and slow reviews | Break work into focused changes |
| Missing descriptions | Reviewers lack context | Use a consistent PR template |
| Slow reviews | Delayed integration | Set review response expectations |
| Repeated CI failures | Wasted review time | Improve local verification |
| Unclear ownership | Reviews are delayed | Define code ownership |
| Too many reviewers | Conflicting feedback | Assign appropriate reviewers |
| Missing tests | Reduced confidence | Include tests with implementation |
| Stale branches | Merge conflicts | Keep branches reasonably updated |
| Unresolved discussions | Unclear completion state | Track and resolve review threads |

# 🗁 Workflow Optimization

A good code review process should maintain quality without creating unnecessary delays.

Useful improvements include:

**Establish review service-level expectations**

Define reasonable expectations for initial review and follow-up responses.

**Keep pull requests small**

Split large changes into logical, independently reviewable units.

**Automate repetitive checks**

Use CI for formatting, linting, testing, type checking, and security scanning.

**Use pull request templates**

Ensure authors provide requirements, implementation details, and testing evidence.

**Define code ownership**

Assign reviews based on expertise and component responsibility.

**Document engineering decisions**

Record important architectural decisions to reduce repeated discussions.

**Avoid unnecessary approval requirements**

Approval policies should reflect the risk and ownership of the affected components.

# 🗁 Practical Exercise

Create a sample feature branch and simulate a complete pull request workflow.

Use the following tasks:

* [ ] Create a feature branch.
* [ ] Implement a small feature.
* [ ] Add relevant automated tests.
* [ ] Run linting and type checking.
* [ ] Inspect the Git diff.
* [ ] Write a meaningful pull request description.
* [ ] Request review from another developer.
* [ ] Add a review comment identifying an improvement.
* [ ] Update the implementation.
* [ ] Run the verification checks again.
* [ ] Approve and merge the pull request.
* [ ] Verify the integrated change.

If working alone, use a second test branch or a practice repository to simulate reviewer feedback.

# 🗁 Knowledge Check

**Why should developers perform self-review before opening a pull request?**

To catch obvious defects, unnecessary changes, missing tests, and incomplete implementation details before involving reviewers.

**What is the purpose of a pull request description?**

It provides context about the problem, implementation, testing, and risks so reviewers can evaluate the change effectively.

**What happens when automated checks fail?**

The author should investigate and fix the failures before the pull request satisfies the required merge conditions.

**Should every review comment result in a code change?**

No. Some comments are questions or optional suggestions. The author and reviewer should establish whether a change is necessary.

**When should a pull request be merged?**

When required reviews, checks, approvals, and repository policies have been satisfied.

**Why is post-merge verification important?**

Because integration and deployment can expose problems that were not visible during local development or isolated review.

# 🗁 Key Takeaways

* A code review workflow provides a repeatable process for evaluating software changes.
* Requirement analysis and focused implementation make reviews more effective.
* Authors should perform local verification and self-review before requesting feedback.
* Pull requests should clearly explain the purpose, implementation, and testing of a change.
* Automated CI checks complement human review.
* Review feedback should be addressed through a clear discussion and update process.
* Approval and merging should follow repository policies.
* Post-merge verification helps detect integration and deployment problems.
* Workflow improvements should reduce delays without compromising software quality.

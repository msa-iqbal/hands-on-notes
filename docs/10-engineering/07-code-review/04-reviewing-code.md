# Reviewing Code

Reviewing code is the practical process of examining another developer's implementation to determine whether it satisfies requirements and meets the project's quality standards.

A good reviewer does more than read individual lines. They understand the change's purpose, trace its behavior, investigate assumptions, evaluate potential risks, and provide feedback that helps improve the implementation.

Effective code review requires technical knowledge, analytical thinking, attention to detail, and constructive communication.

# 🗁 Learning Objectives

After completing this document, you should be able to:

* Understand how to approach an unfamiliar code change.
* Examine code systematically from requirements to implementation details.
* Identify functional defects and design problems.
* Trace execution paths and dependencies.
* Evaluate tests, error handling, and security.
* Use debugging and development tools during review.
* Write actionable review comments.
* Make informed review decisions.

# 🗁 Understand the Change Before Reading the Code

The first step is understanding what the author intends to accomplish.

Start by examining:

* Pull request title.
* Pull request description.
* Related issue or requirement.
* Acceptance criteria.
* Linked documentation.
* Relevant architecture decisions.
* Previous discussions about the implementation.

Ask yourself:

* What problem does this change solve?
* Why is the change necessary?
* Which components are affected?
* What behavior should change?
* What existing behavior must remain unchanged?
* What are the possible failure scenarios?

A reviewer who does not understand the intended behavior cannot reliably determine whether the implementation is correct.

# 🗁 Review the Pull Request Structure

Before examining individual lines, inspect the overall change.

Useful Git commands:

```bash
git status
git diff --stat
git diff --name-only
git diff --check
```

To compare the current branch against the target branch:

```bash
git diff main...HEAD
```

To inspect the complete patch:

```bash
git diff main...HEAD -- .
```

Examine:

* Number of modified files.
* New files.
* Deleted files.
* Renamed files.
* Configuration changes.
* Dependency changes.
* Database migrations.
* Generated files.
* Test modifications.

This overview helps identify the scope and potential impact of the change.

# 🗁 Review in Layers

A systematic review should proceed from broad concerns to implementation details.

**Layer: Requirements**

Verify that the change addresses the intended requirement and does not introduce unrelated behavior.

**Layer: Architecture**

Understand where the new functionality belongs and whether the implementation respects component boundaries.

**Layer: Functional behavior**

Trace the main execution paths and verify business logic.

**Layer: Error handling**

Inspect failure scenarios, invalid input, resource cleanup, and exception propagation.

**Layer: Security**

Evaluate authentication, authorization, data exposure, and trust boundaries.

**Layer: Performance**

Look for unnecessary database queries, expensive operations, memory problems, and inefficient network interactions.

**Layer: Tests and documentation**

Check whether the change includes appropriate tests and updates relevant documentation.

# 🗁 Examine the Diff Carefully

A diff shows the differences between two versions of a file.

For example:

```diff
 function getUser(id: string) {
-  return db.users.findById(id);
+  return db.users.findById(id);
 }
```

This particular example shows no actual textual change and illustrates why reviewing the real diff matters: reviewers should focus on the changes rather than assume that every displayed file contains meaningful modifications.

When examining a real diff:

* Read surrounding code, not only changed lines.
* Understand why removed code was removed.
* Check whether new behavior affects existing callers.
* Inspect related interfaces and types.
* Look for incomplete implementation.
* Follow data through relevant functions.
* Check whether comments and documentation remain accurate.

Do not assume that unchanged code is automatically correct. Existing behavior may be affected by a new call site or changed contract.

# 🗁 Trace the Execution Flow

Understanding execution flow is essential when reviewing code involving multiple functions, services, or layers.

Consider this example:

```typescript
async function createOrder(input: CreateOrderInput) {
  const customer = await customerService.findById(
    input.customerId
  );

  const order = await orderService.create({
    customerId: customer.id,
    items: input.items
  });

  await notificationService.sendOrderConfirmation(order);

  return order;
}
```

A reviewer should investigate:

* How is `customerId` validated?
* What happens if the customer does not exist?
* Is the customer authorized to create the order?
* Are the order items validated?
* Does order creation run inside a transaction?
* What happens if notification delivery fails?
* Can a duplicate request create duplicate orders?
* Is the order returned only after successful persistence?

The goal is to understand the behavior of the entire operation, not just whether each individual function looks reasonable.

# 🗁 Follow Data Flow

Data flow analysis helps reviewers identify where information originates, how it is transformed, and where it is stored or exposed.

Typical stages include:

1. Data enters the system.
2. Input is validated.
3. Data is transformed.
4. Business rules are applied.
5. Data is persisted or transmitted.
6. Results are returned or displayed.

Example:

```mermaid
flowchart TD
    A["HTTP Request"] --> B["Input Validation"]
    B --> C["Authentication Context"]
    C --> D["Authorization Check"]
    D --> E["Business Logic"]
    E --> F["Database Operation"]
    F --> G["Response Mapping"]
    G --> H["HTTP Response"]
```

At each stage, ask:

* Is the data trusted?
* Is validation sufficient?
* Can unauthorized information enter the flow?
* Are sensitive fields removed before output?
* Are transformations correct?
* Are failures handled safely?

# 🗁 Review Functions and Methods

When examining a function, evaluate its purpose, contract, complexity, and side effects.

Questions to ask:

* Does the function have a clear responsibility?
* Does its name describe its behavior?
* Are parameters appropriate?
* Is the return type meaningful?
* Are invalid inputs handled?
* Are side effects intentional?
* Does it mutate shared state?
* Is the function unnecessarily complex?
* Can its behavior be tested independently?

Example of unclear implementation:

```typescript
function process(data: any) {
  return data.value * 1.15;
}
```

Potential problems:

* The name does not communicate the operation.
* The input type is unrestricted.
* The meaning of `1.15` is unclear.
* The function does not validate its input.
* The output contract is implicit.

A more explicit implementation:

```typescript
interface TaxCalculationInput {
  subtotal: number;
  taxRate: number;
}

function calculateTotalWithTax(
  input: TaxCalculationInput
): number {
  const { subtotal, taxRate } = input;

  if (!Number.isFinite(subtotal) || subtotal < 0) {
    throw new Error("Subtotal must be a non-negative number.");
  }

  if (!Number.isFinite(taxRate) || taxRate < 0) {
    throw new Error("Tax rate must be non-negative.");
  }

  return subtotal * (1 + taxRate);
}
```

This implementation communicates its intent more clearly, although currency precision and domain-specific tax rules still need consideration.

# 🗁 Review Control Flow

Control flow determines how a program executes instructions.

Review:

* Conditional statements.
* Loops.
* Early returns.
* Exception handling.
* Asynchronous execution.
* Recursive calls.
* State transitions.

Look for:

* Missing branches.
* Incorrect conditions.
* Infinite loops.
* Unreachable code.
* Incorrect loop boundaries.
* Unexpected fall-through.
* Unhandled promise rejections.
* Race conditions.

Example:

```typescript
async function updateUser(id: string, name: string) {
  const user = await findUser(id);

  if (!user) {
    throw new Error("User not found");
  }

  user.name = name;

  saveUser(user);

  return user;
}
```

Potential issue: `saveUser` is not awaited.

If it returns a promise, the function may return before persistence finishes, and a rejection may not be handled by the caller as intended.

Improved version:

```typescript
async function updateUser(id: string, name: string) {
  const user = await findUser(id);

  if (!user) {
    throw new Error("User not found");
  }

  user.name = name;

  await saveUser(user);

  return user;
}
```

A reviewer should also check whether the mutation is safe, whether input validation exists, and whether the persistence operation needs transactional protection.

# 🗁 Review Error Handling

Error handling should preserve application correctness and provide useful diagnostic information.

Inspect:

* Exception handling boundaries.
* Error propagation.
* Error conversion.
* Retry behavior.
* Resource cleanup.
* Transaction rollback.
* Logging.
* User-facing error responses.

Example of weak error handling:

```typescript
try {
  await paymentService.charge(order);
} catch {
  return null;
}
```

This silently hides the failure.

A better implementation may preserve the original error and handle it at an appropriate application boundary:

```typescript
try {
  await paymentService.charge(order);
} catch (error) {
  logger.error("Payment processing failed", {
    orderId: order.id,
    error
  });

  throw new PaymentProcessingError(
    "Unable to process payment",
    { cause: error }
  );
}
```

The exact implementation depends on logging policies, error contracts, and the application's handling of payment failures.

# 🗁 Review Asynchronous Code

Asynchronous code introduces additional correctness concerns.

Check:

* Are promises awaited when necessary?
* Are promise rejections handled?
* Are concurrent operations safe?
* Are timeouts configured?
* Are cancellation mechanisms appropriate?
* Are retries bounded?
* Can duplicate requests cause duplicate side effects?
* Are shared resources protected?

Example:

```typescript
const results = [];

for (const id of userIds) {
  results.push(await fetchUser(id));
}
```

This processes requests sequentially.

If requests are independent, concurrent execution may be more efficient:

```typescript
const results = await Promise.all(
  userIds.map((id) => fetchUser(id))
);
```

However, concurrency is not automatically better. Reviewers should consider rate limits, resource usage, ordering requirements, and failure behavior.

For large input collections, unbounded concurrency may overload an external service. A concurrency limit may be necessary.

# 🗁 Review API Contracts

API contracts define how application components and external consumers communicate.

Inspect:

* Request schemas.
* Response schemas.
* HTTP status codes.
* Error response structures.
* Authentication requirements.
* Authorization rules.
* Pagination behavior.
* Versioning.
* Compatibility.

Example:

```typescript
interface UserResponse {
  id: string;
  name: string;
  email: string;
}
```

If a change introduces a required response field or removes an existing field, existing consumers may break.

Reviewers should determine whether the change is backward compatible and whether versioning or a migration strategy is necessary.

# 🗁 Review Database Interactions

Database operations require careful inspection.

Check:

* Query correctness.
* Query parameterization.
* Transaction boundaries.
* Data integrity constraints.
* Index usage.
* N+1 query risks.
* Pagination.
* Locking behavior.
* Migration safety.
* Data retention requirements.

Example of a potential N+1 query:

```typescript
const orders = await db.order.findMany();

for (const order of orders) {
  order.customer = await db.customer.findUnique({
    where: { id: order.customerId }
  });
}
```

This may execute one additional query per order.

Depending on the ORM and data model, an eager-loading or join-based query may be more efficient.

A reviewer should inspect the generated query or execution plan when performance is important rather than relying entirely on source-level assumptions.

# 🗁 Review Security Boundaries

A security boundary separates trusted operations from untrusted input or users.

Pay particular attention to:

* Authentication middleware.
* Authorization checks.
* Resource ownership.
* Input validation.
* Output filtering.
* File access.
* Database access.
* External integrations.
* Secrets management.

Example of an authorization concern:

```typescript
app.get("/users/:id", async (req, res) => {
  const user = await userService.findById(req.params.id);

  res.json(user);
});
```

A reviewer should ask whether the authenticated user is permitted to access the requested resource.

A secure implementation must enforce authorization on the server side rather than rely on frontend restrictions.

# 🗁 Review Tests

Tests should verify behavior rather than merely execute code.

Inspect:

* Whether new behavior is covered.
* Whether regression tests are included.
* Whether invalid inputs are tested.
* Whether failure paths are tested.
* Whether tests are deterministic.
* Whether assertions are meaningful.
* Whether test doubles are appropriate.
* Whether integration behavior needs coverage.

Example:

```typescript
describe("calculateTotalWithTax", () => {
  it("calculates the total including tax", () => {
    const result = calculateTotalWithTax({
      subtotal: 100,
      taxRate: 0.15
    });

    expect(result).toBe(115);
  });

  it("rejects a negative subtotal", () => {
    expect(() =>
      calculateTotalWithTax({
        subtotal: -100,
        taxRate: 0.15
      })
    ).toThrow();
  });
});
```

Reviewers should also consider whether the tests actually reflect the business requirements.

A test can pass while asserting the wrong behavior.

# 🗁 Review TypeScript Types

TypeScript types help express contracts and prevent certain categories of programming errors.

Review:

* Whether `any` is necessary.
* Whether interfaces represent actual domain contracts.
* Whether nullable values are handled.
* Whether union types are exhaustive.
* Whether generic constraints are appropriate.
* Whether type assertions hide unsafe assumptions.
* Whether return types are clear.

Example:

```typescript
type PaymentStatus =
  | "pending"
  | "completed"
  | "failed";

function describePayment(status: PaymentStatus): string {
  switch (status) {
    case "pending":
      return "Payment is pending";

    case "completed":
      return "Payment completed";

    case "failed":
      return "Payment failed";

    default: {
      const exhaustiveCheck: never = status;
      return exhaustiveCheck;
    }
  }
}
```

The exhaustive check helps reveal when a new payment status is introduced but not handled.

# 🗁 Use Tools During Code Review

Reviewers can use development tools to investigate uncertain behavior.

**Git**

```bash
git diff main...HEAD
git log --oneline --decorate -10
git blame path/to/file.ts
git show COMMIT_HASH
```

**Search**

```bash
grep -R "functionName" src/
```

Or use an IDE's symbol search and reference navigation.

**Tests**

```bash
npm test
```

**Static analysis**

```bash
npm run lint
npx tsc --noEmit
```

**Application execution**

Run the relevant service locally when behavior cannot be understood from code alone.

**Database inspection**

Use query plans and database tooling to investigate performance-sensitive changes.

Tool usage should support review reasoning. Passing automated checks does not automatically make a change correct.

# 🗁 Review Complex Changes

Some changes are difficult to evaluate through a simple line-by-line inspection.

Examples include:

* Architectural migrations.
* Distributed transaction changes.
* Authentication redesigns.
* Database schema migrations.
* Concurrency-related modifications.
* Infrastructure changes.
* Large dependency upgrades.

For complex changes:

1. Understand the existing architecture.
2. Identify the affected system boundaries.
3. Review the design before examining implementation details.
4. Trace important data and control flows.
5. Examine failure and recovery behavior.
6. Review deployment and compatibility implications.
7. Ask specialists to examine high-risk areas.
8. Request design documentation when necessary.

A design review may be more valuable than attempting to resolve major architectural concerns through dozens of inline comments.

# 🗁 Write Effective Review Comments

A useful review comment should contain three elements:

* Observation: What is wrong or unclear?
* Impact: Why does it matter?
* Recommendation: What should be changed or investigated?

Example:

**Weak comment**

```text
This is wrong.
```

**Better comment**

```text
This operation is not awaited, so the endpoint may return
before the database update completes. Please await the
operation and add a test for persistence failures.
```

Use comments that are:

* Specific.
* Technically accurate.
* Respectful.
* Actionable.
* Relevant to the proposed change.

Avoid overwhelming the author with unnecessary comments about personal preferences.

# 🗁 Make a Review Decision

A reviewer should choose an outcome based on the quality and risk of the implementation.

**Approve**

Use when the change satisfies requirements and no blocking concerns remain.

**Request changes**

Use when important problems must be resolved before merging.

**Comment**

Use when feedback or clarification is useful but the reviewer is not making a formal approval decision.

Some repository platforms provide additional review states, but the underlying principle remains the same: communicate whether the change is ready to integrate.

# 🗁 Common Reviewing Mistakes

**Reading only changed lines**

A change may depend on surrounding code, interfaces, and existing assumptions.

**Assuming tests prove everything**

Tests cover selected scenarios. They cannot guarantee the absence of every defect.

**Focusing on style before correctness**

Important functional or security problems should take priority.

**Ignoring the requirement**

A technically elegant implementation may still solve the wrong problem.

**Reviewing too quickly**

Rushed reviews can overlook subtle defects.

**Rewriting code based on preference**

Reviewers should distinguish genuine problems from alternative stylistic choices.

**Ignoring operational impact**

A change may work locally but fail during deployment, migration, or production operation.

# 🗁 Practical Exercise

Review the following implementation:

```typescript
async function transferBalance(
  fromAccountId: string,
  toAccountId: string,
  amount: number
) {
  const fromAccount = await db.account.findUnique({
    where: { id: fromAccountId }
  });

  const toAccount = await db.account.findUnique({
    where: { id: toAccountId }
  });

  if (!fromAccount || !toAccount) {
    throw new Error("Account not found");
  }

  if (fromAccount.balance < amount) {
    throw new Error("Insufficient balance");
  }

  await db.account.update({
    where: { id: fromAccountId },
    data: {
      balance: fromAccount.balance - amount
    }
  });

  await db.account.update({
    where: { id: toAccountId },
    data: {
      balance: toAccount.balance + amount
    }
  });
}
```

Identify at least five problems or questions.

Consider:

* Can the amount be zero, negative, or non-finite?
* What happens if the second update fails?
* Can concurrent transfers cause lost updates?
* Are both updates part of one transaction?
* Is the caller authorized to transfer from the source account?
* Can the same account be used as both source and destination?
* Are financial values represented safely?
* Is the operation idempotent?

Write review comments that explain the risks and propose improvements.

# 🗁 Knowledge Check

**Why should reviewers understand requirements before examining implementation details?**

Because the implementation must be evaluated against its intended behavior, not just its syntax or apparent design quality.

**What is data flow analysis?**

It is the process of tracing how data enters a system, is validated and transformed, and is eventually stored, transmitted, or returned.

**Why should reviewers inspect surrounding code?**

Because changed lines may depend on existing interfaces, assumptions, execution paths, and component behavior.

**Does concurrent execution always improve performance?**

No. It can introduce resource contention, race conditions, rate-limit problems, and more complicated failure behavior.

**What should a useful review comment explain?**

The problem, its impact, and an actionable recommendation.

**Why should database operations be reviewed for transaction safety?**

Because partial updates or concurrent operations can leave data inconsistent.

# 🗁 Key Takeaways

* Effective reviewing starts with understanding the requirement and context.
* Examine the complete change before focusing on individual lines.
* Trace execution flow and data flow through relevant components.
* Evaluate control flow, error handling, asynchronous behavior, and API contracts.
* Pay special attention to security boundaries and database consistency.
* Review tests for meaningful behavioral coverage.
* Use Git, IDEs, testing tools, and static analysis to investigate uncertain behavior.
* Prioritize correctness and risk over stylistic preferences.
* Write specific, constructive, and actionable feedback.
* Approval should reflect a genuine assessment of the implementation.

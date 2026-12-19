# Safe Refactoring

Safe refactoring is the disciplined process of improving a software system's internal structure while preserving its externally observable behavior.

Refactoring becomes risky when changes affect multiple modules, business rules, database operations, public interfaces, or production workflows.

A safe refactoring process minimizes these risks through small changes, automated testing, version control, code review, and continuous verification.

The objective is not simply to produce cleaner code. It is to improve maintainability without introducing regressions or disrupting existing functionality.

### 🖆 Learning Objectives

By the end of this document, you will understand how to:

* Define safe refactoring and behavioral preservation.
* Prepare a codebase before refactoring.
* Use automated tests as safety mechanisms.
* Apply incremental refactoring techniques.
* Manage dependencies and public contracts.
* Use Git effectively during refactoring.
* Recognize risky refactoring scenarios.
* Apply characterization and regression testing.
* Refactor production systems safely.
* Develop a repeatable refactoring workflow.

# 🗁 Understanding Safe Refactoring

Refactoring changes the internal structure of code without intentionally changing its externally observable behavior.

Consider:

```typescript
function calculatePrice(
  price: number,
  discount: number
): number {
  const result = price - discount;

  return result;
}
```

A refactored version:

```typescript
function calculateFinalPrice(
  originalPrice: number,
  discountAmount: number
): number {
  return originalPrice - discountAmount;
}
```

The implementation has improved naming, but the calculation remains unchanged.

### 🖆 What Does Behavior Preservation Mean?

Behavior preservation means that existing consumers should observe the same relevant results and side effects after refactoring.

Depending on the system, observable behavior may include:

* Function return values.
* HTTP response status codes.
* API response structures.
* Database records and transactions.
* Exceptions and error responses.
* Authentication and authorization behavior.
* Events and messages.
* File operations.
* External service interactions.
* Timing and ordering requirements where they are part of the contract.

A refactoring should not silently alter these behaviors.

### 🖆 Refactoring Versus Feature Development

| Refactoring | Feature development |
|---|---|
| Improves internal structure | Adds or changes functionality |
| Preserves intended behavior | Introduces new behavior |
| Focuses on maintainability | Focuses on requirements |
| Should minimize observable changes | May change observable behavior |
| Uses regression tests to verify equivalence | Uses acceptance tests to verify requirements |

Both activities are important, but separating them makes changes easier to understand and review.

# 🗁 Prepare Before Refactoring

Preparation is one of the most important parts of safe refactoring.

Changing code without understanding its dependencies and current behavior can introduce unexpected regressions.

### 🖆 Understand the Existing Implementation

Before changing code:

* Read the complete function or module.
* Identify its responsibilities.
* Understand its dependencies.
* Inspect its callers.
* Review its public interfaces.
* Identify side effects.
* Understand error-handling behavior.
* Review related tests.

Do not assume that a function's implementation tells the complete story. Its consumers may depend on behavior that is not immediately obvious.

### 🖆 Check the Current Git State

Start by inspecting the working tree:

```bash
git status
```

Review recent commits:

```bash
git log --oneline -10
```

Inspect the current branch:

```bash
git branch --show-current
```

Make sure unrelated user changes are not accidentally included in the refactoring.

### 🖆 Create a Dedicated Branch

For a focused refactoring:

```bash
git switch -c refactor/improve-order-service
```

A separate branch makes it easier to review, compare, test, and revert changes.

### 🖆 Establish a Baseline

Run the existing test suite before changing code:

```bash
npm test
```

Run static checks:

```bash
npx tsc --noEmit
npm run lint
```

Record existing failures.

A failing test that existed before refactoring should not be confused with a regression introduced by the new implementation.

# 🗁 Use Tests as Safety Mechanisms

Automated tests provide evidence that refactoring has preserved existing behavior.

### 🖆 Unit Tests

Unit tests verify individual functions or components.

Consider:

```typescript
function calculateDiscount(
  price: number,
  rate: number
): number {
  return price * rate;
}
```

Tests:

```typescript
describe("calculateDiscount", () => {
  it("calculates the discount correctly", () => {
    expect(calculateDiscount(1000, 0.1)).toBe(100);
  });

  it("returns zero for a zero discount rate", () => {
    expect(calculateDiscount(1000, 0)).toBe(0);
  });

  it("returns zero for a zero price", () => {
    expect(calculateDiscount(0, 0.1)).toBe(0);
  });
});
```

These tests protect the calculation while its implementation changes.

### 🖆 Integration Tests

Integration tests verify that multiple components work together correctly.

For example, an order service may depend on:

* Customer repository.
* Product repository.
* Payment service.
* Inventory service.

Refactoring the order service may preserve individual function behavior but break the interaction between these dependencies.

Integration tests help identify such failures.

### 🖆 End-to-End Tests

End-to-end tests verify complete user workflows.

For example:

```text
Customer opens checkout
        |
        v
Customer submits an order
        |
        v
Application validates the order
        |
        v
Payment is processed
        |
        v
Order is created
        |
        v
Confirmation is displayed
```

An end-to-end test can verify that the entire workflow still works after internal restructuring.

### 🖆 Regression Testing

Regression testing checks that previously working functionality continues to work after changes.

A refactoring can introduce regressions even when its individual functions appear correct.

Test the affected functionality and important neighboring workflows.

# 🗁 Characterization Testing

Characterization testing is especially useful when working with legacy code that has limited or missing documentation.

Instead of assuming what the implementation should do, characterization tests record what it currently does.

### 🖆 Example

Suppose an existing function calculates shipping:

```typescript
function calculateShipping(
  country: string,
  weight: number
): number {
  if (country === "US") {
    return weight <= 5 ? 20 : 40;
  }

  if (country === "UK") {
    return weight <= 5 ? 25 : 45;
  }

  return 50;
}
```

Create tests that capture its existing behavior:

```typescript
describe("calculateShipping", () => {
  it("calculates US shipping for light packages", () => {
    expect(calculateShipping("US", 2)).toBe(20);
  });

  it("calculates US shipping for heavy packages", () => {
    expect(calculateShipping("US", 8)).toBe(40);
  });

  it("calculates UK shipping for light packages", () => {
    expect(calculateShipping("UK", 2)).toBe(25);
  });

  it("uses the default shipping rate", () => {
    expect(calculateShipping("BD", 2)).toBe(50);
  });
});
```

These tests establish a behavioral baseline.

### 🖆 Why Characterization Tests Matter

They are particularly useful when:

* Refactoring undocumented legacy code.
* Replacing a large implementation.
* Migrating between libraries.
* Rewriting database queries.
* Replacing an old service with a new implementation.
* Working with business rules that are poorly documented.

Characterization tests document observed behavior, not necessarily correct business requirements. If existing behavior is defective, document and address that defect separately.

# 🗁 Refactor Incrementally

Large changes are difficult to verify because many modifications occur simultaneously.

Incremental refactoring reduces the size of each change.

### 🖆 Before Refactoring

Consider a large function:

```typescript
async function processOrder(order: Order) {
  // Validate customer.
  // Validate products.
  // Calculate total.
  // Calculate discount.
  // Process payment.
  // Save order.
  // Send notification.
}
```

Instead of rewriting everything at once, extract one responsibility at a time.

### 🖆 Step One: Extract Validation

```typescript
function validateOrder(order: Order): void {
  if (!order.items.length) {
    throw new Error("Order has no items");
  }
}
```

### 🖆 Step Two: Extract Calculation

```typescript
function calculateOrderTotal(order: Order): number {
  return order.items.reduce(
    (total, item) => total + item.price * item.quantity,
    0
  );
}
```

### 🖆 Step Three: Extract Notification

```typescript
async function notifyCustomer(order: Order): Promise<void> {
  // Send order notification.
}
```

### 🖆 Step Four: Integrate the Extracted Functions

```typescript
async function processOrder(order: Order) {
  validateOrder(order);

  const total = calculateOrderTotal(order);

  // Process payment.
  // Save order.

  await notifyCustomer(order);
}
```

The main function now communicates the workflow more clearly.

Each extraction can be reviewed and tested independently.

# 🗁 Use Small and Reversible Changes

A safe refactoring should be easy to inspect and, when necessary, reverse.

### 🖆 Small Changes

Prefer:

* Renaming one group of related identifiers.
* Extracting one cohesive function.
* Replacing one conditional structure.
* Moving one responsibility into a separate module.
* Updating one dependency boundary.

Avoid combining unrelated refactoring operations into one large change.

### 🖆 Reversible Changes

Before completing a significant step, ensure that:

* The changes are committed or otherwise recoverable.
* Tests pass.
* The working tree is understandable.
* The implementation can be compared with its previous version.
* The change does not depend on uncommitted work from unrelated tasks.

Small commits provide useful recovery points.

# 🗁 Git Practices for Safe Refactoring

Git is an important safety mechanism during software refactoring.

### 🖆 Inspect Changes

Review the complete diff:

```bash
git diff
```

Review staged changes:

```bash
git diff --staged
```

Inspect changed file names:

```bash
git diff --name-only
```

Check the current working tree:

```bash
git status
```

### 🖆 Use Focused Commits

A descriptive commit message should communicate the purpose of the refactoring.

Examples:

```bash
git commit -m "refactor: extract order validation"
```

```bash
git commit -m "refactor: simplify payment processing"
```

```bash
git commit -m "refactor: remove duplicated customer logic"
```

Avoid vague messages such as:

```text
update code
fix stuff
changes
```

### 🖆 Compare Before and After

Inspect a previous commit:

```bash
git show HEAD~1
```

Compare two revisions:

```bash
git diff main...HEAD
```

Reviewing the difference helps identify unintended changes.

### 🖆 Revert a Refactoring Commit

If a committed refactoring must be undone:

```bash
git revert <commit-hash>
```

This creates a new commit that reverses the selected commit's changes.

For local, unpublished work, other recovery techniques may be appropriate, but avoid rewriting shared branch history without coordination.

# 🗁 Preserve Public Contracts

Internal code can often be restructured freely, but public interfaces require additional care.

### 🖆 Public API Compatibility

Consider an existing exported function:

```typescript
export function getUserById(userId: string) {
  // Retrieve user.
}
```

External consumers may depend on its name.

A safer migration introduces the new name while preserving the old export:

```typescript
export function findUserById(userId: string) {
  // Retrieve user.
}

export const getUserById = findUserById;
```

The old function name can be deprecated according to the project's compatibility policy.

### 🖆 API Response Compatibility

Existing clients may depend on response properties.

For example:

```json
{
  "user_id": "U001",
  "user_name": "Alex"
}
```

Changing the response structure can break clients even if the internal implementation has improved.

Use versioning, compatibility mappings, or a migration plan when changing external contracts.

### 🖆 Database Compatibility

Database refactoring must account for:

* Existing records.
* Constraints.
* Indexes.
* Foreign keys.
* Views.
* Stored procedures.
* Application versions.
* Background workers.
* External reporting systems.

Use migrations and appropriate deployment sequencing for schema changes.

# 🗁 Database Refactoring Safety

Database changes can be particularly risky because application code and persistent data must remain compatible.

### 🖆 Expand-and-Contract Migration

The expand-and-contract approach allows database schema changes to be introduced gradually.

Suppose an application needs to rename a database column from `user_name` to `username`.

A safer migration can use these stages:

**Expand**

Add the new column while retaining the existing column.

```sql
ALTER TABLE users
ADD COLUMN username VARCHAR(255);
```

**Synchronize**

Temporarily keep both columns synchronized through an application migration strategy, database trigger, or controlled backfill.

**Backfill**

Populate the new column from existing data.

```sql
UPDATE users
SET username = user_name
WHERE username IS NULL;
```

**Migrate Consumers**

Deploy application versions that read from and write to the new column while remaining compatible with the transition.

**Contract**

After all relevant consumers have migrated and compatibility requirements are satisfied, remove the old column.

```sql
ALTER TABLE users
DROP COLUMN user_name;
```

The exact sequence depends on the database engine, deployment architecture, traffic patterns, and rollback requirements.

### 🖆 Why Expand-and-Contract Is Useful

* Supports rolling deployments.
* Reduces application downtime.
* Allows old and new application versions to coexist temporarily.
* Provides time to migrate persistent data.
* Reduces the risk of breaking dependent services.

# 🗁 Safe Refactoring in Production Systems

Production refactoring requires attention to deployment, observability, and operational recovery.

### 🖆 Feature Flags

Feature flags can control the rollout of new implementations.

For example:

```typescript
function calculateOrderTotal(order: Order): number {
  if (featureFlags.useNewCalculator) {
    return newOrderCalculator.calculate(order);
  }

  return legacyOrderCalculator.calculate(order);
}
```

Both implementations should preserve the required behavior.

A feature flag can support gradual rollout, comparison, and rollback.

Do not leave temporary flags indefinitely. Remove them after the migration is complete.

### 🖆 Canary Releases

A canary release deploys a new implementation to a limited portion of production traffic.

A typical progression:

```text
Deploy to a small percentage
          |
          v
Observe errors and metrics
          |
          v
Increase traffic gradually
          |
          v
Verify system behavior
          |
          v
Complete rollout
```

If the new implementation causes problems, deployment can be paused or rolled back.

### 🖆 Observability

Monitor:

* Error rates.
* Response latency.
* Throughput.
* Database query performance.
* Memory consumption.
* CPU usage.
* External service failures.
* Business transaction outcomes.

A refactoring that preserves functional output may still introduce performance or operational regressions.

# 🗁 Dependency and Side-Effect Management

Refactoring becomes more complicated when functions interact with external systems.

### 🖆 Identify Side Effects

Side effects include:

* Database writes.
* File modifications.
* Network requests.
* Logging.
* Event publishing.
* Cache updates.
* Global state changes.

Consider:

```typescript
async function createCustomer(customer: Customer) {
  await database.customers.insert(customer);

  await eventBus.publish("customer.created", customer);

  return customer;
}
```

The function performs both persistence and event publishing.

A refactoring must preserve their required behavior and ordering.

### 🖆 Preserve Transaction Boundaries

Consider a financial transaction:

```typescript
async function transferFunds(
  fromAccount: Account,
  toAccount: Account,
  amount: number
) {
  await database.transaction(async (transaction) => {
    await transaction.debit(fromAccount.id, amount);

    await transaction.credit(toAccount.id, amount);
  });
}
```

Moving the debit and credit operations outside the transaction can create inconsistent financial records.

Maintain atomicity and other required transaction properties.

### 🖆 Use Dependency Injection

Dependency injection makes dependencies explicit and improves testability.

```typescript
interface PaymentGateway {
  charge(amount: number): Promise<void>;
}

class OrderService {
  constructor(
    private readonly paymentGateway: PaymentGateway
  ) {}

  async processPayment(amount: number): Promise<void> {
    await this.paymentGateway.charge(amount);
  }
}
```

Tests can provide a controlled implementation:

```typescript
class FakePaymentGateway implements PaymentGateway {
  async charge(amount: number): Promise<void> {
    // Simulate a successful payment.
  }
}
```

This allows business logic to be tested without requiring a real payment provider.

# 🗁 Use Static Analysis and Automated Checks

Automated tools can detect problems that manual code review may miss.

### 🖆 Type Checking

For TypeScript:

```bash
npx tsc --noEmit
```

This detects type errors without generating JavaScript output.

### 🖆 Linting

Run the configured linter:

```bash
npm run lint
```

Linting can detect:

* Unused variables.
* Suspicious expressions.
* Inconsistent patterns.
* Potential programming errors.
* Violations of project conventions.

### 🖆 Formatting

Run the configured formatter:

```bash
npm run format
```

Formatting keeps code style consistent.

### 🖆 Test Coverage

Generate coverage information:

```bash
npm test -- --coverage
```

Coverage can help identify untested code.

However, high coverage does not guarantee correctness. Tests must verify meaningful behavior, not merely execute lines.

# 🗁 Risk Assessment Before Refactoring

Not every refactoring has the same level of risk.

Evaluate the scope and consequences before beginning.

### 🖆 Low-Risk Refactoring

Examples:

* Renaming local variables.
* Extracting a pure function.
* Removing unreachable code.
* Simplifying an isolated Boolean expression.

Typical approach:

* Review the affected function.
* Run relevant unit tests.
* Inspect the diff.

### 🖆 Medium-Risk Refactoring

Examples:

* Moving code between modules.
* Changing dependency relationships.
* Reorganizing service responsibilities.
* Replacing duplicated logic used by multiple consumers.

Typical approach:

* Review all affected modules.
* Run unit and integration tests.
* Verify imports and dependency boundaries.
* Perform focused code review.

### 🖆 High-Risk Refactoring

Examples:

* Changing database schemas.
* Replacing authentication logic.
* Refactoring payment processing.
* Changing public APIs.
* Modifying distributed workflows.
* Changing transaction management.

Typical approach:

* Document existing behavior.
* Create comprehensive characterization tests.
* Define compatibility requirements.
* Plan deployment and rollback.
* Use staged rollout when appropriate.
* Monitor production behavior.

### 🖆 Risk Assessment Table

| Risk factor | Questions to consider |
|---|---|
| Scope | How many modules are affected? |
| Dependencies | How many consumers depend on this implementation? |
| Data | Could persistent data change? |
| Public contracts | Could external clients break? |
| Side effects | Could operations execute differently? |
| Testing | Are important workflows covered? |
| Deployment | Can old and new versions coexist? |
| Recovery | Is rollback possible? |

# 🗁 Common Refactoring Mistakes

### 🖆 Changing Too Many Things at Once

Large refactoring changes are harder to review and debug.

Keep changes focused and incremental.

### 🖆 Refactoring Without a Behavioral Baseline

Without baseline tests or documented behavior, it can be difficult to determine whether the refactoring introduced a regression.

Establish a baseline before changing important functionality.

### 🖆 Mixing Refactoring with Feature Changes

Combining structural improvements and new business behavior makes the change difficult to evaluate.

Separate them whenever practical.

### 🖆 Ignoring External Consumers

A local change can break API clients, background workers, database integrations, or other services.

Identify consumers before modifying public contracts.

### 🖆 Trusting Tests Without Reviewing Them

Tests may be incomplete, outdated, or incorrectly written.

Understand what the tests actually verify.

### 🖆 Ignoring Performance

Cleaner code can still perform worse if it introduces unnecessary database queries, allocations, or repeated calculations.

Measure performance when relevant.

### 🖆 Refactoring Directly in Production

Avoid making uncontrolled code changes in production environments.

Use the established development, testing, review, and deployment process.

# 🗁 Practical Exercise

### 🖆 Exercise: Safely Refactor an Order Service

Consider this implementation:

```typescript
interface OrderItem {
  price: number;
  quantity: number;
}

interface Order {
  id: string;
  customerId: string;
  items: OrderItem[];
}

async function processOrder(order: Order) {
  if (!order) {
    throw new Error("Order is required");
  }

  if (!order.items.length) {
    throw new Error("Order must contain items");
  }

  let total = 0;

  for (const item of order.items) {
    total += item.price * item.quantity;
  }

  await database.orders.insert({
    id: order.id,
    customerId: order.customerId,
    total
  });

  await eventBus.publish("order.created", {
    orderId: order.id,
    total
  });

  return {
    success: true,
    total
  };
}
```

### 🖆 Requirements

* Establish tests for the original behavior.
* Extract order validation.
* Extract total calculation.
* Keep persistence separate from calculations.
* Preserve the event name and payload structure.
* Preserve the required operation order.
* Verify database and event interactions.
* Use Git to isolate the refactoring.
* Run automated tests and static checks.

### 🖆 Suggested Refactored Implementation

```typescript
function validateOrder(order: Order | null): asserts order is Order {
  if (!order) {
    throw new Error("Order is required");
  }

  if (order.items.length === 0) {
    throw new Error("Order must contain items");
  }
}

function calculateOrderTotal(order: Order): number {
  return order.items.reduce(
    (total, item) => total + item.price * item.quantity,
    0
  );
}

async function processOrder(order: Order) {
  validateOrder(order);

  const total = calculateOrderTotal(order);

  await database.orders.insert({
    id: order.id,
    customerId: order.customerId,
    total
  });

  await eventBus.publish("order.created", {
    orderId: order.id,
    total
  });

  return {
    success: true,
    total
  };
}
```

The refactored implementation separates validation and calculation while preserving the persistence operation, event payload, operation order, and return structure.

### 🖆 Suggested Test Cases

| Scenario | Expected behavior |
|---|---|
| Missing order | Throws `Order is required` |
| Empty items | Throws `Order must contain items` |
| Valid order | Calculates total correctly |
| Database insertion | Stores the expected order data |
| Event publishing | Publishes `order.created` |
| Successful operation | Returns `{ success: true, total }` |

# 🗁 Safe Refactoring Workflow

### 🖆 Complete Workflow

```mermaid
flowchart TD
    A["Identify refactoring opportunity"] --> B["Inspect current implementation"]
    B --> C["Check Git working tree"]
    C --> D["Create dedicated branch"]
    D --> E["Run baseline tests"]
    E --> F["Document existing behavior"]
    F --> G["Assess refactoring risks"]
    G --> H["Make one small change"]
    H --> I["Run automated checks"]
    I --> J{"Checks pass?"}
    J -->|No| K["Investigate regression"]
    K --> L["Correct or revert change"]
    L --> H
    J -->|Yes| M["Review code and behavior"]
    M --> N{"More changes required?"}
    N -->|Yes| H
    N -->|No| O["Run complete test suite"]
    O --> P["Review final diff"]
    P --> Q["Commit and submit for review"]
    Q --> R["Deploy using approved process"]
    R --> S["Monitor production behavior"]
```

### 🖆 Recommended Command Sequence

```bash
# Inspect the working tree
git status

# Create a dedicated branch
git switch -c refactor/safe-order-processing

# Run baseline checks
npm test
npx tsc --noEmit
npm run lint

# Make incremental refactoring changes

# Review modifications
git diff

# Run verification again
npm test
npx tsc --noEmit
npm run lint

# Stage and commit
git add .
git commit -m "refactor: improve order processing structure"
```

# 🗁 Best Practices Checklist

### 🖆 Before Refactoring

* [ ] Understand the existing implementation.
* [ ] Identify dependencies and consumers.
* [ ] Review existing tests.
* [ ] Establish a baseline test result.
* [ ] Inspect the Git working tree.
* [ ] Create a dedicated branch.
* [ ] Identify side effects and public contracts.
* [ ] Assess the risk of the proposed changes.

### 🖆 During Refactoring

* [ ] Make small, focused changes.
* [ ] Preserve externally observable behavior.
* [ ] Extract cohesive responsibilities.
* [ ] Preserve transaction boundaries.
* [ ] Maintain error-handling behavior.
* [ ] Avoid unrelated feature changes.
* [ ] Use meaningful commit messages.
* [ ] Verify each important change.

### 🖆 After Refactoring

* [ ] Run the complete test suite.
* [ ] Run integration and end-to-end tests where appropriate.
* [ ] Run type checking and linting.
* [ ] Review API and database compatibility.
* [ ] Inspect the final diff.
* [ ] Perform code review.
* [ ] Confirm deployment and rollback procedures.
* [ ] Monitor production metrics when deployed.

# 🗁 Knowledge Check

### 🖆 Questions

1. What is safe refactoring?
2. What does behavioral preservation mean?
3. Why should a test baseline be established before refactoring?
4. What is characterization testing?
5. Why are small, incremental changes safer than large rewrites?
6. How does Git help during refactoring?
7. What is the expand-and-contract database migration strategy?
8. Why must transaction boundaries be preserved?
9. How can feature flags support production refactoring?
10. What is the difference between cyclomatic risk and operational risk in a refactoring context?
11. Why is code coverage not sufficient evidence of correctness?
12. When should a refactoring be considered high risk?

### 🖆 Answers

1. Improving internal code structure while preserving externally observable behavior.
2. Existing consumers continue to observe the same relevant results, contracts, and side effects.
3. It distinguishes pre-existing failures from regressions introduced by the refactoring.
4. Testing that captures the existing behavior of a system, especially when its requirements are unclear.
5. They reduce the scope of potential failures and make changes easier to review and reverse.
6. It provides branches, diffs, commits, history, and recovery mechanisms.
7. A migration approach that introduces a new schema alongside the old one, migrates consumers and data, then removes the old schema.
8. They preserve atomicity and prevent partial or inconsistent operations.
9. They allow gradual rollout, controlled comparison, and rollback to an existing implementation.
10. Cyclomatic complexity concerns independent execution paths; operational risk concerns deployment, data, dependencies, and production consequences.
11. Coverage measures execution, not whether tests verify the correct outcomes.
12. When changes affect public contracts, persistent data, authentication, payments, transactions, or critical distributed workflows.

# 🗁 Key Takeaways

* Safe refactoring improves internal structure without intentionally changing external behavior.
* Establish a behavioral baseline before making significant changes.
* Use unit, integration, regression, and characterization tests.
* Refactor incrementally and keep changes reversible.
* Use Git branches, focused commits, and diffs to manage changes.
* Preserve API contracts, database compatibility, and transaction boundaries.
* Consider side effects and dependencies before moving code.
* Use staged deployment and observability for production changes.
* Assess risk according to the scope and consequences of the refactoring.
* Separate structural improvements from functional changes.

Safe refactoring is a continuous engineering discipline. Small, verified improvements make software easier to maintain while protecting the functionality that users and dependent systems already rely on.

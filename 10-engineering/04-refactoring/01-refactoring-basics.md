# Refactoring Basics

Refactoring is a disciplined software engineering practice that improves the internal design of existing code while preserving its externally observable behavior.

As software evolves, new features, bug fixes, changing requirements, and multiple developers can gradually make a codebase more complicated.

Without regular refactoring, software can accumulate:

* Duplicated logic.
* Long and complicated functions.
* Unclear naming.
* Excessive dependencies.
* Poor separation of responsibilities.
* Difficult-to-maintain conditional logic.
* Fragile implementations.

Refactoring addresses these problems through small, controlled structural improvements.

# 🗁 Internal Structure vs External Behavior

Understanding the distinction between internal structure and external behavior is fundamental.

**Internal structure** describes how the code is organized and implemented.

Examples:

* Function organization.
* Class responsibilities.
* Module dependencies.
* Variable names.
* Data structures.
* Control flow.

**External behavior** describes what users and other components observe when interacting with the software.

Examples:

* API responses.
* Return values.
* Database changes.
* Business rules.
* Error responses.
* User-visible functionality.

A successful refactoring changes the internal structure without unintentionally changing the expected external behavior.

# 🗁 Example: Before and After Refactoring

Consider a function that calculates the final price of a product.

**Before refactoring**

```typescript
function calculatePrice(
  price: number,
  discount: number,
  tax: number
): number {
  const discountedPrice = price - price * discount;
  const taxAmount = discountedPrice * tax;

  return discountedPrice + taxAmount;
}
```

The implementation is relatively short, but the calculations can be expressed more clearly.

**After refactoring**

```typescript
function applyDiscount(
  price: number,
  discountRate: number
): number {
  return price * (1 - discountRate);
}

function calculateTax(
  price: number,
  taxRate: number
): number {
  return price * taxRate;
}

function calculatePrice(
  price: number,
  discount: number,
  tax: number
): number {
  const discountedPrice = applyDiscount(
    price,
    discount
  );

  const taxAmount = calculateTax(
    discountedPrice,
    tax
  );

  return discountedPrice + taxAmount;
}
```

Both implementations perform the same calculation for valid inputs, but the second version gives each calculation a meaningful name.

# 🗁 Why Refactoring Matters

Refactoring is important because software is continuously modified.

A structure that works for an initial implementation may become unsuitable as requirements grow.

Regular refactoring helps developers:

* Understand unfamiliar code more quickly.
* Introduce features with less effort.
* Reduce duplicated implementation.
* Isolate defects more easily.
* Improve automated testability.
* Reduce accidental complexity.
* Maintain consistent architectural boundaries.
* Reduce the cost of future changes.

# 🗁 Technical Debt

**Technical debt** describes the future cost created by choosing a less maintainable implementation or allowing design problems to accumulate.

Technical debt can result from:

* Tight deadlines.
* Temporary workarounds.
* Incomplete abstractions.
* Duplicated business logic.
* Outdated dependencies.
* Insufficient tests.
* Poor architectural decisions.
* Changing requirements.

Not every shortcut is necessarily harmful. A deliberate shortcut can be reasonable when its cost and consequences are understood.

However, unmanaged technical debt increases maintenance effort and makes future changes more risky.

**Technical debt lifecycle**

```mermaid
flowchart TD
    A["Quick Implementation"] --> B["Structural Compromises"]
    B --> C["Technical Debt Accumulates"]
    C --> D["Changes Become More Difficult"]
    D --> E["Maintenance Cost Increases"]
    E --> F["Refactoring and Design Improvements"]
    F --> G["Improved Maintainability"]
```

# 🗁 Types of Refactoring

Refactoring can occur at different levels of a software system.

**Code-level refactoring**

Improves individual statements, functions, and classes.

Examples:

* Rename variables.
* Extract methods.
* Simplify expressions.
* Remove duplicated code.

**Module-level refactoring**

Improves relationships between modules and components.

Examples:

* Split large modules.
* Move related functionality.
* Reduce circular dependencies.
* Introduce clearer interfaces.

**Architectural refactoring**

Improves high-level system organization.

Examples:

* Separate presentation and business logic.
* Introduce dependency inversion.
* Split tightly coupled services.
* Establish domain boundaries.

Architectural refactoring usually requires more planning and validation because it can affect many parts of the system.

# 🗁 Refactoring and Software Design Principles

Refactoring often improves compliance with established software design principles.

| Principle | Refactoring objective |
|---|---|
| DRY | Eliminate duplicated knowledge and logic |
| SRP | Give each module a focused responsibility |
| OCP | Make extension easier without repeatedly modifying stable code |
| DIP | Depend on abstractions instead of concrete implementation details |
| KISS | Reduce unnecessary complexity |
| YAGNI | Avoid abstractions for requirements that do not exist |
| High Cohesion | Keep closely related responsibilities together |
| Low Coupling | Reduce unnecessary dependencies between components |

These principles should guide design decisions rather than become rigid rules applied without considering context.

# 🗁 The Refactoring Process

A disciplined refactoring process reduces the risk of introducing regressions.

```mermaid
flowchart TD
    A["Select Existing Code"] --> B["Understand Current Behavior"]
    B --> C["Identify Design Problems"]
    C --> D["Review Test Coverage"]
    D --> E["Choose Refactoring Technique"]
    E --> F["Make One Small Change"]
    F --> G["Run Tests and Static Analysis"]
    G --> H{"Validation Successful?"}
    H -->|No| I["Investigate and Correct or Revert"]
    I --> F
    H -->|Yes| J["Review Code Quality"]
    J --> K["Commit Refactoring"]
    K --> L["Continue with Next Improvement"]
```

# 🗁 Step-by-Step Refactoring Workflow

**Understand the existing implementation**

Before changing code, identify:

* What the code does.
* Which components depend on it.
* What inputs it accepts.
* What outputs it produces.
* Which business rules it implements.
* Which edge cases it handles.

**Identify improvement opportunities**

Look for:

* Repeated code.
* Long functions.
* Unclear names.
* Excessive parameters.
* Complex conditionals.
* Large classes.
* Unexpected dependencies.

**Establish a safety net**

Use automated tests to capture important existing behavior.

If tests are missing, write characterization tests where practical. These tests document what the existing implementation actually does, including behavior that may not be obvious from its design.

**Choose one refactoring technique**

Select the smallest technique that addresses the identified problem.

For example, use Extract Method when a function contains a distinct logical operation.

**Apply the change incrementally**

Avoid changing multiple unrelated design decisions simultaneously.

**Validate the result**

Run relevant tests, static analysis, and other project validation commands.

**Review and commit**

Confirm that the resulting code is easier to understand and that the changes remain focused.

# 🗁 The Boy Scout Rule

The Boy Scout Rule is a common software maintenance principle:

"Always leave the code cleaner than you found it."

In practice, when modifying an existing component, make a small improvement when it is safe and relevant.

Examples:

* Rename one unclear variable.
* Extract one duplicated expression.
* Remove one unnecessary condition.
* Improve one misleading comment.
* Add a missing test.

This approach encourages continuous improvement rather than waiting for a large cleanup project.

# 🗁 Refactoring with Git

Version control makes refactoring safer and easier to review.

A practical workflow:

```bash
git switch -c refactor/clean-order-service

# Make a small structural improvement.

npm test

git status

git add .

git commit -m "refactor: simplify order service"
```

For a larger refactoring, create multiple focused commits rather than combining every modification into one large change.

Useful Git practices include:

* Dedicated refactoring branches.
* Small commits.
* Meaningful commit messages.
* Pull request reviews.
* Easy rollback through version history.

# 🗁 Refactoring in TypeScript Projects

Consider a service that performs multiple operations.

**Before refactoring**

```typescript
interface Order {
  id: string;
  amount: number;
  status: string;
}

class OrderService {
  process(order: Order): void {
    if (order.amount <= 0) {
      throw new Error("Invalid amount");
    }

    console.log("Validating order");

    if (order.status !== "pending") {
      throw new Error("Order is not pending");
    }

    console.log("Processing payment");
    console.log("Updating order");
    console.log("Sending notification");
  }
}
```

The method combines validation, payment processing, updating, and notification responsibilities.

**After refactoring**

```typescript
interface Order {
  id: string;
  amount: number;
  status: string;
}

class OrderValidator {
  validate(order: Order): void {
    if (order.amount <= 0) {
      throw new Error("Invalid amount");
    }

    if (order.status !== "pending") {
      throw new Error("Order is not pending");
    }
  }
}

class PaymentProcessor {
  process(order: Order): void {
    console.log("Processing payment:", order.id);
  }
}

class OrderRepository {
  update(order: Order): void {
    console.log("Updating order:", order.id);
  }
}

class NotificationService {
  notify(order: Order): void {
    console.log("Sending notification:", order.id);
  }
}

class OrderService {
  constructor(
    private readonly validator: OrderValidator,
    private readonly paymentProcessor: PaymentProcessor,
    private readonly repository: OrderRepository,
    private readonly notificationService: NotificationService
  ) {}

  process(order: Order): void {
    this.validator.validate(order);
    this.paymentProcessor.process(order);
    this.repository.update(order);
    this.notificationService.notify(order);
  }
}
```

The refactored implementation separates responsibilities into focused classes.

This example demonstrates structural separation, but a production implementation should also consider transaction boundaries, payment idempotency, failure recovery, and notification delivery guarantees.

# 🗁 Common Refactoring Techniques

The following techniques are useful in everyday software development:

* Extract Method.
* Extract Class.
* Rename Variable.
* Rename Method.
* Simplify Conditional.
* Remove Duplication.
* Replace Magic Numbers with Constants.
* Introduce Parameter Object.
* Replace Nested Conditional with Guard Clauses.
* Move Method.
* Encapsulate Field.

Each technique addresses a particular structural problem. The following files explore these techniques individually.

# 🗁 When Not to Refactor

Refactoring is valuable, but it should be justified by the actual needs of the system.

Avoid unnecessary refactoring when:

* The code is stable and unlikely to change.
* The proposed change offers no meaningful maintenance benefit.
* The implementation is poorly understood.
* There is insufficient time to validate a risky transformation.
* A release-critical change is already in progress and the refactoring introduces unrelated risk.
* The proposed abstraction makes a simple implementation more complicated.

A codebase does not need to be continuously redesigned to remain maintainable. Prioritize improvements that reduce meaningful complexity or future change costs.

# 🗁 Refactoring Checklist

Before completing a refactoring, verify:

* [ ] Existing behavior is understood.
* [ ] Dependencies have been identified.
* [ ] The refactoring objective is clear.
* [ ] Relevant tests exist or have been added.
* [ ] Changes are small and focused.
* [ ] Public interfaces remain compatible when required.
* [ ] Tests pass.
* [ ] Static analysis passes.
* [ ] No unnecessary abstractions were introduced.
* [ ] The new implementation is easier to understand.
* [ ] Changes have been reviewed.
* [ ] The refactoring is committed separately when practical.

# 🗁 Practical Exercise

Choose a service, controller, or utility module from an existing TypeScript project.

Perform the following tasks:

1. Identify a function containing multiple responsibilities.
2. Find repeated calculations or validation logic.
3. Identify unclear names.
4. Add tests that describe existing behavior.
5. Extract at least two focused functions.
6. Rename unclear variables and methods.
7. Reduce unnecessary dependencies.
8. Run the complete test suite.
9. Compare the original and refactored implementations.
10. Commit the changes using a `refactor:` commit message.

**Expected outcome:**

A more maintainable implementation with the same intended externally observable behavior and sufficient tests to detect regressions.

# 🗁 Knowledge Check

**What is the primary objective of refactoring?**

Improving internal code structure while preserving externally observable behavior.

**What is technical debt?**

The future maintenance cost associated with design compromises, shortcuts, and accumulated implementation problems.

**Why should refactoring be incremental?**

Small changes are easier to validate, review, debug, and revert.

**What is the Boy Scout Rule?**

Leave the code cleaner than you found it through small, continuous improvements.

**Why are characterization tests useful?**

They capture existing behavior, helping developers safely change implementations when formal specifications or tests are incomplete.

**Can refactoring happen at the architectural level?**

Yes. It can improve individual functions, modules, component boundaries, and overall system architecture.

# 🗁 Key Takeaways

* Refactoring improves software structure without intentionally changing external behavior.
* It helps manage complexity and technical debt.
* Refactoring can happen at code, module, and architectural levels.
* Automated tests provide regression protection.
* Small changes are easier to validate and review.
* Git supports safe, incremental refactoring.
* Design principles help guide structural improvements.
* Continuous refactoring reduces the cost of future maintenance.
* Refactoring should be driven by meaningful engineering benefits rather than cosmetic preferences.

# Refactoring

**Refactoring** is the process of improving the internal structure of existing code without changing its externally observable behavior.

The primary goal is to make software easier to understand, maintain, test, extend, and modify.

Refactoring does not necessarily introduce new features or fix existing functional defects. Instead, it improves the quality of the implementation while preserving its intended functionality.

# 🗁 What Is Refactoring?

Consider a function that calculates an employee's annual salary:

```typescript
function calculateSalary(
  monthlySalary: number,
  bonus: number,
  taxRate: number
): number {
  const total = monthlySalary * 12 + bonus;
  const tax = total * taxRate;

  return total - tax;
}
```

The function works, but its logic can be made easier to understand by separating the calculation into meaningful operations.

```typescript
function calculateAnnualIncome(
  monthlySalary: number,
  bonus: number
): number {
  return monthlySalary * 12 + bonus;
}

function calculateTax(
  income: number,
  taxRate: number
): number {
  return income * taxRate;
}

function calculateSalary(
  monthlySalary: number,
  bonus: number,
  taxRate: number
): number {
  const annualIncome = calculateAnnualIncome(
    monthlySalary,
    bonus
  );

  const tax = calculateTax(annualIncome, taxRate);

  return annualIncome - tax;
}
```

The external behavior remains the same, but the implementation is now easier to understand and maintain.

# 🗁 Goals of Refactoring

Refactoring aims to improve several aspects of software quality:

* **Readability:** Make code easier to understand.
* **Maintainability:** Simplify future modifications.
* **Reusability:** Extract reusable functionality.
* **Testability:** Make individual components easier to test.
* **Extensibility:** Make new features easier to introduce.
* **Consistency:** Establish predictable implementation patterns.
* **Reduced complexity:** Simplify complicated logic and dependencies.
* **Reduced duplication:** Consolidate repeated implementation details.

# 🗁 Refactoring vs Other Activities

| Activity | Purpose | Changes observable behavior? |
|---|---|---|
| Refactoring | Improve internal code structure | No, intentionally |
| Feature development | Add functionality | Usually |
| Bug fixing | Correct incorrect behavior | Usually |
| Optimization | Improve performance or resource usage | Ideally no |
| Rewriting | Replace an existing implementation | Depends |
| Code formatting | Standardize code presentation | No |

Refactoring may support optimization or feature development, but these activities have different primary objectives.

# 🗁 When to Refactor

Refactoring can be performed throughout the software development lifecycle.

Common opportunities include:

**Before adding a feature**

Simplify the existing implementation so the new functionality can be added cleanly.

**After implementing a feature**

Remove temporary duplication and improve the structure of newly introduced code.

**During code review**

Address confusing names, excessive complexity, duplicated logic, and poor separation of responsibilities.

**When fixing bugs**

Improve the surrounding structure to make the defect easier to isolate and prevent similar mistakes.

**When maintaining legacy code**

Gradually improve difficult sections instead of replacing the entire system unnecessarily.

# 🗁 Common Refactoring Techniques

| Technique | Purpose |
|---|---|
| Extract Method | Move a logical block into a separate function |
| Extract Class | Move related responsibilities into a new class |
| Rename | Improve names of variables, functions, and classes |
| Simplify Conditionals | Reduce complicated branching logic |
| Remove Duplication | Consolidate repeated implementation |
| Replace Complex Logic | Introduce clearer abstractions |
| Introduce Parameter Object | Group related parameters into an object |
| Replace Magic Numbers | Use named constants |
| Encapsulate Field | Control access to internal state |
| Replace Conditional with Polymorphism | Move behavior into specialized implementations |

# 🗁 The Refactoring Workflow

A safe refactoring process uses small, controlled changes.

```mermaid
flowchart TD
    A["Understand Existing Code"] --> B["Identify Code Smells"]
    B --> C["Check Existing Tests"]
    C --> D["Choose a Small Refactoring"]
    D --> E["Apply the Change"]
    E --> F["Run Automated Tests"]
    F --> G{"Tests Pass?"}
    G -->|Yes| H["Review the New Structure"]
    G -->|No| I["Investigate or Revert"]
    I --> D
    H --> J["Commit the Change"]
```

# 🗁 Red-Green-Refactor Cycle

The Red-Green-Refactor cycle is a common workflow associated with Test-Driven Development.

* **Red:** Write a test that fails for the expected reason.
* **Green:** Implement the simplest solution that makes the test pass.
* **Refactor:** Improve the implementation while keeping all tests passing.

```mermaid
flowchart LR
    A["Red: Failing Test"] --> B["Green: Make It Pass"]
    B --> C["Refactor: Improve Design"]
    C --> D["Run Tests"]
    D --> B
```

Refactoring should preserve the behavior verified by the tests.

# 🗁 Role of Automated Testing

Automated tests provide confidence that refactoring has not introduced unintended behavior.

Useful testing levels include:

* **Unit tests:** Verify individual functions and classes.
* **Integration tests:** Verify interactions between components.
* **Contract tests:** Verify expected interfaces and integration contracts.
* **End-to-end tests:** Verify important application workflows.

A strong test suite should cover important behavior before structural changes begin.

However, tests are not a mathematical proof of correctness. Untested behavior, incomplete assertions, and missing edge cases can still hide regressions.

# 🗁 Refactoring and Clean Code

Refactoring is one of the main practices used to maintain clean code.

Clean code describes desirable implementation qualities, while refactoring describes the process of improving existing code toward those qualities.

Examples of clean-code improvements include:

* Meaningful naming.
* Small, focused functions.
* Clear error handling.
* Low coupling.
* High cohesion.
* Appropriate abstraction.
* Consistent code organization.
* Minimal duplication.

# 🗁 Safe Refactoring Principles

Follow these principles when modifying existing code:

* Understand the current behavior before changing implementation.
* Make one small structural change at a time.
* Preserve public interfaces unless an intentional migration is planned.
* Run relevant tests after each meaningful change.
* Keep changes focused and reviewable.
* Avoid mixing unrelated feature development with refactoring.
* Preserve important business rules.
* Check edge cases and error-handling paths.
* Use version control to track and recover changes.
* Refactor gradually rather than performing unnecessary large rewrites.

# 🗁 Practical Example: Refactoring Conditional Logic

Consider this implementation:

```typescript
function getDiscount(
  customerType: string,
  amount: number
): number {
  if (customerType === "premium") {
    return amount * 0.2;
  }

  if (customerType === "regular") {
    return amount * 0.1;
  }

  if (customerType === "new") {
    return amount * 0.05;
  }

  return 0;
}
```

The discount rules are embedded directly in conditional statements.

A small refactoring introduces a lookup structure:

```typescript
const discountRates: Record<string, number> = {
  premium: 0.2,
  regular: 0.1,
  new: 0.05
};

function getDiscount(
  customerType: string,
  amount: number
): number {
  const rate = discountRates[customerType] ?? 0;

  return amount * rate;
}
```

The new implementation separates discount configuration from calculation.

For a small and stable set of rules, this approach is straightforward. If each customer type eventually requires substantially different behavior, a Strategy-based design may become more appropriate.

# 🗁 Refactoring Tools

Common tools and techniques include:

**IDE refactoring features**

* Rename symbol.
* Extract method.
* Extract variable.
* Inline variable.
* Move class or module.
* Change function signature.

**Static analysis**

* ESLint.
* TypeScript compiler.
* SonarQube.
* Code quality analyzers.

**Testing**

* Vitest.
* Jest.
* Mocha.
* Playwright.

**Version control**

* Git branches.
* Small commits.
* Pull requests.
* Code reviews.

Automated tools can perform mechanical transformations, but developers must still evaluate the resulting design.

# 🗁 Common Refactoring Mistakes

* Changing behavior accidentally.
* Refactoring without understanding the business rules.
* Making many unrelated changes in one commit.
* Removing code before checking whether it is used.
* Introducing unnecessary abstractions.
* Refactoring working code solely to follow personal preferences.
* Ignoring performance-sensitive behavior.
* Relying on incomplete tests.
* Rewriting entire modules when smaller changes would be safer.
* Failing to document intentional interface changes.

# 🗁 Practical Exercise

Choose an existing application module and identify three areas that could benefit from refactoring.

Perform the following tasks:

1. Identify duplicated logic.
2. Find functions with multiple responsibilities.
3. Locate unclear variable and function names.
4. Write tests for important existing behavior.
5. Extract one reusable function.
6. Rename unclear identifiers.
7. Simplify one complicated conditional.
8. Run the test suite after every change.
9. Review the final implementation.
10. Commit the refactoring separately from feature changes.

# 🗁 Knowledge Check

**What is refactoring?**

Improving the internal structure of code without intentionally changing its externally observable behavior.

**Does refactoring necessarily add new functionality?**

No. Its primary purpose is structural improvement.

**Why are automated tests important during refactoring?**

They provide regression protection and help verify that existing behavior remains intact.

**What is the Red-Green-Refactor cycle?**

A development workflow involving a failing test, a passing implementation, and structural improvement.

**Should every code smell be refactored immediately?**

No. Consider maintainability impact, risk, context, and whether the code is likely to change.

**Why should refactoring changes be small?**

Small changes are easier to understand, test, review, and revert.

# 🗁 Key Takeaways

* Refactoring improves internal software structure.
* Its objective is to preserve externally observable behavior.
* It improves readability, maintainability, testability, and extensibility.
* Common techniques include Extract Method, Extract Class, Rename, and Simplify Conditionals.
* Automated tests provide important regression protection.
* Small, incremental changes reduce refactoring risk.
* Refactoring is an ongoing engineering practice, not a one-time cleanup activity.

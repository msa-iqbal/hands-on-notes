# Simplify Conditionals

Simplifying conditionals is a refactoring technique that makes conditional logic easier to understand, maintain, and extend without changing the program's observable behavior.

Conditional statements control how software makes decisions. As applications grow, conditions can become deeply nested, repetitive, difficult to read, or unnecessarily complex.

The goal is not to eliminate every conditional statement. The goal is to express decisions clearly, reduce unnecessary complexity, and make the intended behavior obvious.

### 🖆 Learning Objectives

By the end of this document, you will understand how to:

* Identify unnecessarily complex conditional logic.
* Replace nested conditions with guard clauses.
* Simplify Boolean expressions.
* Use early returns effectively.
* Replace complex conditions with meaningful functions.
* Apply polymorphism and lookup strategies where appropriate.
* Preserve behavior while simplifying decision logic.
* Test refactored conditional code.

# 🗁 Understanding Conditional Complexity

Conditional complexity describes how difficult it is to understand the possible execution paths through a program.

Consider:

```typescript
function processOrder(order: Order) {
  if (order !== null) {
    if (order.isPaid) {
      if (order.items.length > 0) {
        if (order.customer.isActive) {
          return fulfillOrder(order);
        }
      }
    }
  }

  return null;
}
```

The function contains several nested conditions.

To understand when the order is fulfilled, a developer must follow multiple levels of indentation.

A simpler implementation:

```typescript
function processOrder(order: Order | null) {
  if (!order) return null;
  if (!order.isPaid) return null;
  if (order.items.length === 0) return null;
  if (!order.customer.isActive) return null;

  return fulfillOrder(order);
}
```

The refactored implementation uses guard clauses to handle invalid conditions immediately.

### 🖆 Signs of Complex Conditional Logic

Look for:

* Deeply nested `if` statements.
* Long Boolean expressions.
* Repeated condition checks.
* Multiple branches with identical outcomes.
* Negated conditions that are difficult to understand.
* Large `switch` statements with repetitive behavior.
* Conditions that mix unrelated business rules.
* Conditional expressions that require extensive comments.

# 🗁 Use Guard Clauses

A guard clause checks a condition that prevents the main operation from continuing.

Instead of wrapping the entire function in nested conditions, return early when a prerequisite is not satisfied.

### 🖆 Before Refactoring

```typescript
function calculateShipping(order: Order | null): number {
  if (order !== null) {
    if (order.items.length > 0) {
      if (order.shippingAddress !== null) {
        return 100;
      } else {
        return 0;
      }
    } else {
      return 0;
    }
  } else {
    return 0;
  }
}
```

### 🖆 After Refactoring

```typescript
function calculateShipping(order: Order | null): number {
  if (!order) return 0;
  if (order.items.length === 0) return 0;
  if (!order.shippingAddress) return 0;

  return 100;
}
```

The main execution path is now easier to identify.

### 🖆 When to Use Guard Clauses

Guard clauses are especially useful when:

* A function has several prerequisite conditions.
* Invalid input should terminate execution.
* Error conditions can be handled immediately.
* Nested branches obscure the main operation.
* Several conditions lead to the same early result.

### 🖆 Avoid Excessive Early Returns

Early returns should improve readability, not make execution difficult to follow.

For example, a function with many scattered returns and side effects can become harder to reason about.

Keep the main operation coherent and ensure that required cleanup, transactions, and resource management still happen correctly.

# 🗁 Simplify Boolean Expressions

Boolean expressions frequently become unnecessarily complicated.

Simplifying them improves readability and reduces logical mistakes.

### 🖆 Remove Unnecessary Comparisons

Before:

```typescript
if (isActive === true) {
  activateAccount();
}

if (hasPermission === false) {
  denyAccess();
}
```

After:

```typescript
if (isActive) {
  activateAccount();
}

if (!hasPermission) {
  denyAccess();
}
```

Explicit comparisons are appropriate when comparing against non-Boolean values or when they improve clarity.

### 🖆 Simplify Double Negation

Before:

```typescript
if (!!user && !(!user.isActive)) {
  allowAccess();
}
```

After:

```typescript
if (user && user.isActive) {
  allowAccess();
}
```

Avoid expressions that require mentally reversing multiple negations.

### 🖆 Apply De Morgan's Laws

De Morgan's laws describe how negation changes compound Boolean expressions.

\[
\neg(A \land B) = \neg A \lor \neg B
\]

\[
\neg(A \lor B) = \neg A \land \neg B
\]

Example:

Before:

```typescript
if (!(user.isActive && user.hasPermission)) {
  denyAccess();
}
```

After:

```typescript
if (!user.isActive || !user.hasPermission) {
  denyAccess();
}
```

Both expressions are logically equivalent.

The best choice depends on which form communicates the business rule more clearly.

### 🖆 Simplify Boolean Return Values

Before:

```typescript
function isEligible(age: number): boolean {
  if (age >= 18) {
    return true;
  }

  return false;
}
```

After:

```typescript
function isEligible(age: number): boolean {
  return age >= 18;
}
```

Avoid converting an already Boolean expression into unnecessary conditional branches.

### 🖆 Avoid Confusing Ternary Expressions

Before:

```typescript
const result = isActive
  ? hasPermission
    ? "allowed"
    : "forbidden"
  : "inactive";
```

A nested ternary can become difficult to read.

One alternative:

```typescript
function getAccessStatus(
  isActive: boolean,
  hasPermission: boolean
): string {
  if (!isActive) {
    return "inactive";
  }

  if (!hasPermission) {
    return "forbidden";
  }

  return "allowed";
}
```

Ternary expressions remain useful for simple value selection:

```typescript
const status = isActive ? "active" : "inactive";
```

# 🗁 Extract Complex Conditions into Functions

A long condition may represent a meaningful business rule.

Extracting it into a well-named function gives the rule a clear identity.

### 🖆 Before Refactoring

```typescript
function canPurchase(user: User, product: Product): boolean {
  if (
    user.isActive &&
    user.emailVerified &&
    user.balance >= product.price &&
    product.isAvailable &&
    !product.isArchived
  ) {
    return true;
  }

  return false;
}
```

### 🖆 After Refactoring

```typescript
function canPurchase(user: User, product: Product): boolean {
  return (
    isEligibleCustomer(user) &&
    canAffordProduct(user, product) &&
    isAvailableForPurchase(product)
  );
}

function isEligibleCustomer(user: User): boolean {
  return user.isActive && user.emailVerified;
}

function canAffordProduct(user: User, product: Product): boolean {
  return user.balance >= product.price;
}

function isAvailableForPurchase(product: Product): boolean {
  return product.isAvailable && !product.isArchived;
}
```

The main function now communicates the purchasing rules at a higher level.

### 🖆 Benefits of Extracting Conditions

* Business rules become easier to understand.
* Complex expressions can be tested independently.
* Repeated conditions can share one implementation.
* Changes to a rule become easier to locate.
* The main function focuses on its overall responsibility.

### 🖆 Choose Meaningful Predicate Names

A predicate is a function that evaluates a condition and returns a Boolean result.

Good examples:

```typescript
function isExpired(subscription: Subscription): boolean {
  return subscription.expiresAt < new Date();
}

function hasRequiredRole(user: User): boolean {
  return user.roles.includes("admin");
}

function canAccessResource(user: User): boolean {
  return user.isActive && user.hasPermission;
}
```

Prefer names that describe the condition rather than how it is implemented.

# 🗁 Consolidate Repeated Conditions

Repeated conditions can make a codebase inconsistent and difficult to maintain.

### 🖆 Before Refactoring

```typescript
function showDashboard(user: User) {
  if (user.isActive && user.isVerified) {
    // Display dashboard.
  }
}

function accessReports(user: User) {
  if (user.isActive && user.isVerified) {
    // Display reports.
  }
}

function manageSettings(user: User) {
  if (user.isActive && user.isVerified) {
    // Display settings.
  }
}
```

### 🖆 After Refactoring

```typescript
function canAccessApplication(user: User): boolean {
  return user.isActive && user.isVerified;
}

function showDashboard(user: User) {
  if (canAccessApplication(user)) {
    // Display dashboard.
  }
}

function accessReports(user: User) {
  if (canAccessApplication(user)) {
    // Display reports.
  }
}

function manageSettings(user: User) {
  if (canAccessApplication(user)) {
    // Display settings.
  }
}
```

This creates one authoritative implementation of the shared rule.

However, consolidate conditions only when they represent the same business concept. Similar-looking expressions may have different meanings in different contexts.

# 🗁 Replace Complex Conditional Assignments

Sometimes a conditional expression is used only to assign a value.

Simplifying the assignment can reduce unnecessary branches.

### 🖆 Before Refactoring

```typescript
let shippingCost: number;

if (order.total >= 1000) {
  shippingCost = 0;
} else {
  shippingCost = 100;
}
```

### 🖆 After Refactoring

```typescript
const shippingCost = order.total >= 1000 ? 0 : 100;
```

This works because the condition selects between two simple values.

### 🖆 Use Lookup Objects for Fixed Mappings

A long conditional chain may simply map one value to another.

Before:

```typescript
function getRoleLabel(role: string): string {
  if (role === "admin") return "Administrator";
  if (role === "editor") return "Content Editor";
  if (role === "author") return "Content Author";
  if (role === "viewer") return "Read Only";

  return "Unknown";
}
```

After:

```typescript
const ROLE_LABELS: Record<string, string> = {
  admin: "Administrator",
  editor: "Content Editor",
  author: "Content Author",
  viewer: "Read Only"
};

function getRoleLabel(role: string): string {
  return ROLE_LABELS[role] ?? "Unknown";
}
```

This is particularly useful when a fixed mapping contains several entries.

For strict TypeScript domains, a union type can make the mapping more precise:

```typescript
type UserRole = "admin" | "editor" | "author" | "viewer";

const ROLE_LABELS: Record<UserRole, string> = {
  admin: "Administrator",
  editor: "Content Editor",
  author: "Content Author",
  viewer: "Read Only"
};
```

When the input can contain unknown values, validate or narrow it before accessing the strictly typed mapping.

# 🗁 Simplify Switch Statements

A `switch` statement is often clearer than a long sequence of `if-else` conditions when evaluating one value against multiple alternatives.

### 🖆 Before Refactoring

```typescript
function getOrderStatusLabel(status: string): string {
  if (status === "pending") {
    return "Waiting for payment";
  } else if (status === "paid") {
    return "Payment completed";
  } else if (status === "shipped") {
    return "Order dispatched";
  } else if (status === "delivered") {
    return "Order delivered";
  }

  return "Unknown status";
}
```

### 🖆 After Refactoring

```typescript
function getOrderStatusLabel(status: string): string {
  switch (status) {
    case "pending":
      return "Waiting for payment";

    case "paid":
      return "Payment completed";

    case "shipped":
      return "Order dispatched";

    case "delivered":
      return "Order delivered";

    default:
      return "Unknown status";
  }
}
```

Each branch returns directly, so `break` statements are unnecessary.

### 🖆 When Switch Is Not Enough

If every branch contains substantial, distinct business logic, consider extracting functions or using polymorphism.

A very large `switch` statement can indicate that different behaviors are being managed by one function.

# 🗁 Replace Conditional Logic with Polymorphism

Polymorphism allows different objects to provide different implementations of a shared operation.

It can replace complex conditionals when behavior varies by type or strategy.

### 🖆 Before Refactoring

```typescript
type PaymentMethod = "card" | "paypal" | "bank";

function processPayment(
  method: PaymentMethod,
  amount: number
): string {
  if (method === "card") {
    return `Processing card payment: ${amount}`;
  }

  if (method === "paypal") {
    return `Processing PayPal payment: ${amount}`;
  }

  if (method === "bank") {
    return `Processing bank transfer: ${amount}`;
  }

  throw new Error("Unsupported payment method");
}
```

### 🖆 After Refactoring

```typescript
interface PaymentProcessor {
  process(amount: number): string;
}

class CardPaymentProcessor implements PaymentProcessor {
  process(amount: number): string {
    return `Processing card payment: ${amount}`;
  }
}

class PayPalPaymentProcessor implements PaymentProcessor {
  process(amount: number): string {
    return `Processing PayPal payment: ${amount}`;
  }
}

class BankPaymentProcessor implements PaymentProcessor {
  process(amount: number): string {
    return `Processing bank transfer: ${amount}`;
  }
}
```

Usage:

```typescript
function processPayment(
  processor: PaymentProcessor,
  amount: number
): string {
  return processor.process(amount);
}

const processor = new CardPaymentProcessor();

processPayment(processor, 500);
```

The payment operation no longer needs to inspect a method string.

### 🖆 When to Use Polymorphism

Consider polymorphism when:

* Each conditional branch represents a distinct behavior.
* New variations are expected.
* Branch-specific logic is becoming substantial.
* Different implementations can share a stable interface.
* The application already uses an object-oriented design.

Do not introduce classes and abstractions merely to replace a small, clear conditional. A simple `if` or `switch` is often the better design.

# 🗁 Simplify Nested Conditionals

Nested conditions sometimes combine unrelated responsibilities.

Extracting decisions into smaller functions can make the execution flow clearer.

### 🖆 Before Refactoring

```typescript
function getDiscount(user: User, order: Order): number {
  if (user.isActive) {
    if (user.membership === "premium") {
      if (order.total >= 1000) {
        return 20;
      } else {
        return 10;
      }
    } else {
      if (order.total >= 1000) {
        return 5;
      }
    }
  }

  return 0;
}
```

### 🖆 After Refactoring

```typescript
function getDiscount(user: User, order: Order): number {
  if (!user.isActive) {
    return 0;
  }

  const isLargeOrder = order.total >= 1000;
  const isPremiumMember = user.membership === "premium";

  if (isPremiumMember) {
    return isLargeOrder ? 20 : 10;
  }

  return isLargeOrder ? 5 : 0;
}
```

The refactored function exposes the important business decisions.

# 🗁 Preserve Behavior During Conditional Refactoring

Simplifying a condition must not change its meaning accidentally.

Consider:

```typescript
if (user.isActive || user.isAdmin) {
  allowAccess();
}
```

This allows access when either condition is true.

Changing it to:

```typescript
if (user.isActive && user.isAdmin) {
  allowAccess();
}
```

changes the behavior because both conditions must now be true.

### 🖆 Logical Equivalence

Two expressions are logically equivalent when they produce the same Boolean result for every possible input.

For example:

```typescript
if (isActive === true) {
  allowAccess();
}
```

and:

```typescript
if (isActive) {
  allowAccess();
}
```

are equivalent when `isActive` is a Boolean.

But expressions involving truthy and falsy values may have different semantics depending on the language and the values involved.

In JavaScript, for example:

```typescript
const value = userInput || "default";
```

is not always equivalent to:

```typescript
const value = userInput ?? "default";
```

The first uses any falsy value as a fallback, including `0`, `false`, and `""`.

The second uses the fallback only for `null` or `undefined`.

Choose the operator that preserves the intended behavior.

### 🖆 Watch for Side Effects

Avoid moving function calls across conditions if they have side effects.

For example:

```typescript
if (isAuthorized() && recordPayment()) {
  completeOrder();
}
```

JavaScript evaluates the right-hand expression only when the left-hand expression is true.

Changing evaluation order or evaluating both expressions independently could change application behavior.

Preserve short-circuit evaluation and the original order of side effects.

# 🗁 Testing Simplified Conditionals

Conditional refactoring should be supported by tests that cover the relevant decision paths.

### 🖆 Test Every Important Branch

Consider:

```typescript
function calculateShippingCost(
  orderTotal: number,
  isExpress: boolean
): number {
  if (orderTotal >= 1000) {
    return 0;
  }

  if (isExpress) {
    return 200;
  }

  return 100;
}
```

Example tests using Jest:

```typescript
describe("calculateShippingCost", () => {
  it("returns free shipping for large orders", () => {
    expect(calculateShippingCost(1000, false)).toBe(0);
  });

  it("returns express shipping cost", () => {
    expect(calculateShippingCost(500, true)).toBe(200);
  });

  it("returns standard shipping cost", () => {
    expect(calculateShippingCost(500, false)).toBe(100);
  });

  it("prioritizes free shipping over express shipping", () => {
    expect(calculateShippingCost(1000, true)).toBe(0);
  });
});
```

The last test verifies the priority of the conditions.

### 🖆 Test Boundary Conditions

Pay attention to:

* Zero values.
* Empty strings.
* Null and undefined values.
* Minimum and maximum values.
* Exact threshold boundaries.
* Conflicting Boolean conditions.
* Missing or unsupported values.

For a condition such as:

```typescript
if (orderTotal >= 1000) {
  return 0;
}
```

Test both `1000` and a value just below it.

### 🖆 Use Decision Tables

A decision table helps identify all important combinations of conditions.

For example:

| Order total | Express shipping | Expected cost |
|---:|---|---:|
| 1000 | No | 0 |
| 1000 | Yes | 0 |
| 500 | No | 100 |
| 500 | Yes | 200 |

Decision tables are particularly useful when multiple Boolean conditions interact.

# 🗁 Common Mistakes

### 🖆 Simplifying for Fewer Lines

Shorter code is not automatically better code.

A nested ternary may contain fewer lines than a readable `if` statement but require more mental effort.

Optimize for clarity rather than line count.

### 🖆 Combining Unrelated Conditions

Do not combine conditions simply because they appear similar.

For example, account eligibility and payment authorization may have different business meanings even if both check user status.

Keep separate rules separate.

### 🖆 Overusing Guard Clauses

Excessive early returns can make a function's control flow difficult to understand, especially when resource cleanup or transaction management is involved.

Use guard clauses where they simplify the main execution path.

### 🖆 Introducing Unnecessary Abstractions

A one-line conditional does not always need a new class, strategy, or hierarchy.

Choose the simplest structure that clearly expresses the business rule.

### 🖆 Changing Logical Operators Accidentally

Replacing `&&` with `||`, changing evaluation order, or confusing `??` with `||` can introduce subtle bugs.

Verify logical equivalence rather than relying on visual similarity.

# 🗁 Practical Exercise

### 🖆 Exercise: Simplify Order Processing

Refactor the following TypeScript function:

```typescript
interface Customer {
  isActive: boolean;
  isVerified: boolean;
  membership: "basic" | "premium";
}

interface Order {
  total: number;
  items: string[];
}

function processOrder(
  customer: Customer | null,
  order: Order | null
): string {
  if (customer !== null) {
    if (order !== null) {
      if (customer.isActive === true) {
        if (customer.isVerified === true) {
          if (order.items.length > 0) {
            if (customer.membership === "premium") {
              if (order.total >= 1000) {
                return "Premium order with discount";
              } else {
                return "Premium order";
              }
            } else {
              if (order.total >= 1000) {
                return "Standard order with discount";
              } else {
                return "Standard order";
              }
            }
          } else {
            return "Empty order";
          }
        } else {
          return "Customer not verified";
        }
      } else {
        return "Inactive customer";
      }
    } else {
      return "Order not found";
    }
  } else {
    return "Customer not found";
  }
}
```

### 🖆 Requirements

* Replace unnecessary nested conditions with guard clauses.
* Remove redundant Boolean comparisons.
* Extract meaningful business predicates where appropriate.
* Avoid duplicating discount conditions.
* Preserve the exact return messages.
* Preserve the original decision priority.
* Write tests for every important branch.

### 🖆 Suggested Solution

```typescript
function isEligibleCustomer(customer: Customer): boolean {
  return customer.isActive && customer.isVerified;
}

function hasOrderItems(order: Order): boolean {
  return order.items.length > 0;
}

function isPremiumCustomer(customer: Customer): boolean {
  return customer.membership === "premium";
}

function hasDiscount(order: Order): boolean {
  return order.total >= 1000;
}

function processOrder(
  customer: Customer | null,
  order: Order | null
): string {
  if (!customer) return "Customer not found";
  if (!order) return "Order not found";
  if (!customer.isActive) return "Inactive customer";
  if (!customer.isVerified) return "Customer not verified";
  if (!hasOrderItems(order)) return "Empty order";

  const membershipLabel = isPremiumCustomer(customer)
    ? "Premium"
    : "Standard";

  const discountLabel = hasDiscount(order)
    ? " with discount"
    : "";

  return `${membershipLabel} order${discountLabel}`;
}
```

The refactored implementation preserves the original decision order and return messages while reducing nesting and repeated logic.

# 🗁 Refactoring Workflow

### 🖆 Recommended Process

1. Identify a complex conditional.
2. Understand the business rules and decision priority.
3. Identify repeated conditions and equivalent expressions.
4. Select an appropriate simplification technique.
5. Refactor one logical section at a time.
6. Review the result for behavior changes.
7. Run automated tests.
8. Review the final code for clarity.

### 🖆 Workflow Diagram

```mermaid
flowchart TD
    A["Identify complex conditional"] --> B["Understand business rules"]
    B --> C["Identify nested and repeated logic"]
    C --> D{"Choose refactoring technique"}
    D --> E["Use guard clauses"]
    D --> F["Simplify Boolean expressions"]
    D --> G["Extract predicate functions"]
    D --> H["Use lookup or polymorphism"]
    E --> I["Refactor incrementally"]
    F --> I
    G --> I
    H --> I
    I --> J["Review logical equivalence"]
    J --> K["Run tests"]
    K --> L{"Behavior preserved?"}
    L -->|No| M["Correct the refactoring"]
    M --> I
    L -->|Yes| N["Commit the change"]
```

# 🗁 Best Practices Checklist

### 🖆 Before Refactoring

* [ ] Understand the business rules.
* [ ] Identify nested conditional blocks.
* [ ] Identify repeated expressions.
* [ ] Check the order of condition evaluation.
* [ ] Identify side effects.
* [ ] Review existing tests.

### 🖆 During Refactoring

* [ ] Use guard clauses where appropriate.
* [ ] Simplify redundant Boolean comparisons.
* [ ] Extract meaningful predicate functions.
* [ ] Consolidate genuinely repeated conditions.
* [ ] Use lookup objects for fixed mappings.
* [ ] Consider polymorphism for distinct behaviors.
* [ ] Preserve the original decision priority.
* [ ] Avoid unnecessary abstractions.

### 🖆 After Refactoring

* [ ] Review all logical operators.
* [ ] Verify short-circuit behavior.
* [ ] Test every important branch.
* [ ] Test boundary conditions.
* [ ] Run linting and type checks.
* [ ] Review the final diff.
* [ ] Confirm that observable behavior remains unchanged.

# 🗁 Knowledge Check

### 🖆 Questions

1. What is conditional complexity?
2. What is a guard clause?
3. How do early returns improve readability?
4. What are De Morgan's laws?
5. When should a complex condition be extracted into a function?
6. When is a lookup object preferable to a long conditional chain?
7. When should polymorphism replace conditional logic?
8. What is the difference between `||` and `??` in JavaScript?
9. Why must short-circuit evaluation be preserved?
10. How can decision tables help with conditional testing?

### 🖆 Answers

1. The difficulty of understanding the different decision paths in conditional logic.
2. A condition that checks whether execution should stop before the main operation.
3. They remove unnecessary nesting and expose the main execution path.
4. Logical identities that transform negated conjunctions into disjunctions and negated disjunctions into conjunctions.
5. When the condition represents a meaningful business rule or is reused across multiple locations.
6. When a fixed set of input values maps to corresponding output values.
7. When different conditional branches represent distinct, extensible behaviors that can share a common interface.
8. `||` uses falsy values as fallbacks; `??` uses only `null` and `undefined`.
9. Because conditional evaluation may control side effects and whether subsequent expressions execute.
10. They make condition combinations and expected outcomes explicit, helping identify missing test cases.

# 🗁 Key Takeaways

* Conditional refactoring improves the readability of decision-making logic.
* Guard clauses reduce unnecessary nesting.
* Simple Boolean expressions are easier to understand and verify.
* Predicate functions give business rules meaningful names.
* Lookup objects are useful for fixed value mappings.
* Polymorphism can replace complex behavior-based branching.
* Not every conditional needs to be replaced by an abstraction.
* Preserve evaluation order, side effects, and decision priority.
* Test all important branches and boundary conditions.
* The objective is clearer logic with unchanged behavior.

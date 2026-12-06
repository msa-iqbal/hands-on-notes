# Code Smells

A **code smell** is a characteristic of source code that suggests a potential design problem, maintainability issue, or unnecessary complexity.

Code smells do not necessarily indicate bugs. The software may work correctly while its internal structure makes future changes difficult.

They are warning signs that a section of code may benefit from refactoring.

Common examples include:

* Long functions.
* Large classes.
* Duplicated code.
* Excessive parameters.
* Deeply nested conditionals.
* Unclear naming.
* Excessive dependencies.
* Repeated primitive values.
* Unnecessary complexity.

# 🗁 Code Smells vs Bugs

Code smells and bugs are different concepts.

| Code Smell | Bug |
|---|---|
| Indicates a possible design problem | Indicates incorrect behavior |
| May not affect current functionality | Causes behavior to violate requirements |
| Usually affects maintainability | Usually affects correctness |
| Often addressed through refactoring | Usually addressed through bug fixing |

A code smell can increase the likelihood of future bugs because complicated or tightly coupled code is harder to understand and modify safely.

# 🗁 Why Code Smells Matter

Code smells often accumulate gradually as software evolves.

For example:

1. A developer adds a feature to an existing function.
2. Another developer adds a different condition.
3. More business rules are introduced.
4. The function becomes increasingly complicated.
5. Future changes become difficult and risky.

Recognizing code smells helps developers identify structural problems before they become expensive maintenance issues.

# 🗁 Categories of Code Smells

Code smells can be grouped into several categories:

| Category | Examples |
|---|---|
| Method-level | Long Method, Long Parameter List |
| Class-level | Large Class, God Object |
| Duplication | Duplicated Code, Parallel Inheritance |
| Dependency | Feature Envy, Inappropriate Intimacy |
| Complexity | Deeply Nested Conditionals, Switch Statements |
| Data-related | Data Clumps, Primitive Obsession |
| Design-related | Shotgun Surgery, Divergent Change |
| Abstraction-related | Speculative Generality, Lazy Class |

# 🗁 Long Method

A **Long Method** occurs when a function performs too many operations or contains multiple unrelated responsibilities.

**Problematic example**

```typescript
function processOrder(order: any): void {
  if (!order.customer) {
    throw new Error("Customer is required");
  }

  if (order.items.length === 0) {
    throw new Error("Order must contain items");
  }

  let total = 0;

  for (const item of order.items) {
    total += item.price * item.quantity;
  }

  const tax = total * 0.1;
  const finalTotal = total + tax;

  console.log("Saving order");
  console.log("Sending confirmation");
  console.log("Final total:", finalTotal);
}
```

**Why it is problematic**

* Multiple responsibilities are combined.
* Individual operations are difficult to test.
* Changes to one operation can affect another.
* The function is harder to understand.

**Refactoring approach**

Use Extract Method to separate validation, calculation, persistence, and notification.

# 🗁 Large Class

A **Large Class** contains too many responsibilities, methods, or fields.

**Problematic example**

```typescript
class UserManager {
  createUser(): void {}

  updateUser(): void {}

  deleteUser(): void {}

  sendEmail(): void {}

  generateReport(): void {}

  exportCsv(): void {}

  validatePassword(): void {}
}
```

The class combines user management, messaging, reporting, exporting, and validation.

**Why it is problematic**

* Responsibilities are not clearly separated.
* Changes in unrelated features affect the same class.
* Testing becomes more complicated.
* The class may violate the Single Responsibility Principle.

**Refactoring approach**

Extract focused classes such as:

* `UserService`
* `EmailService`
* `ReportService`
* `CsvExporter`
* `PasswordValidator`

# 🗁 Duplicated Code

Duplicated code occurs when the same or very similar logic appears in multiple places.

**Problematic example**

```typescript
function calculateProductTax(price: number): number {
  return price * 0.1;
}

function calculateServiceTax(price: number): number {
  return price * 0.1;
}

function calculateDeliveryTax(price: number): number {
  return price * 0.1;
}
```

**Why it is problematic**

* Business rules are repeated.
* Changes must be applied in multiple locations.
* Implementations can become inconsistent.

**Refactoring approach**

Extract the shared calculation when the duplicated logic represents the same business rule.

```typescript
function calculateTax(
  amount: number,
  taxRate: number
): number {
  return amount * taxRate;
}
```

Not all similar-looking code should be consolidated. Two operations that happen to look alike may represent different business concepts and evolve independently.

# 🗁 Long Parameter List

A **Long Parameter List** occurs when a function accepts too many parameters.

**Problematic example**

```typescript
function createUser(
  name: string,
  email: string,
  phone: string,
  address: string,
  city: string,
  country: string,
  age: number
): void {
  console.log("Creating user");
}
```

**Why it is problematic**

* Function calls become difficult to read.
* Argument order can be confusing.
* Adding parameters makes the interface harder to maintain.

**Refactoring approach**

Introduce a parameter object.

```typescript
interface UserInput {
  name: string;
  email: string;
  phone: string;
  address: string;
  city: string;
  country: string;
  age: number;
}

function createUser(user: UserInput): void {
  console.log("Creating user:", user.name);
}
```

# 🗁 God Object

A **God Object** is a class or module that knows too much or controls too many parts of an application.

**Problematic example**

```typescript
class ApplicationManager {
  createUser(): void {}
  authenticateUser(): void {}
  processPayment(): void {}
  sendEmail(): void {}
  generateInvoice(): void {}
  manageInventory(): void {}
  generateReports(): void {}
}
```

**Why it is problematic**

* It becomes a central dependency.
* Responsibilities are tightly coupled.
* Small changes can have widespread consequences.
* Independent testing becomes difficult.

**Refactoring approach**

Separate responsibilities into domain-focused services and coordinate them through appropriate application-level components.

# 🗁 Feature Envy

**Feature Envy** occurs when a method uses the data or behavior of another object more extensively than that of its own class.

**Problematic example**

```typescript
class Order {
  customer: {
    name: string;
    membershipLevel: string;
  };

  constructor(
    customer: {
      name: string;
      membershipLevel: string;
    }
  ) {
    this.customer = customer;
  }
}

class Invoice {
  calculateDiscount(order: Order): number {
    if (order.customer.membershipLevel === "premium") {
      return 0.2;
    }

    if (order.customer.membershipLevel === "regular") {
      return 0.1;
    }

    return 0;
  }
}
```

The invoice class contains logic that depends heavily on customer membership information.

**Refactoring approach**

Move the relevant behavior to a class that owns the membership rules, if that responsibility belongs to the customer or membership domain.

```typescript
class Customer {
  constructor(
    public membershipLevel: string
  ) {}

  getDiscountRate(): number {
    switch (this.membershipLevel) {
      case "premium":
        return 0.2;

      case "regular":
        return 0.1;

      default:
        return 0;
    }
  }
}

class Invoice {
  calculateDiscount(
    order: Order,
    subtotal: number
  ): number {
    return subtotal * order.customer.getDiscountRate();
  }
}
```

# 🗁 Data Clumps

**Data Clumps** occur when the same group of values repeatedly appears together across functions, methods, or classes.

**Problematic example**

```typescript
function createAddress(
  street: string,
  city: string,
  postalCode: string,
  country: string
): void {
  console.log(street, city, postalCode, country);
}

function updateAddress(
  street: string,
  city: string,
  postalCode: string,
  country: string
): void {
  console.log(street, city, postalCode, country);
}
```

**Refactoring approach**

Group the related values into a meaningful object.

```typescript
interface Address {
  street: string;
  city: string;
  postalCode: string;
  country: string;
}

function createAddress(address: Address): void {
  console.log(address);
}

function updateAddress(address: Address): void {
  console.log(address);
}
```

# 🗁 Primitive Obsession

**Primitive Obsession** occurs when primitive types such as strings, numbers, and booleans represent complex domain concepts without sufficient validation or encapsulation.

**Problematic example**

```typescript
function transferMoney(
  fromAccount: string,
  toAccount: string,
  amount: number
): void {
  console.log(fromAccount, toAccount, amount);
}
```

The function accepts arbitrary strings and numbers without representing account identity or monetary constraints.

**Refactoring approach**

Introduce domain-specific types.

```typescript
type AccountId = string;

class Money {
  constructor(
    public readonly amount: number,
    public readonly currency: string
  ) {
    if (!Number.isFinite(amount) || amount <= 0) {
      throw new Error("Invalid amount");
    }

    if (!currency) {
      throw new Error("Currency is required");
    }
  }
}

function transferMoney(
  fromAccount: AccountId,
  toAccount: AccountId,
  amount: Money
): void {
  console.log(fromAccount, toAccount, amount);
}
```

For financial systems, a production implementation should also consider currency precision, rounding, and transaction invariants.

# 🗁 Deeply Nested Conditionals

Deeply nested conditionals make control flow difficult to follow.

**Problematic example**

```typescript
function processPayment(
  user: any,
  payment: any
): string {
  if (user) {
    if (user.active) {
      if (payment) {
        if (payment.amount > 0) {
          return "Payment processed";
        }
      }
    }
  }

  return "Payment rejected";
}
```

**Refactoring approach**

Use guard clauses to handle invalid conditions early.

```typescript
function processPayment(
  user: any,
  payment: any
): string {
  if (!user) {
    return "Payment rejected";
  }

  if (!user.active) {
    return "Payment rejected";
  }

  if (!payment || payment.amount <= 0) {
    return "Payment rejected";
  }

  return "Payment processed";
}
```

# 🗁 Switch Statements

Repeated switch statements based on the same type or condition may indicate that behavior should be organized differently.

**Problematic example**

```typescript
function calculateShipping(
  method: string,
  weight: number
): number {
  switch (method) {
    case "standard":
      return weight * 2;

    case "express":
      return weight * 5;

    case "overnight":
      return weight * 10;

    default:
      throw new Error("Unsupported shipping method");
  }
}
```

A switch statement is not automatically a code smell. It becomes problematic when the same branching logic is repeated or changes frequently.

**Refactoring approach**

For interchangeable behaviors, consider the Strategy Pattern.

```typescript
interface ShippingStrategy {
  calculate(weight: number): number;
}

class StandardShipping implements ShippingStrategy {
  calculate(weight: number): number {
    return weight * 2;
  }
}

class ExpressShipping implements ShippingStrategy {
  calculate(weight: number): number {
    return weight * 5;
  }
}

class OvernightShipping implements ShippingStrategy {
  calculate(weight: number): number {
    return weight * 10;
  }
}

class ShippingCalculator {
  constructor(
    private readonly strategy: ShippingStrategy
  ) {}

  calculate(weight: number): number {
    return this.strategy.calculate(weight);
  }
}
```

# 🗁 Divergent Change

**Divergent Change** occurs when a single class must be modified for several unrelated reasons.

For example, a class may change whenever:

* Customer registration rules change.
* Email delivery rules change.
* Reporting requirements change.

This suggests that unrelated responsibilities may have been combined.

**Refactoring approach**

Separate the responsibilities into focused modules or classes.

# 🗁 Shotgun Surgery

**Shotgun Surgery** occurs when one logical change requires modifications across many different classes or files.

For example, changing a tax calculation rule might require updating several unrelated services because the same business logic has been duplicated.

**Refactoring approach**

Centralize shared business rules in an appropriate domain component and reduce unnecessary duplication.

# 🗁 Inappropriate Intimacy

**Inappropriate Intimacy** occurs when two classes depend too heavily on each other's internal implementation details.

Examples include:

* Frequent access to private or internal state through workarounds.
* Excessive mutual dependencies.
* Classes that cannot be modified independently.
* One class relying on another class's internal data structure.

**Refactoring approach**

Improve encapsulation, introduce clearer interfaces, and move related responsibilities to appropriate components.

# 🗁 Parallel Inheritance Hierarchies

Parallel Inheritance Hierarchies occur when creating a subclass in one hierarchy consistently requires creating another corresponding subclass in a separate hierarchy.

This can create unnecessary class proliferation and maintenance overhead.

**Refactoring approach**

Consider combining related responsibilities, using composition, or replacing one inheritance hierarchy with a more flexible object relationship.

# 🗁 Lazy Class

A **Lazy Class** is a class that performs so little work that maintaining a separate class provides little benefit.

For example:

```typescript
class UserNameFormatter {
  format(name: string): string {
    return name.trim();
  }
}
```

If this class has no meaningful responsibility beyond a trivial operation, it may be unnecessary.

**Refactoring approach**

Inline the class behavior into an appropriate existing component, provided doing so does not introduce unrelated responsibilities.

# 🗁 Speculative Generality

**Speculative Generality** occurs when developers introduce abstractions, extension points, or complex hierarchies for hypothetical future requirements.

**Problematic example**

```typescript
interface AbstractUserProcessingFactory {
  createAdvancedUserProcessingStrategy(): unknown;
}

abstract class BaseUserProcessingStrategy {
  abstract processAdvancedUserWorkflow(): void;
}

class DefaultUserProcessingStrategy
  extends BaseUserProcessingStrategy {
  processAdvancedUserWorkflow(): void {
    console.log("Processing user");
  }
}
```

If the application only needs one simple operation, this architecture may introduce unnecessary complexity.

**Refactoring approach**

Remove unused abstractions and implement the simplest design that satisfies actual requirements.

# 🗁 Middle Man

A **Middle Man** is a class or method that primarily delegates calls to another object without adding meaningful behavior.

**Problematic example**

```typescript
class UserRepository {
  findUser(id: string): unknown {
    return database.findUser(id);
  }
}

class UserService {
  constructor(
    private readonly repository: UserRepository
  ) {}

  findUser(id: string): unknown {
    return this.repository.findUser(id);
  }
}
```

Delegation is not inherently problematic. A service may intentionally enforce business rules, authorization, or transaction boundaries.

It becomes a smell when the intermediary contributes no meaningful responsibility and unnecessarily complicates the call chain.

**Refactoring approach**

Remove unnecessary delegation or place the operation in the component that appropriately owns it.

# 🗁 Comments as a Code Smell

Excessive or misleading comments may indicate that implementation is difficult to understand.

**Problematic example**

```typescript
// Increase count by one
count++;

// Check whether user is active
if (user.active) {
  // Continue processing
}
```

These comments repeat what the code already expresses.

**Refactoring approach**

Prefer meaningful names and clear implementation.

Comments remain valuable when they explain:

* Why a particular decision was made.
* Important business constraints.
* Non-obvious algorithms.
* Security considerations.
* Workarounds and external dependencies.

# 🗁 Code Smell Detection Workflow

```mermaid id="xj7z3w"
flowchart TD
    A["Inspect Existing Code"] --> B["Identify Suspicious Patterns"]
    B --> C["Evaluate Maintainability Impact"]
    C --> D{"Meaningful Design Problem?"}
    D -->|No| E["Leave Code Unchanged"]
    D -->|Yes| F["Select Refactoring Technique"]
    F --> G["Add or Review Tests"]
    G --> H["Refactor Incrementally"]
    H --> I["Run Validation"]
    I --> J{"Behavior Preserved?"}
    J -->|No| K["Investigate or Revert"]
    K --> H
    J -->|Yes| L["Review and Commit"]
```

# 🗁 Prioritizing Code Smells

Not every code smell deserves immediate attention.

Prioritize based on:

| Factor | Question |
|---|---|
| Change frequency | Is this code modified frequently? |
| Complexity | Is the implementation difficult to understand? |
| Defect history | Does this area regularly produce bugs? |
| Dependency impact | Does it affect many components? |
| Business importance | Is the code part of a critical workflow? |
| Refactoring risk | Can the change be validated safely? |
| Maintenance cost | Does the current structure slow development? |

A frequently modified, highly complex payment module may deserve more attention than a stable utility function with a minor naming inconsistency.

# 🗁 Static Analysis and Detection Tools

Developers can use automated tools to identify potential code smells.

**ESLint**

Detects many JavaScript and TypeScript code-quality issues through configurable rules.

**SonarQube**

Analyzes source code for maintainability issues, code smells, bugs, and security-related findings.

**TypeScript Compiler**

Detects type errors and certain structural inconsistencies.

**IDE inspection tools**

Identify duplicated code, unused variables, overly complex methods, and possible refactoring opportunities.

Automated detection is useful, but tools cannot fully understand business context. A reported smell should be evaluated before refactoring.

# 🗁 Practical Exercise

Inspect an existing TypeScript application and identify at least eight code smells.

For each finding:

1. Record the file and function or class.
2. Identify the smell.
3. Explain why it affects maintainability.
4. Estimate its impact.
5. Select an appropriate refactoring technique.
6. Add or review tests.
7. Apply a small refactoring.
8. Verify the original behavior.
9. Document the improvement.

Try to identify these specific smells:

* Long Method.
* Large Class.
* Duplicated Code.
* Long Parameter List.
* Primitive Obsession.
* Deeply Nested Conditionals.
* Feature Envy.
* God Object.

# 🗁 Knowledge Check

**What is a code smell?**

A suspicious characteristic of code that may indicate a design or maintainability problem.

**Is every code smell a bug?**

No. Code smells indicate potential structural problems, not necessarily incorrect behavior.

**What is the difference between Divergent Change and Shotgun Surgery?**

Divergent Change means one class changes for multiple unrelated reasons. Shotgun Surgery means one logical change requires modifications across many classes.

**What is Feature Envy?**

A method that depends more heavily on another object's data or behavior than its own.

**What is Primitive Obsession?**

Overusing primitive types to represent domain concepts that would benefit from stronger types or encapsulation.

**Why is a switch statement not always a code smell?**

A switch statement can be a clear and appropriate solution. It becomes problematic when repeated branching creates duplication or makes extension difficult.

**Should every code smell be removed?**

No. Refactoring should be based on maintainability impact, business context, and engineering cost.

# 🗁 Key Takeaways

* Code smells are warning signs of potential design problems.
* They do not necessarily indicate functional bugs.
* Common smells include Long Method, Large Class, God Object, and Duplicated Code.
* Feature Envy and Inappropriate Intimacy indicate problematic object relationships.
* Data Clumps and Primitive Obsession indicate weaknesses in data modeling.
* Divergent Change and Shotgun Surgery reveal different maintenance problems.
* Refactoring techniques help eliminate or reduce code smells.
* Static analysis tools can identify suspicious patterns.
* Business context determines whether a code smell should be addressed.
* Incremental refactoring supported by tests improves maintainability.

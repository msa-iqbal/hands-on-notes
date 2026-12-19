# Extract Method

**Extract Method** is a refactoring technique that moves a logical block of code from an existing function into a separate, well-named function.

The original function then calls the extracted function instead of containing all the implementation details.

The primary purpose is to improve readability, reduce complexity, eliminate repeated logic, and make individual operations easier to understand and test.

Extract Method is particularly useful when a function performs several distinct operations or contains a block of code that can be understood independently.

# 🗁 Why Extract Method Matters

Consider a function that performs several operations:

```typescript
function processOrder(order: any): void {
  console.log("Validating order");

  if (!order.customer) {
    throw new Error("Customer is required");
  }

  if (order.items.length === 0) {
    throw new Error("Order must contain items");
  }

  console.log("Calculating total");

  let total = 0;

  for (const item of order.items) {
    total += item.price * item.quantity;
  }

  console.log("Saving order:", total);
}
```

The function handles validation, calculation, and persistence.

Although it works, the implementation combines multiple logical operations.

Extract Method separates these responsibilities into smaller functions.

# 🗁 Before and After Refactoring

**Before refactoring**

```typescript
interface OrderItem {
  price: number;
  quantity: number;
}

interface Order {
  customer: string;
  items: OrderItem[];
}

function processOrder(order: Order): void {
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

  console.log("Saving order:", total);
}
```

**After refactoring**

```typescript
interface OrderItem {
  price: number;
  quantity: number;
}

interface Order {
  customer: string;
  items: OrderItem[];
}

function validateOrder(order: Order): void {
  if (!order.customer) {
    throw new Error("Customer is required");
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

function saveOrder(total: number): void {
  console.log("Saving order:", total);
}

function processOrder(order: Order): void {
  validateOrder(order);

  const total = calculateOrderTotal(order);

  saveOrder(total);
}
```

The refactored implementation communicates the workflow through meaningful function names.

Each function has a focused purpose.

# 🗁 How Extract Method Works

The technique follows a straightforward process:

1. Identify a logical block of code.
2. Determine the responsibility of that block.
3. Identify the variables and values it uses.
4. Determine which values must be passed as parameters.
5. Determine whether the block produces a return value.
6. Create a new function with a meaningful name.
7. Move the selected statements into the new function.
8. Replace the original block with a function call.
9. Run tests to verify behavior.

# 🗁 Extract Method Workflow

```mermaid
flowchart TD
    A["Identify a Logical Code Block"] --> B["Understand Its Responsibility"]
    B --> C["Identify Required Variables"]
    C --> D["Determine Parameters and Return Value"]
    D --> E["Create a New Function"]
    E --> F["Move the Selected Statements"]
    F --> G["Replace Original Code with Function Call"]
    G --> H["Run Tests"]
    H --> I{"Behavior Preserved?"}
    I -->|No| J["Investigate and Correct"]
    J --> H
    I -->|Yes| K["Review Function Name and Structure"]
```

# 🗁 Extract Method with Parameters

Sometimes the extracted code depends on variables declared outside the selected block.

Those values should be passed as parameters.

**Before refactoring**

```typescript
function calculateInvoice(
  price: number,
  quantity: number,
  taxRate: number
): number {
  const subtotal = price * quantity;

  const tax = subtotal * taxRate;

  return subtotal + tax;
}
```

**After refactoring**

```typescript
function calculateSubtotal(
  price: number,
  quantity: number
): number {
  return price * quantity;
}

function calculateTax(
  subtotal: number,
  taxRate: number
): number {
  return subtotal * taxRate;
}

function calculateInvoice(
  price: number,
  quantity: number,
  taxRate: number
): number {
  const subtotal = calculateSubtotal(price, quantity);

  const tax = calculateTax(subtotal, taxRate);

  return subtotal + tax;
}
```

The extracted functions receive the data required to perform their operations.

# 🗁 Extract Method with Return Values

When an extracted block calculates a result, return that result to the calling function.

**Before refactoring**

```typescript
function getUserStatus(user: {
  active: boolean;
  verified: boolean;
}): string {
  if (user.active && user.verified) {
    return "Active";
  }

  return "Inactive";
}
```

**After refactoring**

```typescript
interface User {
  active: boolean;
  verified: boolean;
}

function isUserEligible(user: User): boolean {
  return user.active && user.verified;
}

function getUserStatus(user: User): string {
  return isUserEligible(user)
    ? "Active"
    : "Inactive";
}
```

The extracted function returns a boolean that represents the condition.

# 🗁 Extract Method with Local Variables

Local variables require special attention during extraction.

Consider:

```typescript
function generateReport(): void {
  const users = [
    { name: "Alice", active: true },
    { name: "Bob", active: false },
    { name: "Charlie", active: true }
  ];

  let activeCount = 0;

  for (const user of users) {
    if (user.active) {
      activeCount++;
    }
  }

  console.log("Active users:", activeCount);
}
```

The counting logic can be extracted.

```typescript
interface User {
  name: string;
  active: boolean;
}

function countActiveUsers(users: User[]): number {
  return users.filter(user => user.active).length;
}

function generateReport(): void {
  const users: User[] = [
    { name: "Alice", active: true },
    { name: "Bob", active: false },
    { name: "Charlie", active: true }
  ];

  const activeCount = countActiveUsers(users);

  console.log("Active users:", activeCount);
}
```

The extracted function receives the required collection and returns the calculated count.

# 🗁 Extract Method for Conditional Logic

Complex conditional expressions can also be extracted into descriptive functions.

**Before refactoring**

```typescript
function canAccessDashboard(user: {
  active: boolean;
  verified: boolean;
  role: string;
}): boolean {
  return user.active &&
    user.verified &&
    (user.role === "admin" || user.role === "manager");
}
```

**After refactoring**

```typescript
interface User {
  active: boolean;
  verified: boolean;
  role: string;
}

function hasDashboardRole(user: User): boolean {
  return user.role === "admin" ||
    user.role === "manager";
}

function canAccessDashboard(user: User): boolean {
  return user.active &&
    user.verified &&
    hasDashboardRole(user);
}
```

The function name communicates the meaning of the role condition.

# 🗁 Extract Method in Classes

Extract Method can improve class methods without introducing unnecessary classes.

**Before refactoring**

```typescript
class RegistrationService {
  register(email: string, password: string): void {
    if (!email.includes("@")) {
      throw new Error("Invalid email");
    }

    if (password.length < 8) {
      throw new Error("Password is too short");
    }

    console.log("Creating account");
    console.log("Sending welcome email");
  }
}
```

**After refactoring**

```typescript
class RegistrationService {
  register(email: string, password: string): void {
    this.validateInput(email, password);

    this.createAccount();

    this.sendWelcomeEmail();
  }

  private validateInput(
    email: string,
    password: string
  ): void {
    if (!email.includes("@")) {
      throw new Error("Invalid email");
    }

    if (password.length < 8) {
      throw new Error("Password is too short");
    }
  }

  private createAccount(): void {
    console.log("Creating account");
  }

  private sendWelcomeEmail(): void {
    console.log("Sending welcome email");
  }
}
```

The public method now expresses the registration workflow, while private methods contain the implementation details.

# 🗁 Choosing Good Function Names

A meaningful function name should communicate what the operation does.

Prefer names such as:

* `validateOrder()`
* `calculateInvoiceTotal()`
* `sendWelcomeEmail()`
* `findActiveUsers()`
* `formatCurrency()`
* `hasPermission()`
* `generateMonthlyReport()`

Avoid vague names such as:

* `process()`
* `handle()`
* `execute()`
* `doWork()`
* `check()`
* `performAction()`

Generic names may be appropriate in certain interfaces or abstractions, but extracted functions should generally communicate their specific responsibility.

# 🗁 Extract Method vs Extract Class

These techniques solve different structural problems.

| Extract Method | Extract Class |
|---|---|
| Moves a code block into a function | Moves responsibilities into a new class |
| Improves function-level organization | Improves class-level organization |
| Usually keeps behavior in the same class or module | Introduces a separate class |
| Useful for long or complicated methods | Useful for classes with multiple responsibilities |

Start with Extract Method when a function is too complicated.

Consider Extract Class when the class itself contains unrelated responsibilities that deserve independent ownership.

# 🗁 Common Mistakes

Avoid these mistakes when applying Extract Method:

* Creating functions that are too small to provide meaningful clarity.
* Choosing vague function names.
* Passing too many unrelated parameters.
* Returning values that could be handled more simply.
* Moving code without understanding variable dependencies.
* Changing business logic while extracting code.
* Creating unnecessary abstractions.
* Introducing side effects that make functions harder to test.
* Extracting tightly coupled statements into a function that does not improve readability.

A function should represent a meaningful operation, not merely a smaller number of lines.

# 🗁 Best Practices

* Extract logically related statements together.
* Give each function one clear responsibility.
* Use descriptive names.
* Keep parameter lists manageable.
* Return calculated values explicitly.
* Prefer predictable inputs and outputs.
* Avoid unnecessary shared mutable state.
* Keep side effects visible.
* Preserve the original execution order.
* Run tests after each meaningful extraction.
* Avoid extracting code solely to reduce line count.

# 🗁 IDE Support

Modern development environments provide automated Extract Method functionality.

**Visual Studio Code**

With suitable language support:

1. Select the code block.
2. Open the Quick Fix or Refactor menu.
3. Choose Extract to function or Extract to method.
4. Review the generated function name.
5. Verify parameters and return values.
6. Apply the refactoring.
7. Run tests.

**JetBrains IDEs**

WebStorm and IntelliJ-based IDEs provide dedicated Extract Method refactoring actions that can identify local variables, parameters, and return values.

Automated refactoring is helpful, but the developer remains responsible for validating the resulting design and behavior.

# 🗁 Testing Extracted Methods

After extraction, verify:

* The original function still performs the same workflow.
* Extracted functions produce expected results.
* Parameters are passed correctly.
* Return values are handled correctly.
* Exceptions are preserved.
* Execution order remains unchanged.
* Side effects occur in the expected places.
* Edge cases remain covered.

For pure extracted functions, unit tests are especially straightforward because their outputs depend only on their inputs.

# 🗁 Practical Exercise

Create a TypeScript application that processes employee payroll.

Start with one function that performs all these operations:

1. Validate employee information.
2. Calculate basic salary.
3. Calculate allowances.
4. Calculate deductions.
5. Calculate final salary.
6. Generate a payroll summary.

Refactor the implementation using Extract Method.

Suggested functions:

```typescript
validateEmployee()
calculateBasicSalary()
calculateAllowances()
calculateDeductions()
calculateNetSalary()
generatePayrollSummary()
```

Requirements:

* Define suitable TypeScript interfaces.
* Use meaningful function names.
* Pass required values through parameters.
* Return calculated results explicitly.
* Preserve the original calculation rules.
* Add unit tests for the extracted functions.
* Verify that the complete payroll workflow still works.

# 🗁 Knowledge Check

**What is Extract Method?**

A refactoring technique that moves a logical block of code into a separate, well-named function.

**When should Extract Method be used?**

When a function contains distinct logical operations, complicated blocks, or duplicated functionality.

**How are external variables handled during extraction?**

They are passed as parameters or accessed through an appropriate scope when that is intentional.

**What should happen when an extracted block calculates a result?**

The extracted function should generally return that result to its caller.

**Does Extract Method always require creating a new class?**

No. It creates a function or method, not necessarily a class.

**What is the difference between Extract Method and Extract Class?**

Extract Method improves function-level organization, while Extract Class separates responsibilities into a new class.

**Why are meaningful function names important?**

They communicate intent and allow developers to understand the workflow without reading every implementation detail.

# 🗁 Key Takeaways

* Extract Method is a fundamental refactoring technique.
* It separates logical operations into focused functions.
* It improves readability and reduces function complexity.
* Parameters communicate required inputs.
* Return values communicate calculated results.
* Meaningful names make workflows easier to understand.
* It can be applied to standalone functions and class methods.
* Automated IDE support makes extraction easier.
* Tests help verify that behavior remains unchanged.
* Extract meaningful operations rather than splitting code arbitrarily.

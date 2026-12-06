# Functions

Functions are fundamental building blocks of software. They encapsulate operations, organize business logic, reduce duplication, and provide reusable units of behavior.

A well-designed function performs a clearly defined task, communicates its purpose through its name, accepts appropriate inputs, and produces predictable results.

Poorly designed functions often become difficult to understand because they contain too many responsibilities, excessive parameters, deeply nested conditions, hidden side effects, or complicated control flow.

Clean function design focuses on making behavior understandable, predictable, testable, and maintainable.

# 🗁 What Is a Function?

A function is a reusable block of code that performs a specific operation. It can accept inputs called parameters, execute instructions, and optionally return a result.

JavaScript example:

```javascript
function calculateTotal(price, quantity) {
  return price * quantity;
}

const total = calculateTotal(100, 5);

console.log(total); // 500
```

In this example:

* `calculateTotal` is the function name.
* `price` and `quantity` are parameters.
* `100` and `5` are arguments.
* The multiplication is the function's operation.
* `return` provides the result.

# 🗁 Characteristics of Good Functions

A well-designed function should generally have the following characteristics:

| Characteristic | Explanation |
|---|---|
| Single Responsibility | Focuses on one cohesive task |
| Meaningful Name | Communicates its purpose |
| Small Scope | Avoids unnecessary operations |
| Few Parameters | Minimizes input complexity |
| Clear Return Value | Provides predictable output |
| Low Side Effects | Avoids unexpected external changes |
| Testability | Can be verified independently |
| Consistency | Follows project conventions |
| Reusability | Can be used where the same behavior is required |

These are design guidelines, not absolute restrictions. A function's appropriate size and structure depend on its responsibilities and domain.

# 🗁 Functions Should Do One Thing

A function should perform one cohesive responsibility at a single level of abstraction.

Consider a function that validates user information, saves a record, sends an email, and generates a report.

**Poor implementation:**

```javascript
async function registerUser(user) {
  if (!user.name || !user.email) {
    throw new Error("Invalid user");
  }

  const savedUser = await database.users.insert(user);

  await emailService.sendWelcomeEmail(savedUser);

  await reportService.generateUserReport(savedUser);

  return savedUser;
}
```

This function combines validation, persistence, communication, and reporting.

**Improved implementation:**

```javascript
function validateUser(user) {
  if (!user.name || !user.email) {
    throw new Error("Invalid user");
  }
}

async function saveUser(user, userRepository) {
  return userRepository.create(user);
}

async function sendWelcomeEmail(user, emailService) {
  return emailService.sendWelcomeEmail(user);
}

async function registerUser(user, dependencies) {
  validateUser(user);

  const savedUser = await saveUser(
    user,
    dependencies.userRepository
  );

  await sendWelcomeEmail(
    savedUser,
    dependencies.emailService
  );

  return savedUser;
}
```

The improved implementation separates individual responsibilities while keeping the registration workflow understandable.

The report-generation operation should be added through an appropriate workflow if it is genuinely required. Splitting code into functions is not automatically beneficial if it creates excessive indirection.

# 🗁 Keep Functions Small

Small functions are generally easier to understand, test, and modify.

However, there is no universal rule that every function must contain a specific number of lines.

The more important questions are:

* Does the function have a clear purpose?
* Can its behavior be understood quickly?
* Does it contain unrelated operations?
* Does it have excessive branching or nesting?
* Can its responsibilities be separated meaningfully?

**Difficult-to-read implementation:**

```javascript
function calculateOrderTotal(order) {
  let total = 0;

  for (const item of order.items) {
    if (item.quantity > 0) {
      if (item.discount) {
        total +=
          item.price *
          item.quantity *
          (1 - item.discount / 100);
      } else {
        total += item.price * item.quantity;
      }
    }
  }

  if (order.shippingCost) {
    total += order.shippingCost;
  }

  if (order.taxRate) {
    total += total * order.taxRate / 100;
  }

  return total;
}
```

**Improved implementation:**

```javascript
function calculateItemTotal(item) {
  const subtotal = item.price * item.quantity;
  const discount = item.discount ?? 0;

  return subtotal * (1 - discount / 100);
}

function calculateSubtotal(items) {
  return items.reduce(
    (total, item) => total + calculateItemTotal(item),
    0
  );
}

function calculateTax(amount, taxRate) {
  return amount * taxRate / 100;
}

function calculateOrderTotal(order) {
  const subtotal = calculateSubtotal(order.items);
  const shippingCost = order.shippingCost ?? 0;
  const tax = calculateTax(subtotal, order.taxRate ?? 0);

  return subtotal + shippingCost + tax;
}
```

The improved implementation separates calculation responsibilities and makes the overall process easier to follow.

Real-world financial calculations should also define rounding, currency precision, discount rules, and whether shipping is taxable.

# 🗁 Use Meaningful Function Names

Function names should communicate what the function does.

Prefer action-oriented names:

```javascript
function createUser() {}
function updateOrder() {}
function calculateTax() {}
function validatePassword() {}
function sendNotification() {}
function deleteExpiredSessions() {}
```

Avoid vague names:

```javascript
function process() {}
function handle() {}
function execute() {}
function manage() {}
function doWork() {}
```

A generic name can be acceptable when its context makes the behavior clear, but specific names are preferable when the operation is known.

# 🗁 Function Parameters

Parameters represent the inputs a function requires.

Too many parameters can make a function difficult to understand and use correctly.

**Poor implementation:**

```javascript
function createUser(
  firstName,
  lastName,
  email,
  password,
  age,
  country,
  city,
  role
) {
  // User creation
}
```

A caller must remember the meaning and order of many arguments.

**Improved implementation:**

```javascript
function createUser(userData) {
  const {
    firstName,
    lastName,
    email,
    password,
    age,
    country,
    city,
    role
  } = userData;

  // User creation
}

createUser({
  firstName: "Alex",
  lastName: "Morgan",
  email: "alex@example.com",
  password: "secure-password",
  age: 28,
  country: "Bangladesh",
  city: "Dhaka",
  role: "customer"
});
```

Object parameters improve readability when a function requires several related values.

Avoid blindly converting every function into an object-parameter function. Simple operations often benefit from direct parameters.

# 🗁 The Ideal Number of Parameters

A useful guideline is to keep the number of parameters manageable.

| Parameter Count | General Recommendation |
|---|---|
| Zero | Useful for operations that need no external input |
| One | Usually straightforward |
| Two | Often easy to understand |
| Three | Requires attention to parameter clarity |
| Four or more | Consider grouping related inputs or redesigning the function |

The number of parameters alone does not determine quality. A function with four clear parameters may be better than one with a complicated configuration object.

# 🗁 Avoid Boolean Flag Parameters

Boolean parameters can make function calls difficult to understand.

**Poor implementation:**

```javascript
function createReport(data, true, false) {
  // Report generation
}
```

The meaning of the Boolean arguments is unclear.

Even with named variables:

```javascript
function createReport(data, includeCharts, sendEmail) {
  // Report generation
}

createReport(data, true, false);
```

The call still requires the reader to inspect the function signature.

**Improved implementation:**

```javascript
function createReport(data, options) {
  const {
    includeCharts = false,
    sendEmail = false
  } = options;

  // Report generation
}

createReport(data, {
  includeCharts: true,
  sendEmail: false
});
```

For substantially different operations, separate functions may be more appropriate than configuration flags.

# 🗁 Functions Should Have Clear Return Values

A function should provide a predictable result contract.

**Inconsistent implementation:**

```javascript
function findUser(id) {
  if (id === 1) {
    return {
      id: 1,
      name: "Alex"
    };
  }

  return false;
}
```

The function returns an object or a Boolean, requiring callers to understand multiple unrelated result types.

**Improved implementation:**

```javascript
function findUser(id) {
  if (id === 1) {
    return {
      id: 1,
      name: "Alex"
    };
  }

  return null;
}
```

The return contract is now an object or `null`.

In TypeScript, the contract can be expressed explicitly:

```typescript
interface User {
  id: number;
  name: string;
}

function findUser(id: number): User | null {
  if (id === 1) {
    return {
      id: 1,
      name: "Alex"
    };
  }

  return null;
}
```

For more complex operations, a discriminated result type can represent success and failure clearly.

```typescript
type Result<T> =
  | { success: true; data: T }
  | { success: false; error: string };

function findUser(id: number): Result<User> {
  if (id === 1) {
    return {
      success: true,
      data: {
        id: 1,
        name: "Alex"
      }
    };
  }

  return {
    success: false,
    error: "User not found"
  };
}
```

# 🗁 Avoid Unexpected Side Effects

A side effect occurs when a function changes something outside its local execution context.

Examples include:

* Updating a database.
* Modifying global variables.
* Writing to a file.
* Sending an HTTP request.
* Publishing an event.
* Changing an external object.

Side effects are not inherently bad. Most useful applications require them. The important objective is to make them predictable and appropriately controlled.

**Function with a hidden side effect:**

```javascript
let totalPrice = 0;

function calculatePrice(price, quantity) {
  totalPrice = price * quantity;

  return totalPrice;
}
```

The function name suggests a calculation, but it also modifies global state.

**Improved implementation:**

```javascript
function calculatePrice(price, quantity) {
  return price * quantity;
}

const totalPrice = calculatePrice(100, 5);
```

The improved function is easier to test because its result depends only on its inputs.

# 🗁 Pure Functions

A pure function has two important properties:

* Given the same inputs, it always produces the same output.
* It does not cause observable side effects.

Example:

```javascript
function calculateDiscount(price, percentage) {
  return price * percentage / 100;
}

console.log(calculateDiscount(200, 10)); // 20
console.log(calculateDiscount(200, 10)); // 20
```

An impure function:

```javascript
let discountRate = 10;

function calculateDiscount(price) {
  return price * discountRate / 100;
}
```

The result depends on external mutable state.

Pure functions provide several advantages:

* Easier unit testing.
* Predictable behavior.
* Easier debugging.
* Better opportunities for reuse.
* Safer parallel execution in appropriate contexts.

Not every function should be pure. Database access, network communication, and other I/O operations necessarily interact with external systems.

# 🗁 Avoid Deep Nesting

Deeply nested conditions make control flow difficult to understand.

**Poor implementation:**

```javascript
function processPayment(user, order) {
  if (user) {
    if (user.isActive) {
      if (order) {
        if (order.total > 0) {
          return chargePayment(order);
        }
      }
    }
  }

  return false;
}
```

**Improved implementation using guard clauses:**

```javascript
function processPayment(user, order) {
  if (!user) {
    return false;
  }

  if (!user.isActive) {
    return false;
  }

  if (!order || order.total <= 0) {
    return false;
  }

  return chargePayment(order);
}
```

Guard clauses handle invalid conditions early and keep the main execution path easy to identify.

For real payment systems, these checks must be supported by appropriate authorization, transactional behavior, and error handling.

# 🗁 Avoid Magic Numbers and Strings

Magic values are unexplained literals embedded directly in business logic.

**Poor implementation:**

```javascript
function calculateShipping(weight) {
  if (weight > 20) {
    return 150;
  }

  return 80;
}
```

The meaning of `20`, `150`, and `80` is not obvious.

**Improved implementation:**

```javascript
const HEAVY_PACKAGE_THRESHOLD_KG = 20;
const HEAVY_PACKAGE_SHIPPING_FEE = 150;
const STANDARD_SHIPPING_FEE = 80;

function calculateShipping(weightKg) {
  if (weightKg > HEAVY_PACKAGE_THRESHOLD_KG) {
    return HEAVY_PACKAGE_SHIPPING_FEE;
  }

  return STANDARD_SHIPPING_FEE;
}
```

Named constants explain the purpose of values and simplify future changes.

# 🗁 Avoid Duplicate Logic

Duplicated logic increases the risk of inconsistent behavior.

**Poor implementation:**

```javascript
function calculateEmployeeBonus(salary) {
  return salary * 0.10;
}

function calculateManagerBonus(salary) {
  return salary * 0.10;
}
```

**Improved implementation:**

```javascript
const DEFAULT_BONUS_RATE = 0.10;

function calculateBonus(salary, bonusRate = DEFAULT_BONUS_RATE) {
  return salary * bonusRate;
}

const employeeBonus = calculateBonus(50000);
const managerBonus = calculateBonus(80000);
```

This is appropriate when both calculations represent the same business rule. If employee and manager bonuses have different policies or are expected to evolve independently, separate domain-specific functions may be clearer.

# 🗁 Function Abstraction Levels

Functions are easier to understand when their statements operate at a consistent level of abstraction.

Consider an order-processing workflow:

```javascript
async function processOrder(order) {
  validateOrder(order);

  const payment = await chargeCustomer(order);

  await saveOrder(order, payment);

  await sendConfirmation(order);
}
```

This function describes the workflow without exposing every implementation detail.

Each operation can be understood independently:

```javascript
function validateOrder(order) {
  // Validate order details
}

async function chargeCustomer(order) {
  // Process payment
}

async function saveOrder(order, payment) {
  // Persist order and payment details
}

async function sendConfirmation(order) {
  // Send confirmation notification
}
```

This approach separates the high-level workflow from lower-level implementation details.

# 🗁 Function Composition

Function composition combines smaller functions to build more complex behavior.

JavaScript example:

```javascript
const normalizeEmail = (email) => email.trim().toLowerCase();

const validateEmail = (email) => {
  return /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email);
};

const createUserEmail = (email) => {
  const normalizedEmail = normalizeEmail(email);

  if (!validateEmail(normalizedEmail)) {
    throw new Error("Invalid email address");
  }

  return normalizedEmail;
};

console.log(createUserEmail("  ALEX@EXAMPLE.COM  "));
```

Each function performs a focused transformation or validation.

Function composition can make data-processing workflows easier to reuse and test.

# 🗁 Higher-Order Functions

A higher-order function accepts another function as an argument, returns a function, or both.

JavaScript example:

```javascript
function calculate(operation, firstNumber, secondNumber) {
  return operation(firstNumber, secondNumber);
}

function add(a, b) {
  return a + b;
}

function multiply(a, b) {
  return a * b;
}

console.log(calculate(add, 10, 5));      // 15
console.log(calculate(multiply, 10, 5)); // 50
```

Higher-order functions are common in JavaScript through methods such as:

* `map()`
* `filter()`
* `reduce()`
* `forEach()`
* `sort()`

Example:

```javascript
const products = [
  { name: "Laptop", price: 1200 },
  { name: "Mouse", price: 25 },
  { name: "Keyboard", price: 75 }
];

const expensiveProducts = products.filter(
  (product) => product.price > 100
);
```

# 🗁 Error Handling in Functions

Functions should handle errors in a way that makes failure behavior clear and predictable.

Avoid silently swallowing errors.

**Poor implementation:**

```javascript
async function getUser(id) {
  try {
    return await database.users.findById(id);
  } catch (error) {
    return null;
  }
}
```

This implementation makes a database failure indistinguishable from a user who does not exist.

**Improved implementation:**

```javascript
async function getUser(id, userRepository) {
  try {
    return await userRepository.findById(id);
  } catch (error) {
    throw new Error("Unable to retrieve user", {
      cause: error
    });
  }
}
```

The improved implementation preserves the original error as the cause and provides useful application context.

The appropriate error-handling strategy depends on the application's architecture and error contract. Expected outcomes, such as a missing record, can be represented separately from unexpected infrastructure failures.

# 🗁 Avoid Excessive Function Overloading

In languages that support function overloading, multiple functions can share the same name but accept different parameter types or counts.

This can be useful when the operations are conceptually related.

TypeScript example:

```typescript
function formatValue(value: string): string;
function formatValue(value: number): string;

function formatValue(value: string | number): string {
  return String(value);
}
```

However, overloading should not be used to hide substantially different responsibilities behind one name.

Prefer distinct names when the operations have different meanings.

# 🗁 Asynchronous Function Design

Asynchronous functions should communicate that they perform operations that may complete later.

JavaScript example:

```javascript
async function fetchUser(userId) {
  const response = await fetch(`/api/users/${userId}`);

  if (!response.ok) {
    throw new Error(`Unable to fetch user: ${response.status}`);
  }

  return response.json();
}
```

Good asynchronous function design includes:

* Clear function names.
* Explicit asynchronous behavior.
* Appropriate error propagation.
* Predictable return types.
* Avoidance of unnecessary nested callbacks.
* Proper handling of concurrent operations.

For independent asynchronous operations, `Promise.all()` can improve efficiency:

```javascript
async function loadDashboard() {
  const [users, products, orders] = await Promise.all([
    fetchUsers(),
    fetchProducts(),
    fetchOrders()
  ]);

  return {
    users,
    products,
    orders
  };
}
```

Use `Promise.allSettled()` when individual operations should be allowed to fail without rejecting the entire collection.

# 🗁 Function Testing

Focused functions are generally easier to test because their inputs, outputs, and responsibilities are easier to isolate.

Example implementation:

```javascript
function calculateTotal(items) {
  return items.reduce(
    (total, item) => total + item.price * item.quantity,
    0
  );
}
```

Example using Node.js's built-in test runner:

```javascript
import test from "node:test";
import assert from "node:assert/strict";

test("calculates total price of items", () => {
  const items = [
    { price: 100, quantity: 2 },
    { price: 50, quantity: 3 }
  ];

  assert.equal(calculateTotal(items), 350);
});

test("returns zero for an empty collection", () => {
  assert.equal(calculateTotal([]), 0);
});
```

Useful function test cases include:

* Normal inputs.
* Boundary values.
* Empty collections.
* Invalid inputs.
* Unexpected dependencies or failures.
* Important business-rule variations.

# 🗁 Refactoring Functions Safely

Refactoring improves function structure without intentionally changing its externally observable behavior.

A practical workflow:

```mermaid
flowchart TD
    A["Identify a Difficult Function"] --> B["Understand Existing Behavior"]
    B --> C["Create or Review Tests"]
    C --> D["Identify Responsibilities"]
    D --> E["Extract or Simplify Logic"]
    E --> F["Run Tests"]
    F --> G{"Tests Pass?"}
    G -->|No| H["Investigate Regression"]
    H --> E
    G -->|Yes| I["Review Function Design"]
    I --> J["Commit Refactoring"]
```

Useful refactoring techniques include:

* Extract Method.
* Rename Function.
* Replace Nested Conditions with Guard Clauses.
* Introduce Parameter Object.
* Replace Magic Values with Named Constants.
* Remove Duplicate Code.
* Separate Query from Command.

# 🗁 Common Function Design Mistakes

| Mistake | Consequence | Better Approach |
|---|---|---|
| Too many responsibilities | Difficult maintenance | Separate cohesive responsibilities |
| Vague names | Unclear intent | Use descriptive action-oriented names |
| Excessive parameters | Difficult function calls | Group related inputs when appropriate |
| Hidden side effects | Unpredictable behavior | Make state changes explicit |
| Deep nesting | Difficult control flow | Use guard clauses where appropriate |
| Duplicate logic | Inconsistent behavior | Extract shared business rules |
| Magic values | Unclear business rules | Use named constants |
| Inconsistent returns | Complicated callers | Define a predictable return contract |
| Silent error handling | Hidden failures | Propagate or represent errors explicitly |
| Excessive abstraction | Unnecessary indirection | Prefer meaningful, simple abstractions |

# 🗁 Practical Exercise

Build an order-management module with the following functions:

**Required functionality:**

* `validateOrder()`
* `calculateSubtotal()`
* `calculateDiscount()`
* `calculateTax()`
* `calculateShipping()`
* `calculateOrderTotal()`
* `createOrder()`
* `getOrderById()`

**Requirements:**

1. Give each function a clear responsibility.
2. Use meaningful function and parameter names.
3. Avoid duplicated calculations.
4. Keep business rules separate from persistence.
5. Use predictable return values.
6. Handle errors explicitly.
7. Avoid unnecessary global state.
8. Write unit tests for each important calculation.
9. Test invalid and boundary inputs.
10. Refactor any function that becomes difficult to understand.

# 🗁 Function Review Checklist

Before approving a function, ask:

* Does its name describe its actual behavior?
* Does it have one cohesive responsibility?
* Is its abstraction level consistent?
* Are its parameters understandable?
* Does it have a predictable return contract?
* Are side effects explicit?
* Is its control flow easy to follow?
* Does it avoid unnecessary duplication?
* Are errors handled appropriately?
* Can it be tested independently?
* Does it follow the project's conventions?
* Is its abstraction justified by a real need?

# 🗁 Knowledge Check

1. What makes a function maintainable?
2. What is the difference between a parameter and an argument?
3. Why should a function perform one cohesive responsibility?
4. When should related parameters be grouped into an object?
5. What problems can Boolean flag parameters introduce?
6. What is a pure function?
7. What is a side effect?
8. How do guard clauses improve readability?
9. What is the purpose of function composition?
10. What is a higher-order function?
11. Why should a function have a predictable return contract?
12. How can automated tests make refactoring safer?

# 🗁 Key Takeaways

* Functions organize behavior into understandable and reusable units.
* Good functions have clear responsibilities and meaningful names.
* Keep functions focused rather than following arbitrary line-count rules.
* Use descriptive parameters and predictable return values.
* Avoid hidden side effects and unnecessary global state.
* Prefer guard clauses when they simplify control flow.
* Use pure functions where practical.
* Apply function composition and higher-order functions when they improve clarity.
* Handle errors explicitly and preserve useful error information.
* Refactor incrementally and verify behavior with automated tests.

Well-designed functions make software easier to understand, test, and extend. Their quality has a direct impact on the maintainability of the entire application.

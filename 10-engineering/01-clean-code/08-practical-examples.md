# Practical Examples

Practical examples demonstrate how clean-code principles are applied to real software development problems.

Understanding concepts such as meaningful naming, small functions, separation of concerns, error handling, and code organization is important. However, these principles become more valuable when developers can recognize problems in existing code and improve them without changing intended behavior.

This document combines the concepts covered in the Clean Code section into practical examples using JavaScript.

# 🗁 Learning Objectives

By the end of this document, you should be able to:

* Identify common clean-code problems in application code.
* Refactor poorly structured functions into focused functions.
* Improve naming and readability.
* Reduce duplication and unnecessary complexity.
* Separate business logic from infrastructure.
* Apply meaningful error handling.
* Organize code into cohesive modules.
* Write maintainable and testable application code.
* Evaluate code quality through practical review.

# 🗁 Example: Improving Poor Variable Names

Consider the following implementation:

```javascript
function calc(a, b, c) {
  let x = a * b;

  if (c) {
    x = x - x * 0.1;
  }

  return x;
}
```

The function works, but its intent is unclear.

Problems:

* `calc` does not describe the operation.
* `a`, `b`, and `c` have no meaningful context.
* `x` does not communicate what it represents.
* The discount calculation uses an unexplained value.

A cleaner implementation:

```javascript
const PREMIUM_DISCOUNT_RATE = 0.1;

function calculateProductTotal(
  unitPrice,
  quantity,
  isPremiumCustomer
) {
  const subtotal = unitPrice * quantity;

  if (!isPremiumCustomer) {
    return subtotal;
  }

  return subtotal * (1 - PREMIUM_DISCOUNT_RATE);
}
```

Improvements:

* Function name communicates its purpose.
* Parameters explain their meaning.
* Intermediate values have descriptive names.
* The discount rate is represented by a named constant.
* The conditional is straightforward.

# 🗁 Example: Extracting Small Functions

Consider a user-registration operation:

```javascript
async function registerUser(userData) {
  if (!userData.name) {
    throw new Error("Name is required");
  }

  if (!userData.email || !userData.email.includes("@")) {
    throw new Error("Valid email is required");
  }

  if (!userData.password || userData.password.length < 8) {
    throw new Error("Password must contain at least 8 characters");
  }

  const email = userData.email.trim().toLowerCase();

  const hashedPassword = await bcrypt.hash(
    userData.password,
    12
  );

  const user = await database.users.create({
    name: userData.name,
    email,
    password: hashedPassword
  });

  await emailService.sendWelcomeEmail(email);

  return user;
}
```

The function handles several responsibilities:

* Input validation.
* Email normalization.
* Password hashing.
* Database persistence.
* Email delivery.

Refactor it into focused functions:

```javascript
function validateRegistrationData(userData) {
  if (!userData.name?.trim()) {
    throw new Error("Name is required");
  }

  if (!userData.email?.includes("@")) {
    throw new Error("Valid email is required");
  }

  if (!userData.password || userData.password.length < 8) {
    throw new Error("Password must contain at least 8 characters");
  }
}

function normalizeEmail(email) {
  return email.trim().toLowerCase();
}

async function hashPassword(password) {
  return bcrypt.hash(password, 12);
}

async function createUserRecord(userData) {
  return database.users.create(userData);
}

async function registerUser(userData) {
  validateRegistrationData(userData);

  const email = normalizeEmail(userData.email);
  const password = await hashPassword(userData.password);

  const user = await createUserRecord({
    name: userData.name.trim(),
    email,
    password
  });

  await emailService.sendWelcomeEmail(email);

  return user;
}
```

Each function now has a more focused responsibility.

In production, validation should also account for malformed email addresses, password policy, duplicate accounts, and domain-specific requirements.

# 🗁 Example: Removing Duplicate Code

Suppose an application contains separate discount functions:

```javascript
function calculatePremiumDiscount(price) {
  return price - price * 0.1;
}

function calculateEmployeeDiscount(price) {
  return price - price * 0.2;
}

function calculatePartnerDiscount(price) {
  return price - price * 0.15;
}
```

The calculations are nearly identical.

A shared calculation can remove duplication:

```javascript
const DISCOUNT_RATES = {
  premium: 0.1,
  employee: 0.2,
  partner: 0.15
};

function calculateDiscountedPrice(price, customerType) {
  const discountRate = DISCOUNT_RATES[customerType] ?? 0;

  return price * (1 - discountRate);
}
```

Usage:

```javascript
console.log(calculateDiscountedPrice(1000, "premium"));
console.log(calculateDiscountedPrice(1000, "employee"));
console.log(calculateDiscountedPrice(1000, "partner"));
```

The discount policy is now centralized.

For larger systems, discount rules may need dedicated domain objects or strategies, particularly when eligibility depends on more than a percentage.

# 🗁 Example: Simplifying Conditional Logic

Nested conditions can make business rules difficult to understand.

Poor implementation:

```javascript
function canPurchase(user, product) {
  if (user) {
    if (user.isActive) {
      if (product) {
        if (product.stock > 0) {
          if (user.balance >= product.price) {
            return true;
          }
        }
      }
    }
  }

  return false;
}
```

Improved implementation using guard clauses:

```javascript
function canPurchase(user, product) {
  if (!user) return false;
  if (!user.isActive) return false;
  if (!product) return false;
  if (product.stock <= 0) return false;
  if (user.balance < product.price) return false;

  return true;
}
```

The conditions are now evaluated sequentially, making the business rules easier to follow.

For more complex rules, meaningful predicate functions can improve readability further.

# 🗁 Example: Replacing Magic Numbers

Poor implementation:

```javascript
function calculateShipping(weight) {
  if (weight > 20) {
    return 150;
  }

  if (weight > 10) {
    return 100;
  }

  return 50;
}
```

The values have no explicit explanation.

Improved implementation:

```javascript
const HEAVY_PACKAGE_THRESHOLD = 20;
const MEDIUM_PACKAGE_THRESHOLD = 10;

const HEAVY_PACKAGE_FEE = 150;
const MEDIUM_PACKAGE_FEE = 100;
const STANDARD_PACKAGE_FEE = 50;

function calculateShipping(weight) {
  if (weight > HEAVY_PACKAGE_THRESHOLD) {
    return HEAVY_PACKAGE_FEE;
  }

  if (weight > MEDIUM_PACKAGE_THRESHOLD) {
    return MEDIUM_PACKAGE_FEE;
  }

  return STANDARD_PACKAGE_FEE;
}
```

The business rules are now easier to identify and maintain.

# 🗁 Example: Improving Error Handling

Poor implementation:

```javascript
async function getUser(id) {
  try {
    return await database.users.findById(id);
  } catch (error) {
    console.log(error);
    return null;
  }
}
```

Problems:

* Database failures are converted into `null`.
* Callers cannot distinguish a missing user from a database failure.
* The error is not propagated.
* Logging lacks useful operational context.

Improved implementation:

```javascript
class UserNotFoundError extends Error {
  constructor(userId) {
    super(`User ${userId} was not found`);
    this.name = "UserNotFoundError";
    this.code = "USER_NOT_FOUND";
    this.statusCode = 404;
  }
}

async function getUser(id) {
  try {
    const user = await database.users.findById(id);

    if (!user) {
      throw new UserNotFoundError(id);
    }

    return user;
  } catch (error) {
    if (error instanceof UserNotFoundError) {
      throw error;
    }

    logger.error("Unable to retrieve user", {
      userId: id,
      error
    });

    throw new Error("User retrieval failed", {
      cause: error
    });
  }
}
```

The revised implementation distinguishes a missing user from an infrastructure failure and preserves the original error.

In a real application, a shared error-handling layer can avoid duplicating logging and exception translation across every repository operation.

# 🗁 Example: Separating Business Logic from Database Access

Poor implementation:

```javascript
async function calculateUserOrderTotal(userId) {
  const user = await database.users.findById(userId);

  if (!user) {
    throw new Error("User not found");
  }

  const orders = await database.orders.find({
    userId: user.id
  });

  let total = 0;

  for (const order of orders) {
    total += order.total;
  }

  return total;
}
```

This function combines database access, user lookup, and business calculation.

A more maintainable design separates the responsibilities.

```javascript
async function findUserById(userId) {
  return database.users.findById(userId);
}

async function findOrdersByUserId(userId) {
  return database.orders.find({
    userId
  });
}

function calculateOrdersTotal(orders) {
  return orders.reduce(
    (total, order) => total + order.total,
    0
  );
}

async function calculateUserOrderTotal(userId) {
  const user = await findUserById(userId);

  if (!user) {
    throw new Error("User not found");
  }

  const orders = await findOrdersByUserId(user.id);

  return calculateOrdersTotal(orders);
}
```

The calculation can now be tested independently of the database.

# 🗁 Example: Improving a Large Class

Poor implementation:

```javascript
class StoreManager {
  createUser(userData) {}

  deleteUser(userId) {}

  createProduct(productData) {}

  updateProduct(productId, data) {}

  createOrder(orderData) {}

  processPayment(paymentData) {}

  sendEmail(emailData) {}

  generateReport(reportData) {}
}
```

The class contains unrelated business responsibilities.

A better structure:

```text
src/
├── users/
│   └── user-service.js
├── products/
│   └── product-service.js
├── orders/
│   └── order-service.js
├── payments/
│   └── payment-service.js
├── notifications/
│   └── email-service.js
└── reports/
    └── report-service.js
```

Each module focuses on a specific capability.

This makes ownership, testing, and future changes easier.

# 🗁 Example: Replacing Long Parameter Lists

Poor implementation:

```javascript
function createInvoice(
  customerName,
  customerEmail,
  customerAddress,
  invoiceDate,
  dueDate,
  subtotal,
  tax,
  discount
) {
  // Invoice creation
}
```

Improved implementation:

```javascript
function createInvoice(invoiceData) {
  const {
    customer,
    invoiceDate,
    dueDate,
    subtotal,
    tax,
    discount
  } = invoiceData;

  // Invoice creation
}

createInvoice({
  customer: {
    name: "John Doe",
    email: "john@example.com",
    address: "Dhaka, Bangladesh"
  },
  invoiceDate: "2026-12-01",
  dueDate: "2026-12-15",
  subtotal: 1000,
  tax: 150,
  discount: 50
});
```

Grouping related information into objects improves readability and makes future changes easier.

For production systems, validate the object structure and use explicit domain types where appropriate.

# 🗁 Example: Designing a Clean Module

A clean module exposes a small public interface and hides implementation details.

Project structure:

```text
src/
└── users/
    ├── user-service.js
    ├── user-repository.js
    ├── user-validator.js
    └── index.js
```

`user-validator.js`:

```javascript
export function validateUser(userData) {
  if (!userData.name?.trim()) {
    throw new Error("Name is required");
  }

  if (!userData.email?.trim()) {
    throw new Error("Email is required");
  }
}
```

`user-repository.js`:

```javascript
export function createUserRepository(database) {
  return {
    create(userData) {
      return database.users.create(userData);
    },

    findById(userId) {
      return database.users.findById(userId);
    }
  };
}
```

`user-service.js`:

```javascript
import { validateUser } from "./user-validator.js";

export function createUserService(userRepository) {
  return {
    async register(userData) {
      validateUser(userData);

      return userRepository.create({
        name: userData.name.trim(),
        email: userData.email.trim().toLowerCase()
      });
    },

    findById(userId) {
      return userRepository.findById(userId);
    }
  };
}
```

`index.js`:

```javascript
export { createUserService } from "./user-service.js";
export { createUserRepository } from "./user-repository.js";
```

This design makes dependencies explicit and allows the repository to be replaced with a test implementation.

# 🗁 Example: Applying Dependency Injection

Poor implementation:

```javascript
class UserService {
  constructor() {
    this.database = new DatabaseConnection();
  }

  async findUser(id) {
    return this.database.users.findById(id);
  }
}
```

The service creates its own database dependency, making testing and replacement difficult.

Improved implementation:

```javascript
class UserService {
  constructor(userRepository) {
    this.userRepository = userRepository;
  }

  async findUser(id) {
    return this.userRepository.findById(id);
  }
}
```

Usage:

```javascript
const userRepository = createUserRepository(database);

const userService = new UserService(userRepository);
```

Testing with a fake repository:

```javascript
const fakeRepository = {
  async findById(id) {
    return {
      id,
      name: "Test User"
    };
  }
};

const userService = new UserService(fakeRepository);

const user = await userService.findUser(1);

console.log(user);
```

The service no longer needs to know how the repository is implemented.

# 🗁 Example: Refactoring an Order Workflow

Consider an order-processing function that combines validation, inventory, payment, and notifications.

A maintainable implementation separates the workflow into focused operations:

```javascript
async function processOrder(order, dependencies) {
  validateOrder(order);

  await dependencies.inventory.reserve(order.items);

  try {
    const payment = await dependencies.payment.charge({
      customerId: order.customerId,
      amount: order.total,
      idempotencyKey: order.id
    });

    const savedOrder = await dependencies.orders.create({
      ...order,
      paymentId: payment.id,
      status: "confirmed"
    });

    await dependencies.notifications.sendOrderConfirmation(
      savedOrder
    );

    return savedOrder;
  } catch (error) {
    await dependencies.inventory.release(order.items);
    throw error;
  }
}
```

This example illustrates several principles:

* Validation is separated from orchestration.
* Dependencies are injected.
* Each external responsibility has its own interface.
* Payment uses an idempotency key.
* Inventory reservation has a compensation path.

A production implementation must also consider partial failures during order persistence, notification delivery, and compensation. For workflows spanning multiple services, durable state transitions and a Saga-style design may be more appropriate than relying on one in-memory `try/catch`.

# 🗁 Example: Writing Readable Tests

Clean code should be easy to test.

Consider a discount function:

```javascript
export function calculateDiscount(price, rate) {
  if (price < 0) {
    throw new RangeError("Price cannot be negative");
  }

  if (rate < 0 || rate > 1) {
    throw new RangeError("Invalid discount rate");
  }

  return price * (1 - rate);
}
```

Example tests using a Jest-style API:

```javascript
describe("calculateDiscount", () => {
  test("calculates a discount correctly", () => {
    expect(calculateDiscount(1000, 0.1)).toBe(900);
  });

  test("supports zero discount", () => {
    expect(calculateDiscount(1000, 0)).toBe(1000);
  });

  test("rejects negative prices", () => {
    expect(() => calculateDiscount(-100, 0.1))
      .toThrow("Price cannot be negative");
  });

  test("rejects invalid discount rates", () => {
    expect(() => calculateDiscount(1000, 1.5))
      .toThrow("Invalid discount rate");
  });
});
```

Good tests should verify observable behavior rather than depend unnecessarily on private implementation details.

# 🗁 Example: Before and After Comparison

| Concern | Before | After |
|---|---|---|
| Naming | Generic names | Descriptive names |
| Functions | Multiple responsibilities | Focused responsibilities |
| Duplication | Repeated logic | Shared behavior where appropriate |
| Conditionals | Deeply nested | Clear guard clauses |
| Constants | Magic values | Named constants |
| Errors | Generic or swallowed | Meaningful and propagated |
| Classes | Large and unrelated | Cohesive modules |
| Dependencies | Created internally | Explicitly injected |
| Testing | Difficult to isolate | Independently testable |
| Organization | Unclear boundaries | Logical structure |

# 🗁 Clean Code Refactoring Workflow

Use a disciplined process when improving existing code.

```mermaid id="d4y6fx"
flowchart TD
    A["Understand existing behavior"] --> B["Identify code-quality problems"]
    B --> C["Choose one improvement"]
    C --> D["Write or verify tests"]
    D --> E["Refactor a small section"]
    E --> F["Run automated tests"]
    F --> G{"Do tests pass?"}
    G -->|No| H["Investigate and correct"]
    H --> E
    G -->|Yes| I["Review readability and design"]
    I --> J{"Is the code simpler?"}
    J -->|No| C
    J -->|Yes| K["Commit the improvement"]
    K --> L["Repeat when necessary"]
```

# 🗁 Practical Exercise

Build a small library-management application and deliberately implement it using poor coding practices first.

**Required features**

* Register library members.
* Add books.
* Search for books.
* Borrow books.
* Return books.
* Calculate overdue fees.
* Generate borrowing reports.

**Initial implementation**

Include these problems intentionally:

* Unclear variable and function names.
* One large function handling several operations.
* Duplicate validation logic.
* Magic numbers for overdue fees.
* Deeply nested conditionals.
* A large class with unrelated responsibilities.
* Generic error handling.
* Direct database access inside business logic.

**Refactoring tasks**

1. Rename unclear variables and functions.
2. Extract smaller functions.
3. Remove unnecessary duplication.
4. Introduce named constants.
5. Simplify conditional logic.
6. Create meaningful domain errors.
7. Separate business logic from data access.
8. Introduce focused modules.
9. Inject external dependencies.
10. Write unit and integration tests.
11. Review the final project structure.
12. Document the architectural decisions.

**Suggested project structure**

```text
library-management/
├── src/
│   ├── members/
│   │   ├── member-service.js
│   │   └── member-repository.js
│   ├── books/
│   │   ├── book-service.js
│   │   └── book-repository.js
│   ├── borrowing/
│   │   ├── borrowing-service.js
│   │   └── overdue-calculator.js
│   ├── reports/
│   │   └── report-service.js
│   ├── errors/
│   ├── config/
│   └── app.js
├── tests/
│   ├── unit/
│   └── integration/
└── README.md
```

# 🗁 Final Code Review Checklist

Before considering a code change complete, review the following:

**Readability**

* [ ] Names communicate purpose.
* [ ] Functions are easy to understand.
* [ ] Conditions are straightforward.
* [ ] Comments explain necessary context.

**Design**

* [ ] Responsibilities are separated.
* [ ] Modules have clear boundaries.
* [ ] Coupling is controlled.
* [ ] Duplication is removed where appropriate.
* [ ] Abstractions solve real problems.

**Reliability**

* [ ] Errors are handled deliberately.
* [ ] Invalid states are rejected.
* [ ] Resources are cleaned up correctly.
* [ ] External dependencies have appropriate failure strategies.

**Testing**

* [ ] Important behavior is covered by tests.
* [ ] Failure conditions are tested.
* [ ] Tests are independent and understandable.
* [ ] Refactoring preserves intended behavior.

**Maintainability**

* [ ] The project structure is consistent.
* [ ] Configuration is separated.
* [ ] Shared code has clear ownership.
* [ ] Documentation reflects important design decisions.

# 🗁 Knowledge Check

1. Why should variable names communicate business meaning?
2. How does extracting smaller functions improve maintainability?
3. When is eliminating duplicate code beneficial?
4. How can guard clauses simplify nested conditions?
5. Why should business logic be separated from database access?
6. What is the benefit of dependency injection?
7. How can custom exceptions improve error handling?
8. Why should automated tests exist before substantial refactoring?
9. What problems can a large class create?
10. Why should refactoring preserve existing behavior?
11. What is the difference between making code shorter and making code cleaner?
12. How can a code review identify maintainability problems?

# 🗁 Key Takeaways

* Clean code principles become valuable when applied to real implementation problems.
* Meaningful names and focused functions make software easier to understand.
* Duplication, deeply nested conditions, and large classes increase maintenance costs.
* Error handling should preserve useful diagnostic information and distinguish failure types.
* Separation of concerns and dependency injection improve modularity and testability.
* Good project organization makes responsibilities and dependencies explicit.
* Automated tests help protect existing behavior during refactoring.
* Refactoring should improve the internal structure without unnecessarily changing external behavior.
* Clean code is not about minimizing lines of code; it is about making software easier to understand, verify, maintain, and evolve.

# Code Smells

Code smells are recognizable characteristics of source code that suggest potential design, readability, maintainability, or architectural problems.

A code smell does not necessarily mean that the code is incorrect or that a bug exists. Instead, it indicates that the code may be difficult to understand, modify, test, or extend.

Code smells often emerge gradually as software evolves. New requirements, quick fixes, duplicated implementations, and unclear responsibilities can turn initially simple code into difficult-to-maintain software.

Recognizing code smells helps developers identify areas that may benefit from refactoring.

# 🗁 Learning Objectives

By the end of this document, you should be able to:

* Understand what code smells are and why they matter.
* Identify common code smells in real applications.
* Recognize structural and behavioral design problems.
* Understand how code smells affect maintainability.
* Distinguish code smells from actual defects.
* Select appropriate refactoring techniques.
* Evaluate whether a refactoring is worthwhile.
* Apply a systematic code-smell detection workflow.

# 🗁 What Are Code Smells?

A code smell is a symptom of a possible problem in the internal structure of software.

Consider this example:

```javascript
function calculateOrderTotal(order) {
  let total = 0;

  for (const item of order.items) {
    total += item.price * item.quantity;
  }

  if (order.customerType === "premium") {
    total = total * 0.9;
  }

  if (order.customerType === "employee") {
    total = total * 0.8;
  }

  if (order.customerType === "partner") {
    total = total * 0.85;
  }

  return total;
}
```

This code may work correctly, but several conditions are embedded directly in the calculation.

As customer categories grow, the function may become increasingly difficult to maintain.

A refactored version could separate discount calculation:

```javascript
const discountRates = {
  premium: 0.1,
  employee: 0.2,
  partner: 0.15
};

function calculateOrderTotal(order) {
  const subtotal = order.items.reduce(
    (total, item) => total + item.price * item.quantity,
    0
  );

  const discount = discountRates[order.customerType] ?? 0;

  return subtotal * (1 - discount);
}
```

The revised implementation separates discount configuration from the calculation.

However, this is not automatically better in every situation. If there are only two stable customer categories, introducing a complex abstraction may create more complexity than it removes.

Refactoring should solve an actual maintenance problem rather than pursue abstraction for its own sake.

# 🗁 Why Code Smells Matter

Code smells can indicate underlying problems such as:

**Reduced readability**

Developers need more time to understand what a function or module does.

**Increased maintenance cost**

Small changes require modifying many unrelated parts of the application.

**Higher defect risk**

Complex and duplicated code creates more opportunities for inconsistent behavior.

**Poor testability**

Large functions and tightly coupled modules are difficult to isolate and test.

**Slower development**

Developers spend more time understanding existing implementations before adding features.

**Architectural degradation**

Uncontrolled dependencies and unclear responsibilities make the overall system harder to evolve.

# 🗁 Code Smells vs Bugs

Code smells and bugs are not the same.

| Code smell | Bug |
|---|---|
| Indicates a possible design problem | Represents incorrect or unintended behavior |
| May exist without affecting current functionality | Usually causes incorrect behavior or an unintended outcome |
| Often requires design improvement | Requires defect correction |
| Can increase future maintenance risk | Can affect current functionality |
| Example: duplicated business logic | Example: incorrect tax calculation |

A code smell can contribute to future bugs, but a smell is not necessarily a defect.

# 🗁 Common Code Smells

### 🖆 Long Method

A long method performs too many operations or contains too much logic.

Example:

```javascript
function registerUser(userData) {
  validateUser(userData);

  const normalizedEmail = userData.email.trim().toLowerCase();

  const hashedPassword = hashPassword(userData.password);

  const user = database.users.create({
    name: userData.name,
    email: normalizedEmail,
    password: hashedPassword
  });

  sendWelcomeEmail(user.email);

  return user;
}
```

Problem:

* Multiple responsibilities are combined.
* Individual operations are harder to test.
* Changes to one behavior may affect the entire method.

Refactoring technique: Extract Method.

```javascript
function registerUser(userData) {
  validateUser(userData);

  const user = createUserRecord(userData);

  sendWelcomeEmail(user.email);

  return user;
}

function createUserRecord(userData) {
  return database.users.create({
    name: userData.name,
    email: normalizeEmail(userData.email),
    password: hashPassword(userData.password)
  });
}
```

### 🖆 Large Class

A large class contains too many responsibilities, properties, or methods.

Example:

```javascript
class ApplicationManager {
  createUser() {}
  deleteUser() {}
  generateInvoice() {}
  sendEmail() {}
  processPayment() {}
  generateReport() {}
  connectDatabase() {}
}
```

Problem:

* The class has unrelated responsibilities.
* Changes affect unrelated functionality.
* Testing becomes difficult.
* Reuse becomes limited.

Refactoring technique: Extract Class.

Possible structure:

```text
services/
├── user-service.js
├── invoice-service.js
├── email-service.js
├── payment-service.js
└── reporting-service.js
```

### 🖆 Duplicate Code

Duplicate code occurs when similar logic is implemented in multiple places.

Example:

```javascript
function calculateProductTax(price) {
  return price * 0.15;
}

function calculateServiceTax(price) {
  return price * 0.15;
}
```

Problem:

If the tax rate changes, developers must update multiple implementations.

Refactoring technique: Extract Function.

```javascript
function calculateTax(price, rate = 0.15) {
  return price * rate;
}
```

Do not eliminate duplication blindly. Two similar-looking operations may represent different business rules and may need to evolve independently.

### 🖆 Long Parameter List

A function with too many parameters becomes difficult to call and maintain.

Example:

```javascript
function createUser(
  name,
  email,
  password,
  phone,
  address,
  city,
  country,
  role
) {
  // Implementation
}
```

Problem:

* Function calls become difficult to read.
* Argument order can be confusing.
* Adding parameters increases complexity.

Refactoring technique: Introduce Parameter Object.

```javascript
function createUser(userData) {
  const {
    name,
    email,
    password,
    phone,
    address,
    city,
    country,
    role
  } = userData;

  // Implementation
}

createUser({
  name: "John",
  email: "john@example.com",
  password: "secure-password",
  phone: "123456789",
  address: "Main Street",
  city: "Dhaka",
  country: "Bangladesh",
  role: "customer"
});
```

### 🖆 Primitive Obsession

Primitive obsession occurs when primitive data types are used extensively to represent concepts that deserve dedicated domain types.

Example:

```javascript
function createPayment(amount, currency, cardNumber) {
  // Payment logic
}
```

The amount, currency, and card number are represented as simple values without meaningful domain constraints.

A stronger design may introduce dedicated value objects:

```javascript
class Money {
  constructor(amount, currency) {
    if (!Number.isFinite(amount) || amount < 0) {
      throw new RangeError("Invalid amount");
    }

    this.amount = amount;
    this.currency = currency;
  }
}
```

Use domain types when they enforce meaningful rules or improve clarity. Do not create classes for every primitive value without a practical reason.

### 🖆 Feature Envy

Feature envy occurs when a method frequently accesses another object's data instead of working primarily with its own object's responsibilities.

Example:

```javascript
class InvoicePrinter {
  print(invoice) {
    const customerName = invoice.customer.name;
    const address = invoice.customer.address;
    const taxRate = invoice.customer.taxRate;

    // Extensive logic using invoice.customer
  }
}
```

Problem:

The method may belong closer to the customer or invoice domain logic.

Possible refactoring techniques:

* Move Method.
* Extract Method.
* Introduce an appropriate domain operation.

### 🖆 Data Clumps

Data clumps are groups of values that repeatedly appear together in multiple methods or classes.

Example:

```javascript
function createAddress(street, city, country) {}

function updateAddress(street, city, country) {}

function validateAddress(street, city, country) {}
```

These parameters may represent one meaningful concept.

Refactoring technique: Introduce Parameter Object.

```javascript
const address = {
  street: "Main Street",
  city: "Dhaka",
  country: "Bangladesh"
};

createAddress(address);
updateAddress(address);
validateAddress(address);
```

### 🖆 Divergent Change

Divergent change occurs when one class must be modified for several unrelated reasons.

For example, a single reporting class changes whenever:

* Report formatting changes.
* Database access changes.
* Email delivery changes.
* Business calculation rules change.

Problem:

The class has multiple responsibilities.

Refactoring technique: Separate responsibilities into focused modules or classes.

### 🖆 Shotgun Surgery

Shotgun surgery occurs when one logical change requires modifying many different classes or files.

For example, changing a customer identifier format requires updates to dozens of unrelated modules.

Problem:

The same responsibility may be scattered throughout the codebase.

Possible refactoring techniques:

* Move Method.
* Move Field.
* Encapsulate the changing concept.
* Introduce a shared abstraction when appropriate.

Divergent change and shotgun surgery are related but different:

* Divergent change: Many different reasons cause one class to change.
* Shotgun surgery: One reason causes many classes to change.

### 🖆 Switch Statements

Repeated switch statements based on the same type or condition can indicate that behavior is spread across the codebase.

Example:

```javascript
function calculateShipping(order) {
  switch (order.shippingType) {
    case "standard":
      return 50;

    case "express":
      return 100;

    case "overnight":
      return 200;

    default:
      throw new Error("Unsupported shipping type");
  }
}
```

A switch statement is not inherently bad. It becomes a smell when similar conditional logic appears in many locations or grows difficult to extend.

Possible refactoring techniques:

* Replace Conditional with Polymorphism.
* Introduce Strategy Pattern.
* Encapsulate the conditional in one focused function.

### 🖆 Deeply Nested Conditionals

Deeply nested conditions make execution paths difficult to follow.

Example:

```javascript
function processOrder(order) {
  if (order) {
    if (order.items.length > 0) {
      if (order.paymentApproved) {
        if (order.stockAvailable) {
          return "Order processed";
        }
      }
    }
  }

  return "Order failed";
}
```

Refactoring technique: Replace Nested Conditional with Guard Clauses.

```javascript
function processOrder(order) {
  if (!order) return "Invalid order";
  if (order.items.length === 0) return "Empty order";
  if (!order.paymentApproved) return "Payment rejected";
  if (!order.stockAvailable) return "Out of stock";

  return "Order processed";
}
```

Guard clauses make failure conditions explicit and reduce nesting.

### 🖆 Magic Numbers and Strings

Magic values are unexplained constants embedded directly in code.

Example:

```javascript
if (user.age >= 18) {
  // Allow access
}
```

Problem:

The meaning of the number may not be obvious, and changing it requires locating every occurrence.

Refactoring technique: Introduce Named Constant.

```javascript
const MINIMUM_ACCOUNT_AGE = 18;

if (user.age >= MINIMUM_ACCOUNT_AGE) {
  // Allow access
}
```

For business rules, make sure the constant name communicates the actual domain meaning.

### 🖆 Comments Explaining Bad Code

Comments sometimes compensate for unclear implementation.

Example:

```javascript
// Check if the user is allowed to access the resource
if (u.a && !u.b && u.r === "admin") {
  // ...
}
```

Problem:

The code itself does not communicate its intent.

Refactoring technique: Replace unclear expressions with meaningful functions and names.

```javascript
function canAccessAdminResource(user) {
  return user.isActive &&
    !user.isSuspended &&
    user.role === "admin";
}

if (canAccessAdminResource(user)) {
  // ...
}
```

Comments are still useful for explaining non-obvious business rules, design decisions, and important constraints.

### 🖆 Dead Code

Dead code is code that is no longer executed or needed.

Examples:

* Unused functions.
* Unreachable branches.
* Obsolete variables.
* Abandoned implementations.
* Unused imports.

Problem:

Dead code creates confusion and makes developers question whether the code is still important.

Refactoring technique: Remove Dead Code.

Before removing code, verify that it is not dynamically referenced, loaded through configuration, or required by external consumers.

### 🖆 Speculative Generality

Speculative generality occurs when code includes abstractions or extension points for hypothetical future requirements.

Example:

```javascript
class UniversalPaymentProcessor {
  processForFutureProvider() {}
  processForPossibleCurrency() {}
  processForPotentialWorkflow() {}
}
```

Problem:

The application becomes more complex without solving current requirements.

Refactoring technique: Remove unnecessary abstraction and implement what is actually required.

### 🖆 Temporary Field

A temporary field is a class property that is meaningful only during certain operations.

Example:

```javascript
class ReportGenerator {
  generate(report) {
    this.temporaryData = this.prepare(report);

    return this.render();
  }
}
```

Problem:

The object's state becomes difficult to understand because some fields are not always valid.

Possible refactoring techniques:

* Introduce a local variable.
* Extract a separate object.
* Pass required values explicitly.

### 🖆 Message Chains

Message chains occur when code navigates through multiple objects to retrieve data or perform an operation.

Example:

```javascript
const city = order.customer.address.city;
```

Long chains can expose internal object structures and increase coupling.

Possible refactoring techniques:

* Hide Delegate.
* Encapsulate Field.
* Introduce a domain-level method.

For example:

```javascript
const city = order.getCustomerCity();
```

Use this approach when it meaningfully protects an object boundary rather than hiding every property access.

### 🖆 Middle Man

A middle man is a class or method that delegates nearly all work to another object without adding meaningful behavior.

Example:

```javascript
class UserService {
  constructor(userRepository) {
    this.userRepository = userRepository;
  }

  findUser(id) {
    return this.userRepository.findById(id);
  }

  saveUser(user) {
    return this.userRepository.save(user);
  }
}
```

If the service adds no meaningful application behavior, it may be unnecessary.

Refactoring technique: Remove Middle Man.

However, a delegation layer can still be valuable when it provides a stable interface, enforces authorization, or protects architectural boundaries.

### 🖆 Inappropriate Intimacy

Inappropriate intimacy occurs when classes depend too heavily on each other's internal details.

Problem:

* Encapsulation is weakened.
* Changes spread across components.
* Independent testing becomes difficult.

Possible refactoring techniques:

* Move Method.
* Move Field.
* Extract Class.
* Introduce an interface.

### 🖆 Alternative Classes with Different Interfaces

Two classes may perform similar responsibilities but expose inconsistent method names or parameter conventions.

Example:

```javascript
class JsonExporter {
  exportData(data) {}
}

class CsvExporter {
  generateFile(data) {}
}
```

Problem:

Callers must know different interfaces for conceptually similar operations.

Refactoring technique: Rename Method and introduce a common interface or contract.

```javascript
class JsonExporter {
  export(data) {}
}

class CsvExporter {
  export(data) {}
}
```

### 🖆 Lazy Class

A lazy class contributes very little behavior and may not justify its existence.

Problem:

Too many tiny abstractions can make navigation and maintenance unnecessarily difficult.

Refactoring technique: Inline Class when its responsibility is too small to justify a separate abstraction.

# 🗁 Code Smell Categories

Code smells can be grouped by the type of design problem they indicate.

| Category | Common examples | Typical concern |
|---|---|---|
| Bloaters | Long Method, Large Class, Long Parameter List | Excessive size or complexity |
| Object-oriented abusers | Switch Statements, Alternative Classes with Different Interfaces | Misuse of object-oriented design |
| Change preventers | Divergent Change, Shotgun Surgery | Changes are difficult to isolate |
| Dispensables | Dead Code, Lazy Class, Duplicate Code | Unnecessary code or structure |
| Couplers | Feature Envy, Message Chains, Inappropriate Intimacy | Excessive dependencies |

These categories are commonly associated with Martin Fowler's refactoring catalog.

# 🗁 Code Smell Detection Techniques

Code smells can be detected through several complementary approaches.

### 🖆 Manual Code Review

During code review, examine:

* Function length and complexity.
* Repeated logic.
* Unclear naming.
* Excessive parameters.
* Unnecessary dependencies.
* Unclear responsibilities.
* Deeply nested conditions.

### 🖆 Static Code Analysis

Static analysis tools inspect source code without executing the application.

Examples include:

* ESLint.
* SonarQube.
* SonarLint.
* Checkstyle.
* Pylint.
* PHPStan.

They can identify potential issues such as excessive complexity, duplicated code, unused variables, and inconsistent patterns.

### 🖆 Complexity Metrics

Useful metrics include:

| Metric | What it measures |
|---|---|
| Cyclomatic complexity | Number of independent execution paths |
| Cognitive complexity | Difficulty of understanding control flow |
| Lines of code | Approximate source-code size |
| Coupling | Dependencies between components |
| Cohesion | Relatedness of responsibilities within a module |
| Code duplication | Repeated source-code fragments |

Metrics are signals, not absolute quality measurements. A short function can still be poorly designed, and a longer function can be justified by its domain complexity.

### 🖆 Test Difficulty

Code that is unusually difficult to test may have underlying design problems.

For example:

* A function depends directly on global state.
* A class creates its own database connection.
* Business logic is tightly coupled to HTTP requests.
* A method performs many unrelated operations.

Test difficulty can reveal excessive coupling and unclear responsibilities.

# 🗁 Prioritizing Code Smells

Not every code smell deserves immediate refactoring.

Prioritize problems based on their impact.

Consider:

* How frequently the code changes.
* How difficult it is to understand.
* Whether defects occur repeatedly in the area.
* How much duplication exists.
* Whether the design blocks new requirements.
* How expensive the refactoring would be.
* Whether tests provide sufficient protection.

A practical prioritization model:

| Priority | Situation | Suggested action |
|---|---|---|
| High | Causes recurring defects or blocks critical changes | Refactor promptly |
| Medium | Makes frequent changes difficult | Refactor when working in the area |
| Low | Minor readability issue in stable code | Address when convenient |

Avoid large-scale refactoring simply because code does not match personal style preferences.

# 🗁 Code Smell Detection Workflow

Use this workflow when examining an existing codebase:

```mermaid id="x1yq0b"
flowchart TD
    A["Inspect source code"] --> B["Identify suspicious patterns"]
    B --> C["Classify possible code smells"]
    C --> D["Understand the underlying responsibility"]
    D --> E{"Does it create real maintenance cost?"}
    E -->|No| F["Leave the code unchanged"]
    E -->|Yes| G["Choose a refactoring technique"]
    G --> H["Add or verify automated tests"]
    H --> I["Refactor incrementally"]
    I --> J["Run tests and inspect behavior"]
    J --> K["Review the resulting design"]
```

# 🗁 Practical Exercise

Create a small order-management application containing several intentional code smells.

**Initial implementation requirements**

Include:

* A large order-processing function.
* Duplicate tax calculations.
* A long parameter list.
* Repeated customer-type conditionals.
* A class responsible for unrelated operations.
* Deeply nested conditions.
* Magic numbers.
* Unused functions.

**Refactoring tasks**

1. Identify every intentional code smell.
2. Explain why each smell makes maintenance difficult.
3. Categorize each smell.
4. Select an appropriate refactoring technique.
5. Write tests before changing behavior.
6. Refactor one smell at a time.
7. Run the tests after every meaningful change.
8. Compare the original and refactored structures.
9. Document any design trade-offs.
10. Verify that the new implementation is simpler rather than merely more abstract.

**Suggested project structure**

```text
code-smells-lab/
├── src/
│   ├── order-manager.js
│   ├── customer-manager.js
│   ├── invoice-manager.js
│   └── utilities.js
├── tests/
│   ├── order-manager.test.js
│   └── customer-manager.test.js
└── README.md
```

# 🗁 Knowledge Check

1. What is a code smell?
2. How is a code smell different from a bug?
3. What problems can a long method create?
4. What is the difference between divergent change and shotgun surgery?
5. Why can duplicate code increase defect risk?
6. What is feature envy?
7. When should a switch statement be considered a code smell?
8. What is speculative generality?
9. How can static analysis tools help identify code smells?
10. Why should code smells be prioritized according to maintenance impact?
11. What is the relationship between code smells and refactoring?
12. Why should automated tests be used before refactoring?

# 🗁 Key Takeaways

* Code smells are indicators of potential design and maintainability problems.
* A code smell does not automatically mean that software contains a bug.
* Common smells include long methods, large classes, duplicate code, primitive obsession, feature envy, and message chains.
* Code smells often indicate weak cohesion, excessive coupling, or unclear responsibilities.
* Different smells require different refactoring techniques.
* Static analysis, code review, complexity metrics, and test difficulty help identify problematic areas.
* Not every smell requires immediate correction.
* Refactoring should improve clarity and maintainability while preserving intended behavior.
* The best code is not necessarily the most abstract code; it is code whose structure makes its purpose and responsibilities clear.

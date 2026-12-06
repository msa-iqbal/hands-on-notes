# Comments

Comments are explanatory statements written alongside source code to provide information that may not be immediately obvious from the implementation.

Good comments help developers understand important decisions, constraints, business rules, assumptions, and complex behavior. Poor comments create noise, repeat information already expressed by the code, or become misleading when the implementation changes.

The primary goal of clean code is to make intent clear through implementation. Comments should complement readable code rather than compensate for unclear naming, poor structure, or complicated logic.

# 🗁 What Are Code Comments?

A code comment is text in a source file that is ignored by the compiler or interpreter during normal program execution.

JavaScript supports several comment styles.

**Single-line comment:**

```javascript
// Calculate the total price.
const totalPrice = unitPrice * quantity;
```

**Multi-line comment:**

```javascript
/*
 * Calculate the final price after applying
 * the specified discount percentage.
 */
function calculateFinalPrice(price, discount) {
  return price * (1 - discount / 100);
}
```

**Documentation comment:**

```javascript
/**
 * Calculates the final price after applying a discount.
 *
 * @param {number} price - Original price.
 * @param {number} discount - Discount percentage.
 * @returns {number} Final price after discount.
 */
function calculateFinalPrice(price, discount) {
  return price * (1 - discount / 100);
}
```

# 🗁 Why Comments Matter

Comments are useful when code alone cannot communicate all relevant information.

They can explain:

* Why a particular implementation was chosen.
* Business rules and domain constraints.
* Non-obvious algorithms.
* Important assumptions.
* Compatibility requirements.
* Security-related decisions.
* Workarounds for external system limitations.
* Public API behavior.
* Known limitations and technical debt.

For example:

```javascript
// Payments must be processed in the account's billing currency
// to avoid unexpected currency conversion charges.
await paymentGateway.charge({
  accountId,
  amount,
  currency: account.billingCurrency
});
```

The comment explains a business constraint rather than simply describing the code.

# 🗁 Comments Should Explain Why, Not What

One of the most important clean-code principles is to avoid comments that merely repeat the implementation.

**Unnecessary comment:**

```javascript
// Increment the counter by one.
counter++;
```

The code already communicates this behavior.

**Useful comment:**

```javascript
// The provider allows only five verification attempts per hour.
const MAX_VERIFICATION_ATTEMPTS = 5;
```

The second comment provides context that cannot be inferred from the constant's name alone.

# 🗁 Types of Comments

### 🖆 Explanatory Comments

Explanatory comments describe non-obvious logic or implementation decisions.

```javascript
// Process older records first to preserve the migration dependency order.
const records = sortByMigrationVersion(migrations);
```

These comments are useful when the reason for an operation is not immediately obvious.

### 🖆 Business Rule Comments

Business rules often contain domain-specific requirements that are not obvious from technical implementation.

```javascript
// Orders above the configured threshold qualify for free delivery.
const qualifiesForFreeDelivery =
  order.total >= FREE_DELIVERY_THRESHOLD;
```

Such comments should remain synchronized with the actual business rules.

### 🖆 Warning Comments

Warning comments identify behavior that developers should understand before changing or using a particular implementation.

```javascript
// Do not remove this delay: the upstream service applies
// a temporary rate limit immediately after account creation.
await waitForProviderAvailability();
```

Warnings should explain the reason and, where possible, point to relevant documentation or issue references.

### 🖆 Legal and License Comments

Some source files require copyright, license, or attribution notices.

```javascript
/*
 * Copyright (c) 2026 Example Organization.
 * Licensed under the MIT License.
 */
```

Use the actual ownership and license information required by the project. Do not invent legal notices.

### 🖆 TODO Comments

TODO comments identify incomplete work or planned improvements.

```javascript
// TODO: Replace the temporary in-memory cache with Redis.
```

A useful TODO should provide enough context for someone to understand the remaining work.

When appropriate, associate it with a ticket or issue:

```javascript
// TODO(PROJ-142): Add retry handling for transient provider failures.
```

TODO comments should be reviewed periodically so they do not become permanent, forgotten tasks.

### 🖆 FIXME Comments

FIXME comments identify known defects or implementations that need correction.

```javascript
// FIXME: This calculation does not account for partial refunds.
const refundableAmount = order.total;
```

A FIXME should describe the problem clearly and ideally reference a tracked issue.

### 🖆 NOTE Comments

NOTE comments highlight information that may be important during future maintenance.

```javascript
// NOTE: This endpoint is also used by the mobile application.
```

Use NOTE comments selectively. Excessive annotations reduce their usefulness.

# 🗁 Comments Versus Self-Documenting Code

Self-documenting code communicates intent through meaningful names, clear structure, and understandable implementation.

**Code requiring an explanatory comment:**

```javascript
// Check whether the customer is eligible for a discount.
if (customer.type === "premium" && customer.accountAge > 365) {
  applyDiscount(customer);
}
```

**Improved implementation:**

```javascript
function isEligibleForLoyaltyDiscount(customer) {
  return (
    customer.type === "premium" &&
    customer.accountAge > 365
  );
}

if (isEligibleForLoyaltyDiscount(customer)) {
  applyDiscount(customer);
}
```

The improved implementation communicates the business rule through a meaningful function name.

However, self-documenting code does not eliminate the need for comments. A function name may explain what happens while a comment explains why a seemingly unusual business decision exists.

# 🗁 Avoid Redundant Comments

Redundant comments repeat information already obvious from the code.

**Poor example:**

```javascript
// Create a new user.
function createUser(userData) {
  // Save user to database.
  return userRepository.create(userData);
}
```

The comments add no meaningful information.

**Improved example:**

```javascript
function createUser(userData) {
  return userRepository.create(userData);
}
```

Avoid comments that simply translate source code into natural language.

# 🗁 Avoid Misleading and Outdated Comments

A comment that no longer matches the implementation is worse than having no comment.

**Incorrect example:**

```javascript
// Returns the user's first name.
function getUserName(user) {
  return `${user.firstName} ${user.lastName}`;
}
```

The comment says the function returns only the first name, but the implementation returns the full name.

**Corrected example:**

```javascript
// Returns the user's full name.
function getUserName(user) {
  return `${user.firstName} ${user.lastName}`;
}
```

When modifying code, review related comments and documentation.

# 🗁 Avoid Commented-Out Code

Old code should generally not remain commented out in source files.

**Poor example:**

```javascript
function calculateTotal(price, quantity) {
  // const total = price + quantity;
  // return total;

  return price * quantity;
}
```

Commented-out code creates confusion:

* Is it still needed?
* Is it an alternative implementation?
* Can it safely be removed?
* Does it represent an unfinished change?

Modern version control systems preserve historical implementations.

Prefer removing unused code and recovering previous versions from Git when necessary.

# 🗁 Avoid Noise Comments

Noise comments provide little or no useful information.

```javascript
// Constructor
class User {
  constructor(name) {
    this.name = name;
  }

  // Getter
  getName() {
    return this.name;
  }
}
```

These comments describe obvious language constructs.

A better implementation is simply:

```javascript
class User {
  constructor(name) {
    this.name = name;
  }

  getName() {
    return this.name;
  }
}
```

# 🗁 Comments for Complex Algorithms

Some algorithms are difficult to understand even when their implementation is correct and carefully structured.

In these cases, comments can explain the mathematical reasoning, algorithmic strategy, or important invariants.

Example:

```javascript
function binarySearch(sortedNumbers, target) {
  let left = 0;
  let right = sortedNumbers.length - 1;

  while (left <= right) {
    // Use the lower midpoint to keep the index within safe bounds.
    const middle = left + Math.floor((right - left) / 2);

    if (sortedNumbers[middle] === target) {
      return middle;
    }

    if (sortedNumbers[middle] < target) {
      left = middle + 1;
    } else {
      right = middle - 1;
    }
  }

  return -1;
}
```

The midpoint calculation avoids the potential overflow associated with adding two large indices in languages with fixed-width integer arithmetic. JavaScript's ordinary number representation has different integer behavior, but the form is still useful and portable.

A good algorithm comment should explain non-obvious reasoning, not narrate every comparison.

# 🗁 Documentation Comments and JSDoc

Documentation comments provide structured information about functions, classes, parameters, return values, and exceptions.

JavaScript developers commonly use JSDoc.

Example:

```javascript
/**
 * Calculates the total price of an order.
 *
 * @param {Array<{price: number, quantity: number}>} items
 *   Order items containing price and quantity.
 * @returns {number} Total price before taxes and shipping.
 * @throws {TypeError} If the items argument is not an array.
 */
function calculateOrderTotal(items) {
  if (!Array.isArray(items)) {
    throw new TypeError("Items must be an array");
  }

  return items.reduce(
    (total, item) => total + item.price * item.quantity,
    0
  );
}
```

JSDoc can support:

* IDE documentation.
* IntelliSense suggestions.
* Static analysis.
* Documentation generation.
* Better understanding of public APIs.

### 🖆 Common JSDoc Tags

| Tag | Purpose |
|---|---|
| `@param` | Documents a parameter |
| `@returns` | Describes the return value |
| `@throws` | Documents possible exceptions |
| `@example` | Provides usage examples |
| `@deprecated` | Marks an API as deprecated |
| `@see` | References related documentation |
| `@since` | Identifies when an API was introduced |
| `@typedef` | Defines a reusable type |
| `@template` | Documents a generic type parameter |

Example:

```javascript
/**
 * Retrieves a user by identifier.
 *
 * @param {number} userId - Unique user identifier.
 * @returns {Promise<Object|null>} Matching user or null.
 * @throws {Error} When the repository operation fails.
 * @example
 * const user = await getUserById(42);
 */
async function getUserById(userId) {
  return userRepository.findById(userId);
}
```

Documentation should describe actual behavior and meaningful constraints rather than merely repeat type information already available from the source.

# 🗁 Document Public APIs

Public functions, classes, and modules often need documentation because their users may not have access to their implementation details.

For example:

```javascript
/**
 * Creates a new payment.
 *
 * @param {Object} paymentData
 * @param {string} paymentData.customerId
 * @param {number} paymentData.amount
 * @param {string} paymentData.currency
 *
 * @returns {Promise<Object>} Created payment information.
 *
 * @throws {Error} If payment validation or processing fails.
 *
 * @example
 * await createPayment({
 *   customerId: "customer-123",
 *   amount: 1500,
 *   currency: "BDT"
 * });
 */
async function createPayment(paymentData) {
  return paymentService.create(paymentData);
}
```

Useful API documentation should explain:

* Purpose and behavior.
* Required parameters.
* Optional parameters and defaults.
* Return values.
* Possible errors.
* Side effects.
* Authentication and authorization requirements where applicable.
* Usage examples.
* Compatibility and deprecation information.

# 🗁 Comments in Different Programming Languages

Comment syntax and documentation conventions vary between languages.

### 🖆 JavaScript and TypeScript

```javascript
// Single-line comment

/*
 * Multi-line comment
 */

/**
 * JSDoc documentation comment.
 */
function greet(name) {
  return `Hello, ${name}`;
}
```

### 🖆 Python

```python
# Single-line comment

def calculate_total(price, quantity):
    """Calculate the total price.

    Args:
        price: Unit price.
        quantity: Number of units.

    Returns:
        Total price.
    """
    return price * quantity
```

Python commonly uses docstrings for documenting modules, classes, and functions.

### 🖆 Java

```java
/**
 * Calculates the total price.
 *
 * @param price Unit price.
 * @param quantity Number of units.
 * @return Total price.
 */
public double calculateTotal(double price, int quantity) {
    return price * quantity;
}
```

Java uses Javadoc conventions for generating API documentation.

### 🖆 PHP

```php
/**
 * Calculates the total price.
 *
 * @param float $price Unit price.
 * @param int $quantity Number of units.
 * @return float Total price.
 */
function calculateTotal(float $price, int $quantity): float {
    return $price * $quantity;
}
```

The documentation style should follow the language ecosystem and the project's established conventions.

# 🗁 Comments and Security

Comments must not expose confidential information.

Avoid placing the following information in source comments:

* Passwords.
* API keys.
* Access tokens.
* Private cryptographic keys.
* Personal information that does not belong in the source repository.
* Sensitive internal infrastructure details.

**Incorrect example:**

```javascript
// Production database password: secret-password-123
const databasePassword = process.env.DATABASE_PASSWORD;
```

The comment exposes a secret even though the application uses an environment variable.

**Improved example:**

```javascript
// Load the database credential from the deployment environment.
const databasePassword = process.env.DATABASE_PASSWORD;
```

Comments should also avoid disclosing implementation details that could unnecessarily expose security-sensitive architecture.

# 🗁 Comment Maintenance

Comments become technical debt when they are not updated alongside implementation changes.

Use a consistent maintenance process:

1. Review comments when modifying related code.
2. Remove comments that are no longer useful.
3. Update comments when behavior changes.
4. Verify documentation examples against current APIs.
5. Remove obsolete TODO and FIXME annotations.
6. Reference tracked issues for substantial future work.
7. Use automated documentation checks where appropriate.

# 🗁 Practical Example: Improving Comments

Consider this implementation:

```javascript
function processPayment(order) {
  // Check if order exists.
  if (!order) {
    // Return false if no order.
    return false;
  }

  // Get total.
  const total = order.price * order.quantity;

  // Check total.
  if (total > 0) {
    // Process payment.
    return paymentGateway.charge(total);
  }

  // Return false.
  return false;
}
```

Problems:

* Comments repeat the source code.
* Important business assumptions are not explained.
* The function name does not clearly describe the entire operation.
* The implementation mixes validation and payment processing.

**Improved implementation:**

```javascript
function calculateOrderTotal(order) {
  return order.price * order.quantity;
}

async function processOrderPayment(order, paymentGateway) {
  if (!order) {
    throw new Error("Order is required");
  }

  const total = calculateOrderTotal(order);

  if (total <= 0) {
    throw new Error("Order total must be positive");
  }

  // Payment authorization must use the order's recorded currency.
  return paymentGateway.charge({
    amount: total,
    currency: order.currency
  });
}
```

The improved version uses meaningful function names and removes redundant comments. The remaining comment explains an important business constraint.

# 🗁 A Practical Commenting Workflow

```mermaid
flowchart TD
    A["Write Understandable Code"] --> B["Identify Non-Obvious Behavior"]
    B --> C{"Does Additional Context Help?"}
    C -->|No| D["Do Not Add a Comment"]
    C -->|Yes| E["Write a Focused Explanation"]
    E --> F["Verify Comment Accuracy"]
    D --> G["Review Code"]
    F --> G
    G --> H["Maintain Comments During Future Changes"]
```

# 🗁 Practical Exercise

Create a payment-processing module and improve its comments.

Your implementation should include:

* Payment validation.
* Payment calculation.
* Payment processing.
* Payment status retrieval.
* Refund handling.

Requirements:

1. Use meaningful function and variable names.
2. Remove comments that simply describe obvious statements.
3. Add comments for important business rules.
4. Document public functions using JSDoc.
5. Document parameters, return values, and possible errors.
6. Avoid commented-out code.
7. Remove misleading or obsolete comments.
8. Never include secrets in comments.
9. Ensure documentation matches actual implementation.

# 🗁 Comment Review Checklist

Before committing code, review the following:

* Does the comment provide information that the code cannot communicate clearly?
* Does it explain why rather than simply what?
* Is the comment accurate?
* Does it match the current implementation?
* Is it concise and specific?
* Does it avoid repeating obvious code?
* Are public APIs documented appropriately?
* Are TODO and FIXME comments actionable?
* Has commented-out code been removed?
* Does it avoid exposing sensitive information?
* Are examples consistent with the current API?

# 🗁 Knowledge Check

1. What is the purpose of code comments?
2. Why should comments explain why rather than what?
3. What is the difference between a regular comment and a documentation comment?
4. What is JSDoc?
5. Why are redundant comments harmful?
6. Why should commented-out code generally be removed?
7. When are warning comments useful?
8. What information should public API documentation contain?
9. Why can outdated comments become technical debt?
10. What types of sensitive information should never appear in comments?

# 🗁 Key Takeaways

* Comments should provide meaningful context that cannot be easily understood from the implementation.
* Prefer self-documenting code through meaningful names and clear structure.
* Explain important business rules, assumptions, constraints, and non-obvious decisions.
* Avoid redundant, misleading, outdated, and noise comments.
* Remove commented-out code and rely on version control for historical implementations.
* Use documentation conventions such as JSDoc where appropriate.
* Keep public API documentation accurate and useful.
* Never expose secrets or sensitive information in source comments.
* Maintain comments whenever related implementation behavior changes.

Good comments improve understanding when they provide information that code alone cannot express. The best commenting strategy combines clear implementation with concise, accurate, and purposeful documentation.

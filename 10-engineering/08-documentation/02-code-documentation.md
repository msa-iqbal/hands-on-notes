# Code Documentation

Code documentation explains the purpose, behavior, interfaces, constraints, and important implementation decisions within a software codebase.

It helps developers understand unfamiliar code, use reusable components correctly, maintain existing functionality, and extend systems safely.

Good code documentation complements readable source code. It does not replace meaningful naming, clear functions, appropriate architecture, or automated tests.

The objective is to document information that is valuable to understand but may not be immediately obvious from the implementation itself.

### 🖆 Learning Objectives

By the end of this document, you should be able to:

* Understand the purpose of code documentation.
* Distinguish useful comments from unnecessary comments.
* Document functions, classes, modules, and interfaces.
* Write effective API and type documentation.
* Use documentation conventions across programming languages.
* Generate documentation from source code.
* Maintain documentation as implementation changes.
* Apply practical code documentation standards.

# 🗁 What Is Code Documentation?

### 🖆 Definition

Code documentation is information written alongside or associated with source code to explain how software components work and how they should be used.

It may describe:

* Function responsibilities.
* Class behavior.
* Module responsibilities.
* Input parameters.
* Return values.
* Exceptions and error conditions.
* Public interfaces.
* Constraints and assumptions.
* Complex algorithms.
* Important implementation decisions.

### 🖆 Example

Consider a function that calculates an order's final price.

Without documentation:

```javascript
function calculateTotal(items, taxRate, discountRate) {
  const subtotal = items.reduce(
    (total, item) => total + item.price * item.quantity,
    0
  );

  return subtotal * (1 - discountRate) * (1 + taxRate);
}
```

The implementation is readable, but important questions remain:

* Are tax and discount rates decimals or percentages?
* Can item quantities be zero?
* Are negative prices allowed?
* Does the function validate input?

A useful documented version:

```javascript
/**
 * Calculates the final order total after applying a discount and tax.
 *
 * @param {Array<{price: number, quantity: number}>} items
 *   Items included in the order.
 * @param {number} taxRate
 *   Tax rate represented as a decimal, such as 0.10 for 10%.
 * @param {number} discountRate
 *   Discount rate represented as a decimal, such as 0.15 for 15%.
 * @returns {number} Final order total before currency rounding.
 */
function calculateTotal(items, taxRate, discountRate) {
  const subtotal = items.reduce(
    (total, item) => total + item.price * item.quantity,
    0
  );

  return subtotal * (1 - discountRate) * (1 + taxRate);
}
```

This documentation communicates the function's contract more clearly.

# 🗁 Why Code Documentation Matters

### 🖆 Understandability

Documentation helps developers understand code without reconstructing every implementation detail.

This is particularly valuable when working with unfamiliar modules, complex algorithms, or legacy systems.

### 🖆 Maintainability

Clear documentation helps developers identify:

* Expected behavior.
* Important constraints.
* Dependency assumptions.
* Error conditions.
* Public interfaces.

It reduces the risk of introducing changes that violate existing expectations.

### 🖆 Reusability

Documented components are easier to reuse because developers understand their supported inputs, outputs, and limitations.

### 🖆 Collaboration

Shared documentation reduces repeated explanations between team members.

It also provides useful context during code reviews and technical discussions.

### 🖆 Onboarding

New developers can understand important components more quickly when their responsibilities and interfaces are documented.

### 🖆 Safer Refactoring

Documented contracts make it easier to identify behavior that must remain compatible during refactoring.

# 🗁 Principles of Good Code Documentation

### 🖆 Document Intent, Not Obvious Syntax

Avoid comments that simply repeat what the code already communicates.

Poor:

```javascript
// Increment counter by one
counter++;
```

Better:

```javascript
// Reserve the next sequence number for this transaction.
counter++;
```

The second comment explains the purpose rather than the syntax.

### 🖆 Explain Why, Not Just What

Source code usually describes what happens.

Documentation becomes more valuable when it explains why a particular decision exists.

Example:

```javascript
// Use a short timeout because this dependency is optional
// and must not delay the primary checkout operation.
const timeout = 2000;
```

### 🖆 Keep Documentation Accurate

Documentation must reflect the actual implementation.

Incorrect comments can be more dangerous than missing comments because developers may trust information that is no longer true.

### 🖆 Keep Documentation Concise

Prefer short, meaningful explanations over unnecessary paragraphs.

Detailed information should be placed in dedicated documentation when it exceeds the scope of the source code.

### 🖆 Use Consistent Conventions

Follow the language and framework documentation standards.

Consistent formatting makes documentation easier to scan and maintain.

### 🖆 Document Public Contracts

Prioritize documentation for:

* Exported functions.
* Public classes.
* Interfaces.
* Shared libraries.
* Reusable modules.
* External integrations.
* Configuration options.

Internal implementation details generally need documentation only when their behavior is non-obvious or important.

# 🗁 Types of Code Documentation

### 🖆 Inline Comments

Inline comments explain specific statements or implementation decisions.

Example:

```javascript
function calculateRetryDelay(attempt) {
  // Exponential backoff reduces pressure on an unavailable service.
  return Math.min(1000 * 2 ** attempt, 30000);
}
```

Use inline comments when the reason behind a particular operation is not obvious.

### 🖆 Block Comments

Block comments explain a larger section of code or a complex operation.

Example:

```javascript
/*
 * The following calculation normalizes incoming measurements
 * into the standard unit used by the reporting service.
 */
function normalizeMeasurement(value, unit) {
  // Implementation
}
```

### 🖆 Documentation Comments

Documentation comments use structured syntax that tools can parse and convert into generated documentation.

Examples include:

* JSDoc for JavaScript.
* TSDoc for TypeScript.
* Docstrings for Python.
* Javadoc for Java.
* XML documentation comments for C#.
* Rustdoc for Rust.

### 🖆 Module Documentation

Module documentation explains the responsibility of a file or package.

Example:

```javascript
/**
 * Customer repository module.
 *
 * Provides database operations for customer records,
 * including retrieval, creation, and updates.
 */
```

### 🖆 API Documentation

API documentation describes public interfaces, including functions, classes, methods, and HTTP endpoints.

A detailed API documentation topic is covered separately in this curriculum.

# 🗁 Function Documentation

### 🖆 What to Document

A function's documentation should explain:

* Purpose.
* Parameters.
* Parameter types.
* Return value.
* Possible exceptions.
* Important constraints.
* Side effects when relevant.

### 🖆 JavaScript JSDoc

JSDoc is a documentation syntax commonly used in JavaScript projects.

Example:

```javascript
/**
 * Finds a customer using their unique identifier.
 *
 * @param {string} customerId - Unique customer identifier.
 * @returns {Promise<object|null>} Customer record or null.
 * @throws {Error} When the database operation fails.
 */
async function findCustomer(customerId) {
  return customerRepository.findById(customerId);
}
```

### 🖆 TypeScript Documentation

TypeScript provides static types, while documentation comments can explain semantic behavior and constraints.

```typescript
/**
 * Calculates the shipping fee for an order.
 *
 * @param weight - Package weight in kilograms.
 * @param destination - Destination country code.
 * @returns Shipping cost in the configured currency.
 */
function calculateShipping(
  weight: number,
  destination: string
): number {
  // Implementation
  return 0;
}
```

### 🖆 Python Docstrings

Python uses docstrings to describe modules, classes, and functions.

```python
def calculate_discount(price: float, rate: float) -> float:
    """
    Calculate the discounted price.

    Args:
        price: Original price.
        rate: Discount rate as a decimal.

    Returns:
        Price after applying the discount.
    """
    return price * (1 - rate)
```

### 🖆 Java Javadoc

Java uses Javadoc comments for documenting classes, methods, and fields.

```java
/**
 * Calculates the discounted price.
 *
 * @param price Original price.
 * @param rate Discount rate as a decimal.
 * @return Price after applying the discount.
 */
public double calculateDiscount(double price, double rate) {
    return price * (1 - rate);
}
```

# 🗁 Class and Interface Documentation

### 🖆 Class Documentation

Class documentation should describe:

* The class's responsibility.
* Important behavior.
* Construction requirements.
* Dependencies.
* Lifecycle expectations.
* Important constraints.

Example:

```typescript
/**
 * Manages customer registration and account creation.
 *
 * Coordinates validation, customer persistence, and
 * registration-related business rules.
 */
class CustomerRegistrationService {
  // Implementation
}
```

### 🖆 Method Documentation

Document public methods when their behavior or contract needs clarification.

```typescript
/**
 * Registers a new customer.
 *
 * @param input - Validated registration information.
 * @returns The newly created customer.
 * @throws DuplicateEmailError if the email is already registered.
 */
async register(input: RegistrationInput): Promise<Customer> {
  // Implementation
}
```

### 🖆 Interface Documentation

Interfaces describe contracts between components.

Document important expectations that are not obvious from their types.

```typescript
/**
 * Defines the operations required for customer persistence.
 *
 * Implementations must enforce customer identifier uniqueness.
 */
interface CustomerRepository {
  findById(id: string): Promise<Customer | null>;

  create(input: CreateCustomerInput): Promise<Customer>;
}
```

### 🖆 Document Invariants

An invariant is a condition that must remain true throughout an object's valid lifecycle.

For example:

```typescript
/**
 * Bank account invariant:
 * The balance must never become negative.
 */
class BankAccount {
  private balance: number;

  constructor(initialBalance: number) {
    this.balance = initialBalance;
  }
}
```

Invariants are especially useful when documenting domain models and complex business rules.

# 🗁 Module and Package Documentation

### 🖆 Module Responsibility

A module should have a clear purpose.

Documentation can explain:

* What the module provides.
* Which components it exports.
* Which responsibilities it owns.
* Which dependencies it requires.
* How other modules should interact with it.

Example:

```javascript
/**
 * Authentication module.
 *
 * Exports authentication services, token utilities,
 * and middleware used to protect application routes.
 */
```

### 🖆 Package Documentation

Package documentation provides information about a reusable library or application package.

It may include:

* Package purpose.
* Installation.
* Public exports.
* Usage examples.
* Dependencies.
* Compatibility requirements.
* Configuration.

### 🖆 Avoid Documenting Every File Automatically

A comment at the beginning of every file is not always useful.

Document modules where the responsibility, public contract, or important constraints benefit from an explanation.

# 🗁 Documenting Parameters and Return Values

### 🖆 Parameter Documentation

Describe parameters when their meaning, units, constraints, or accepted values are not obvious.

Example:

```javascript
/**
 * @param {number} timeout
 * Timeout duration in milliseconds.
 */
```

This is clearer than simply describing `timeout` as a number.

### 🖆 Optional Parameters

Document optional values and their defaults.

```javascript
/**
 * @param {string} locale - Locale identifier.
 * @param {string} [currency="USD"] - Currency code.
 */
```

### 🖆 Return Values

Explain what a function returns, including meaningful special cases.

Examples:

* Returns a customer record when found.
* Returns `null` when no customer exists.
* Returns a promise that resolves after persistence.
* Returns an empty array when no results match.

### 🖆 Exceptions and Errors

Document important exceptions and error conditions.

```javascript
/**
 * @throws {ValidationError} When input is invalid.
 * @throws {DuplicateEmailError} When the email already exists.
 */
```

Do not list every possible low-level failure when it does not help the caller understand the contract.

# 🗁 Documenting Complex Logic and Algorithms

### 🖆 Explain Non-Obvious Decisions

Complex algorithms often need explanations of their purpose, assumptions, and constraints.

Example:

```javascript
function calculateBackoff(attempt) {
  // Exponential backoff prevents repeated retries
  // from overwhelming a service during an outage.
  const delay = 1000 * 2 ** attempt;

  return Math.min(delay, 30000);
}
```

### 🖆 Document Algorithm Complexity

When performance characteristics matter, document time and space complexity.

Example:

```javascript
/**
 * Searches a sorted array using binary search.
 *
 * Time complexity: O(log n)
 * Space complexity: O(1)
 */
function binarySearch(items, target) {
  let left = 0;
  let right = items.length - 1;

  while (left <= right) {
    const middle = Math.floor((left + right) / 2);

    if (items[middle] === target) {
      return middle;
    }

    if (items[middle] < target) {
      left = middle + 1;
    } else {
      right = middle - 1;
    }
  }

  return -1;
}
```

Complexity documentation is useful when it influences how a function should be used.

### 🖆 Document Important Constraints

Examples:

* Input must be sorted.
* Values must be non-negative.
* The operation is not thread-safe.
* The function performs network I/O.
* The operation may partially complete.
* Results may be cached.

These constraints can significantly affect how other developers use a component.

# 🗁 Documenting Side Effects

### 🖆 What Are Side Effects?

A side effect occurs when a function changes state or interacts with something outside its local computation.

Examples include:

* Writing to a database.
* Modifying global state.
* Sending an email.
* Publishing an event.
* Writing a file.
* Making an HTTP request.
* Updating a cache.

### 🖆 Why Document Side Effects?

A function name may not reveal that it modifies external state.

Example:

```javascript
/**
 * Creates an order and publishes an order-created event.
 *
 * Side effects:
 * - Persists the order.
 * - Publishes an event after successful persistence.
 */
async function createOrder(input) {
  // Implementation
}
```

This information helps callers understand the consequences of invoking the function.

# 🗁 TODO, FIXME, and HACK Comments

### 🖆 TODO

A TODO comment identifies work that has not yet been completed.

```javascript
// TODO: Add pagination support for large customer collections.
```

### 🖆 FIXME

A FIXME comment identifies a known defect or implementation problem.

```javascript
// FIXME: Handle timezone differences when calculating expiry dates.
```

### 🖆 HACK

A HACK comment identifies a temporary workaround or non-ideal implementation.

```javascript
// HACK: Temporary compatibility handling for the legacy API.
```

### 🖆 Best Practices

TODO, FIXME, and HACK comments should:

* Explain the unresolved issue.
* Provide useful context.
* Reference a ticket when appropriate.
* Be reviewed periodically.
* Be removed when the work is completed.

Avoid leaving unresolved markers indefinitely without ownership or tracking.

# 🗁 Documenting Configuration

### 🖆 Environment Variables

Document configuration options that developers or operators must provide.

Example:

```markdown
# Environment Variables

| Variable | Description | Required |
|---|---|---|
| PORT | HTTP server port | No |
| DATABASE_URL | Database connection string | Yes |
| NODE_ENV | Runtime environment | No |
| JWT_SECRET | Token signing secret | Yes |
```

### 🖆 Configuration Defaults

Explain default values and how they affect application behavior.

For example:

```javascript
const port = Number(process.env.PORT ?? 3000);
```

The documentation should state that the default HTTP port is `3000`.

### 🖆 Security Considerations

Never include real credentials, API keys, private tokens, or production secrets in source-code documentation.

Document how to configure secrets without revealing their values.

# 🗁 Documentation Generation Tools

### 🖆 JSDoc

JSDoc generates JavaScript documentation from structured comments.

Example command:

```bash
npm install --save-dev jsdoc
npx jsdoc src -r -d docs/api
```

The generated output can provide HTML documentation for documented JavaScript modules.

### 🖆 TypeDoc

TypeDoc generates documentation from TypeScript source code and type information.

Example:

```bash
npm install --save-dev typedoc
npx typedoc src/index.ts
```

### 🖆 Sphinx

Sphinx is commonly used to generate Python documentation.

It supports structured documentation, cross-references, and multiple output formats.

### 🖆 Javadoc

Javadoc generates API documentation from Java source comments.

Example:

```bash
javadoc -d docs/api src/main/java/com/example/*.java
```

### 🖆 XML Documentation and DocFX

C# projects commonly use XML documentation comments.

DocFX can generate documentation websites from .NET API information and Markdown content.

# 🗁 Documentation and Source Control

### 🖆 Keep Documentation Near the Code

For many projects, documentation should live alongside the implementation it describes.

Example:

```text
src/
├── customers/
│   ├── customer.service.ts
│   ├── customer.repository.ts
│   └── customer.types.ts
├── payments/
│   ├── payment.service.ts
│   └── payment.gateway.ts
└── README.md

docs/
├── architecture.md
└── development-guide.md
```

### 🖆 Review Documentation Changes

Documentation updates should be included in code reviews when implementation changes affect documented behavior.

Reviewers should check:

* Accuracy.
* Completeness.
* Consistency.
* Broken links.
* Incorrect examples.
* Outdated descriptions.

### 🖆 Version Documentation

For libraries and public APIs, documentation may need to correspond to specific software versions.

A user working with version 2 should not unknowingly follow instructions that apply only to version 3.

### 🖆 Documentation as Code

Documentation as Code means applying software engineering practices to documentation.

Common practices include:

* Git version control.
* Pull request reviews.
* Automated builds.
* Link checking.
* Spell checking.
* Documentation tests.
* Continuous integration.

# 🗁 Common Code Documentation Mistakes

### 🖆 Commenting Obvious Code

Poor:

```javascript
// Return the user
return user;
```

The comment adds no useful information.

**Better approach:** Remove comments that merely repeat obvious statements.

### 🖆 Outdated Comments

The implementation changes while the comment remains unchanged.

**Better approach:** Update or remove documentation whenever behavior changes.

### 🖆 Excessive Documentation

Documenting every line creates noise and makes important explanations harder to find.

**Better approach:** Prioritize public contracts, constraints, side effects, and non-obvious decisions.

### 🖆 Unclear Terminology

Using inconsistent names for the same concept confuses readers.

**Better approach:** Follow project terminology consistently.

### 🖆 Missing Error Information

Documenting only successful behavior can leave callers uncertain about failure conditions.

**Better approach:** Explain important exceptions and error responses.

### 🖆 Documentation That Promises More Than the Code

A comment may describe a guarantee that the implementation does not actually provide.

**Better approach:** Verify every important documented guarantee against implementation and tests.

# 🗁 Practical Example

### 🖆 Documenting a Customer Service

Consider a service responsible for retrieving customer records and creating new customers.

```typescript
interface Customer {
  id: string;
  name: string;
  email: string;
}

interface CreateCustomerInput {
  name: string;
  email: string;
}

/**
 * Provides customer-related application operations.
 *
 * Coordinates customer retrieval and creation through
 * the customer repository.
 */
class CustomerService {
  constructor(private readonly repository: CustomerRepository) {}

  /**
   * Retrieves a customer by their unique identifier.
   *
   * @param id - Unique customer identifier.
   * @returns The matching customer or null when not found.
   */
  async findById(id: string): Promise<Customer | null> {
    return this.repository.findById(id);
  }

  /**
   * Creates a new customer.
   *
   * @param input - Customer creation information.
   * @returns The persisted customer record.
   * @throws DuplicateEmailError when the email already exists.
   */
  async create(input: CreateCustomerInput): Promise<Customer> {
    return this.repository.create(input);
  }
}
```

The example demonstrates:

* Class-level responsibility.
* Dependency information through constructor injection.
* Method purpose.
* Parameter descriptions.
* Return behavior.
* Important error conditions.

The documentation should match the actual repository contract and error behavior.

# 🗁 Code Documentation Checklist

### 🖆 Before Writing

* [ ] Identify the intended audience.
* [ ] Determine which behavior needs explanation.
* [ ] Check existing documentation conventions.
* [ ] Identify public interfaces and important constraints.

### 🖆 While Writing

* [ ] Explain purpose and intent.
* [ ] Document important parameters and return values.
* [ ] Describe significant errors and side effects.
* [ ] Explain non-obvious implementation decisions.
* [ ] Use consistent terminology.
* [ ] Avoid comments that repeat obvious code.
* [ ] Keep descriptions concise and accurate.

### 🖆 Before Publishing

* [ ] Verify documentation against implementation.
* [ ] Review code examples.
* [ ] Check links and references.
* [ ] Remove obsolete comments.
* [ ] Ensure generated documentation builds successfully.
* [ ] Include relevant documentation updates in the pull request.

# 🗁 Knowledge Check

### 🖆 Questions

1. What is code documentation?
2. Why should comments explain intent instead of repeating syntax?
3. What information should a public function document?
4. What is the difference between inline comments and documentation comments?
5. Why should important side effects be documented?
6. What is an invariant?
7. When should TODO and FIXME comments be used?
8. What is the purpose of JSDoc?
9. Why is documentation versioning important for public libraries?
10. What does Documentation as Code mean?

### 🖆 Practical Exercises

**Exercise: Document an Existing Function**

Select a function from an existing project.

Document:

* Purpose.
* Parameters.
* Return value.
* Exceptions.
* Constraints.
* Side effects.

Avoid explaining obvious implementation statements.

**Exercise: Document a Class**

Choose a service or repository class.

Write class-level documentation and document its public methods.

Explain responsibilities, dependencies, and important behavioral guarantees.

**Exercise: Generate API Documentation**

Create a small JavaScript or TypeScript module and generate documentation using JSDoc or TypeDoc.

Inspect the generated output and correct any missing or inaccurate information.

**Exercise: Review Documentation Quality**

Find five comments in an existing codebase.

Classify each as:

* Useful.
* Redundant.
* Outdated.
* Inaccurate.
* Missing important context.

Rewrite the comments that need improvement.

# 🗁 Key Takeaways

* Code documentation explains important behavior and contracts within source code.
* Good documentation complements readable and well-structured implementation.
* Document public interfaces, constraints, side effects, and non-obvious decisions.
* Function documentation should explain meaningful inputs, outputs, and failure conditions.
* Comments should explain why decisions exist rather than repeat obvious syntax.
* Documentation must remain synchronized with implementation.
* Tools such as JSDoc, TypeDoc, Sphinx, and Javadoc can generate reference documentation.
* Documentation as Code brings version control, reviews, and automation into documentation workflows.
* Accurate, concise documentation improves collaboration, onboarding, and long-term maintainability.

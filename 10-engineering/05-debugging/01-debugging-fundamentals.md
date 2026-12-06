# Debugging Fundamentals

Debugging fundamentals are the core concepts, principles, and techniques used to investigate software defects systematically.

Before using advanced debugging tools, developers must understand how programs execute, how defects originate, how to reproduce unexpected behavior, and how to identify root causes.

A strong foundation in debugging improves problem-solving ability, reduces investigation time, and helps prevent recurring software defects.

### 🖆 Learning Objectives

By the end of this document, you will understand how to:

* Explain the fundamentals of software debugging.
* Distinguish errors, defects, failures, and exceptions.
* Identify common categories of programming errors.
* Understand program execution and application state.
* Reproduce and isolate defects.
* Form and test debugging hypotheses.
* Apply systematic root-cause analysis.
* Understand deterministic and nondeterministic bugs.
* Use defensive debugging techniques.
* Prevent recurring defects through testing and documentation.

# 🗁 The Foundations of Debugging

Debugging begins with understanding the relationship between source code, program execution, and observable behavior.

A program receives input, processes data, executes instructions, and produces output or side effects.

When actual behavior differs from expected behavior, a defect may exist somewhere in this execution process.

### 🖆 Expected Versus Actual Behavior

Consider:

```typescript
function calculateTotal(price: number, quantity: number): number {
  return price + quantity;
}

const result = calculateTotal(100, 3);

console.log(result);
```

Expected result:

```text
300
```

Actual result:

```text
103
```

The function executes successfully, but its implementation is incorrect.

The problem is a logical defect: multiplication was intended, but addition was implemented.

Correct implementation:

```typescript
function calculateTotal(price: number, quantity: number): number {
  return price * quantity;
}
```

Debugging involves discovering why actual behavior differs from expected behavior and establishing that the correction restores the intended result.

### 🖆 The Debugging Mindset

Effective debugging requires:

* Curiosity about unexpected behavior.
* Evidence-based reasoning.
* Patience when investigating complex problems.
* Understanding of the application architecture.
* Willingness to challenge assumptions.
* Controlled experimentation.
* Verification before declaring a problem resolved.

Avoid immediately changing code when an error appears. First understand the conditions under which it occurs.

# 🗁 Understanding Software Defects

A defect can originate at different levels of a software system.

### 🖆 Syntax Errors

Syntax errors occur when source code violates language grammar.

Example:

```typescript
function greet(name: string {
  return `Hello, ${name}`;
}
```

The function declaration has an invalid parameter-list syntax.

Correct version:

```typescript
function greet(name: string): string {
  return `Hello, ${name}`;
}
```

Modern editors and compilers often identify syntax errors before application execution.

### 🖆 Type Errors

Type errors occur when values are used incompatibly with their expected types.

Example:

```typescript
const age: number = "25";
```

TypeScript rejects this assignment because a string cannot be assigned to a variable declared as a number.

Type errors can also appear at runtime in dynamically typed environments.

### 🖆 Runtime Errors

Runtime errors occur while an application is executing.

Example:

```typescript
const user = null;

console.log(user.name);
```

Accessing `name` on `null` produces a runtime exception.

### 🖆 Logical Errors

Logical errors occur when code executes but does not implement the intended behavior.

Example:

```typescript
function isAdult(age: number): boolean {
  return age > 18;
}
```

If the requirement considers someone aged 18 an adult, this implementation is incorrect.

Correct version:

```typescript
function isAdult(age: number): boolean {
  return age >= 18;
}
```

### 🖆 Integration Errors

Integration errors occur when different components fail to work together correctly.

Examples:

* Incorrect API request structure.
* Incompatible response formats.
* Invalid authentication headers.
* Incorrect database mappings.
* Missing event subscriptions.

### 🖆 Concurrency Errors

Concurrency errors occur when multiple operations interact in an unexpected order.

Common examples:

* Race conditions.
* Deadlocks.
* Lost updates.
* Incorrect synchronization.
* Shared-state corruption.

# 🗁 Error, Exception, and Failure

These concepts are related but have different meanings.

### 🖆 Error

An error describes a problem or incorrect condition.

Examples include syntax errors, type errors, configuration errors, and logical errors.

### 🖆 Exception

An exception is an event that interrupts or changes normal program execution.

JavaScript example:

```typescript
function divide(a: number, b: number): number {
  if (b === 0) {
    throw new Error("Division by zero is not allowed");
  }

  return a / b;
}
```

The function explicitly throws an exception when the divisor is zero.

### 🖆 Failure

A failure is an externally observable inability of a system or component to perform its required function.

Examples:

* An API returns an unexpected status code.
* A payment operation fails.
* A database query returns incorrect records.
* An application crashes.
* A background job does not complete.

A defect may exist without causing an immediate failure. The failure may only occur when specific execution conditions are met.

# 🗁 Understanding Program State

Program state represents the information maintained by an application at a particular point during execution.

State includes:

* Variable values.
* Object properties.
* Function parameters.
* Local and global variables.
* Database records.
* Cache contents.
* Session information.
* Application configuration.

Understanding state is essential because many defects occur when values become unexpected.

### 🖆 Inspecting Variable State

```typescript
function calculateDiscount(
  price: number,
  discountRate: number
): number {
  const discount = price * discountRate;

  const finalPrice = price - discount;

  return finalPrice;
}

console.log(calculateDiscount(1000, 0.1));
```

During debugging, inspect:

| Variable | Expected value |
|---|---:|
| `price` | 1000 |
| `discountRate` | 0.1 |
| `discount` | 100 |
| `finalPrice` | 900 |

If `discountRate` unexpectedly contains `10`, the problem may originate in input conversion or configuration rather than the calculation itself.

### 🖆 State Transition

Applications continuously change state through operations.

```mermaid
flowchart TD
    A["Initial State"] --> B["Receive Input"]
    B --> C["Validate Input"]
    C --> D["Update Application State"]
    D --> E["Perform Business Operation"]
    E --> F["Generate Output"]
```

Debugging often involves identifying the exact transition where the state becomes incorrect.

# 🗁 Reproducing a Bug

A reproducible bug is easier to investigate because developers can repeatedly observe the same behavior.

### 🖆 Reproduction Steps

A useful bug reproduction includes:

* Initial application state.
* Input values.
* User actions or API requests.
* Execution environment.
* Relevant application configuration.
* Actual result.
* Expected result.

Example:

```text
Problem:
Order total is incorrect.

Steps:
1. Open the checkout page.
2. Add a product priced at 500.
3. Set quantity to 3.
4. Apply a 10% discount.
5. Submit the order.

Expected:
1350

Actual:
1500
```

The reproduction identifies the conditions under which the calculation fails.

### 🖆 Minimal Reproduction

A minimal reproduction removes unrelated components while preserving the defect.

Original application:

```text
Frontend
  |
  v
API Gateway
  |
  v
Authentication Service
  |
  v
Order Service
  |
  v
Pricing Service
  |
  v
Database
```

If the problem concerns discount calculation, a minimal reproduction may require only the pricing function and its input.

Benefits:

* Less code to inspect.
* Fewer possible causes.
* Faster experimentation.
* Easier automated testing.
* Easier communication with other developers.

### 🖆 Reproduction When the Bug Is Intermittent

When a bug does not happen consistently, record:

* Request identifiers.
* Timestamps.
* Input values.
* Execution environment.
* Application version.
* Concurrent activity.
* Network conditions.
* Relevant system metrics.

For asynchronous applications, timing and execution order may be important.

# 🗁 Isolating the Problem

Problem isolation narrows an investigation to the smallest possible area of the system.

### 🖆 Divide and Conquer

Suppose an API request produces incorrect data.

Possible layers include:

```text
Client Input
    |
    v
Request Validation
    |
    v
Business Logic
    |
    v
Repository
    |
    v
Database
    |
    v
Response Transformation
```

Inspect each layer to identify where the data first becomes incorrect.

For example:

* If client input is already incorrect, investigate the frontend.
* If validated input is correct but business output is wrong, investigate business logic.
* If the repository returns incorrect records, investigate the query.
* If repository data is correct but the response is wrong, inspect serialization.

### 🖆 Binary Search Through Execution

When a large function contains many operations, inspect intermediate results.

```typescript
function processInvoice(invoice: Invoice) {
  const validated = validateInvoice(invoice);

  const calculated = calculateInvoice(validated);

  const taxed = applyTax(calculated);

  const finalized = finalizeInvoice(taxed);

  return finalized;
}
```

Inspect each intermediate result to identify the first incorrect value.

This is more effective than changing every operation at once.

# 🗁 Hypothesis-Driven Debugging

A debugging hypothesis is a testable explanation for an observed defect.

Instead of guessing randomly, develop possible explanations and verify them with evidence.

### 🖆 Example

Problem: An API sometimes returns an empty customer list.

Possible hypotheses:

| Hypothesis | Investigation |
|---|---|
| Database query is incorrect | Inspect generated SQL and results |
| User permissions are incorrect | Inspect authorization context |
| Cache contains stale data | Compare cached and database results |
| Request parameters are missing | Inspect incoming request |
| Database connection is unstable | Inspect connection and error metrics |

### 🖆 Hypothesis Testing Process

1. Describe the observed problem.
2. Identify possible causes.
3. Rank causes by supporting evidence.
4. Design an experiment.
5. Observe the result.
6. Accept, reject, or revise the hypothesis.
7. Repeat until the root cause is established.

### 🖆 Example Experiment

Suppose the application uses a cache.

Compare the results with caching enabled and disabled in a controlled environment.

If disabling the cache removes the problem, investigate cache invalidation, expiration, key construction, and synchronization.

This is evidence that narrows the investigation; it does not automatically prove which cache mechanism is defective.

# 🗁 Root-Cause Analysis

Root-cause analysis identifies the underlying reason a defect occurs.

A good correction addresses the cause rather than merely hiding the visible symptom.

### 🖆 Example: Five Whys

Problem: Orders are sometimes saved with incorrect totals.

**Why 1:** Why are totals incorrect?

Because the order service sometimes uses an outdated product price.

**Why 2:** Why is the product price outdated?

Because the service reads from a cache.

**Why 3:** Why does the cache contain an outdated value?

Because price updates do not consistently invalidate cached entries.

**Why 4:** Why is invalidation inconsistent?

Because some update paths bypass the cache invalidation logic.

**Why 5:** Why do update paths bypass the logic?

Because cache invalidation is implemented separately in multiple services.

Potential root cause: Cache invalidation responsibility is distributed inconsistently across the application.

Possible correction:

* Centralize price update operations.
* Establish a consistent cache invalidation mechanism.
* Add tests covering every update path.
* Monitor cache consistency.

The Five Whys technique is a structured investigation aid, not a guarantee that every problem has exactly five causes.

### 🖆 Fishbone Analysis

Fishbone analysis organizes possible causes into categories.

Common categories include:

* People.
* Process.
* Technology.
* Environment.
* Data.
* Dependencies.

Example:

```mermaid
flowchart TD
    A["Incorrect Order Total"]
    A --> B["Application Logic"]
    A --> C["Database"]
    A --> D["Cache"]
    A --> E["Input Data"]
    A --> F["External Services"]
    B --> B1["Calculation defect"]
    C --> C1["Stale record"]
    D --> D1["Invalidation failure"]
    E --> E1["Incorrect quantity"]
    F --> F1["Incorrect pricing response"]
```

# 🗁 Deterministic and Nondeterministic Bugs

Understanding whether a defect occurs consistently helps determine the investigation strategy.

### 🖆 Deterministic Bugs

A deterministic bug produces the same incorrect behavior when the same relevant conditions and inputs are reproduced.

Example:

```typescript
function calculateTax(price: number): number {
  return price * 0.5;
}
```

If the intended tax rate is 10%, the incorrect result is repeatable.

### 🖆 Nondeterministic Bugs

A nondeterministic bug may produce different outcomes under apparently identical conditions.

Possible causes:

* Thread scheduling.
* Concurrent requests.
* Network timing.
* External service availability.
* Shared mutable state.
* Time-dependent logic.

Example:

```typescript
let balance = 100;

async function withdraw(amount: number) {
  const currentBalance = balance;

  await new Promise((resolve) => setTimeout(resolve, 10));

  if (currentBalance >= amount) {
    balance = currentBalance - amount;
  }
}
```

Two concurrent withdrawals can read the same initial balance and overwrite each other's updates.

The result depends on operation ordering.

### 🖆 Deterministic Versus Nondeterministic Comparison

| Characteristic | Deterministic | Nondeterministic |
|---|---|---|
| Reproduction | Usually consistent | May be intermittent |
| Input | Same relevant input | May involve hidden timing or state |
| Investigation | Inspect logic and data | Inspect timing, concurrency, and environment |
| Testing | Ordinary repeatable tests | Stress, concurrency, or controlled timing tests |

# 🗁 Defensive Debugging Techniques

Defensive debugging improves the ability to detect problems early and understand failures.

### 🖆 Input Validation

Validate external input before processing it.

```typescript
interface CreateUserInput {
  name: string;
  email: string;
}

function validateUser(input: CreateUserInput): void {
  if (!input.name.trim()) {
    throw new Error("Name is required");
  }

  if (!input.email.includes("@")) {
    throw new Error("Invalid email address");
  }
}
```

### 🖆 Assertions

Assertions verify assumptions during development and testing.

```typescript
function calculatePercentage(
  value: number,
  total: number
): number {
  if (total <= 0) {
    throw new Error("Total must be greater than zero");
  }

  return (value / total) * 100;
}
```

Assertions and runtime validation serve different purposes. Never rely exclusively on development-only assertions to validate untrusted production input.

### 🖆 Explicit Error Handling

Use meaningful errors that communicate what failed.

```typescript
async function findUser(userId: string) {
  try {
    return await database.users.findById(userId);
  } catch (error) {
    throw new Error(
      `Unable to retrieve user ${userId}`,
      { cause: error }
    );
  }
}
```

Avoid exposing sensitive internal information to external clients.

### 🖆 Avoid Silent Failures

Poor error handling:

```typescript
try {
  await saveOrder();
} catch {
  // Ignore the failure.
}
```

Improved handling:

```typescript
try {
  await saveOrder();
} catch (error) {
  logger.error("Order persistence failed", { error });

  throw error;
}
```

Errors should be handled intentionally, logged appropriately, or propagated to a suitable boundary.

# 🗁 Common Debugging Mistakes

### 🖆 Random Code Changes

Changing code without a hypothesis can introduce additional defects.

Investigate first, then make controlled changes.

### 🖆 Fixing Symptoms Instead of Causes

Returning a default value may hide an underlying database or validation problem.

Find the reason the expected value is missing.

### 🖆 Ignoring Edge Cases

Test:

* Empty input.
* Null and undefined values.
* Boundary values.
* Large datasets.
* Invalid data.
* Concurrent operations.
* External service failures.

### 🖆 Overusing Console Statements

Temporary logging can help, but excessive logging creates noise and may expose sensitive data.

Use structured logging and appropriate debugging tools.

### 🖆 Debugging Without Understanding the Architecture

A problem may originate in another service or dependency.

Understand data flow and component responsibilities before modifying code.

### 🖆 Declaring Success Without Verification

A defect is not resolved merely because the application starts successfully.

Verify the original failure scenario and run relevant regression tests.

# 🗁 Practical Exercise

### 🖆 Exercise: Debug an Inventory Calculation

Consider this implementation:

```typescript
interface InventoryItem {
  name: string;
  quantity: number;
  reserved: number;
}

function getAvailableStock(item: InventoryItem): number {
  return item.quantity + item.reserved;
}

const item = {
  name: "Keyboard",
  quantity: 100,
  reserved: 20
};

console.log(getAvailableStock(item));
```

The expected available stock is 80, but the function returns 120.

### 🖆 Investigation Tasks

1. Reproduce the incorrect result.
2. Identify the expected behavior.
3. Inspect the input values.
4. Identify the incorrect operation.
5. Implement the correction.
6. Add tests for normal and boundary conditions.
7. Verify that the corrected function behaves as expected.

### 🖆 Corrected Implementation

```typescript
function getAvailableStock(item: InventoryItem): number {
  return item.quantity - item.reserved;
}
```

### 🖆 Suggested Tests

```typescript
describe("getAvailableStock", () => {
  it("subtracts reserved stock", () => {
    expect(
      getAvailableStock({
        name: "Keyboard",
        quantity: 100,
        reserved: 20
      })
    ).toBe(80);
  });

  it("returns zero when all stock is reserved", () => {
    expect(
      getAvailableStock({
        name: "Mouse",
        quantity: 20,
        reserved: 20
      })
    ).toBe(0);
  });

  it("returns the full quantity when nothing is reserved", () => {
    expect(
      getAvailableStock({
        name: "Monitor",
        quantity: 15,
        reserved: 0
      })
    ).toBe(15);
  });
});
```

Consider an additional validation rule: reserved stock must never exceed total inventory. Implement that rule and add an appropriate test.

# 🗁 Knowledge Check

### 🖆 Questions

1. What are debugging fundamentals?
2. What is the difference between a syntax error and a logical error?
3. Why is program state important during debugging?
4. What is a minimal reproduction?
5. How does problem isolation reduce debugging complexity?
6. What is hypothesis-driven debugging?
7. What is root-cause analysis?
8. Explain the Five Whys technique.
9. What is the difference between deterministic and nondeterministic bugs?
10. Why can concurrency defects be difficult to reproduce?
11. What is defensive debugging?
12. Why should regression tests be added after fixing a defect?

### 🖆 Answers

1. The essential concepts and techniques used to systematically investigate software defects.
2. A syntax error violates language grammar; a logical error produces incorrect behavior despite successful execution.
3. It reveals the values and conditions that influence program execution.
4. A small, isolated example that reproduces the original defect.
5. It narrows the investigation to the component or operation where the defect originates.
6. Developing possible explanations and testing them through controlled experiments.
7. A structured investigation to identify the underlying cause of a problem.
8. Repeatedly asking why a problem occurred to uncover deeper contributing causes.
9. Deterministic bugs produce repeatable results under the same conditions; nondeterministic bugs may vary due to timing, state, or environmental factors.
10. Their behavior may depend on execution timing, scheduling, or shared state.
11. Designing code and debugging practices to detect invalid states and failures early.
12. They provide repeatable verification and help prevent the same defect from returning.

# 🗁 Key Takeaways

* Debugging begins with understanding expected and actual behavior.
* Software defects can originate from syntax, types, logic, integration, concurrency, or configuration.
* Program state is essential for understanding execution.
* Reproducible and minimal examples simplify investigations.
* Problem isolation narrows the search for a defect.
* Hypothesis-driven debugging replaces random experimentation with evidence.
* Root-cause analysis addresses underlying problems.
* Nondeterministic defects require attention to timing and shared state.
* Defensive techniques improve error detection and diagnosis.
* Regression tests protect software from recurring defects.

Strong debugging fundamentals turn difficult software problems into structured investigations. The better you understand program behavior, state, and dependencies, the more efficiently you can identify and correct defects.

# Testing Fundamentals

Testing fundamentals establish the concepts, terminology, techniques, and practices required to design and execute effective software tests.

A strong understanding of testing fundamentals helps developers write reliable code, detect defects early, validate requirements, and maintain software quality throughout the development lifecycle.

Testing is not simply executing code and checking whether it crashes. It is a structured activity that evaluates expected behavior under normal, abnormal, and boundary conditions.

### 🖆 Learning Objectives

By the end of this document, you should be able to:

* Explain the fundamental concepts of software testing.
* Understand test cases, scenarios, suites, and assertions.
* Identify equivalence partitions and boundary values.
* Apply positive and negative testing.
* Understand test coverage and test oracles.
* Design effective test cases.
* Distinguish test failures from software defects.
* Organize test execution and reporting.

# 🗁 Testing Fundamentals

Software testing evaluates an application or component to determine whether its actual behavior matches its expected behavior.

A test generally involves:

1. Defining the behavior to verify.
2. Preparing the required test environment.
3. Providing input or establishing a system state.
4. Executing an operation.
5. Observing the actual result.
6. Comparing the result with the expected result.
7. Recording the outcome.

### 🖆 Basic Testing Flow

```mermaid
flowchart TD
    A[Define Requirement] --> B[Design Test Case]
    B --> C[Prepare Test Data]
    C --> D[Execute Test]
    D --> E[Observe Actual Result]
    E --> F[Compare with Expected Result]
    F --> G{Results Match?}
    G -->|Yes| H[Pass]
    G -->|No| I[Fail]
    I --> J[Investigate Defect]
    J --> K[Fix and Retest]
```

### 🖆 Expected and Actual Results

Consider a function that calculates the total price of products.

```javascript
function calculateTotal(price, quantity) {
  return price * quantity;
}
```

Test input:

```javascript
const price = 100;
const quantity = 3;
```

Expected result:

```text
300
```

Actual result:

```text
300
```

The test passes because the actual result matches the expected result.

# 🗁 Core Testing Terminology

### 🖆 Test Case

A test case defines a specific condition and the steps required to verify it.

A well-designed test case contains:

* Test case ID.
* Test objective.
* Preconditions.
* Input data.
* Execution steps.
* Expected result.
* Actual result.
* Execution status.

Example:

```text
Test Case ID: TC-LOGIN-001

Title:
Verify login with valid credentials.

Preconditions:
- User account exists.
- Account is active.

Test Data:
- Email: user@example.com
- Password: ValidPassword123

Steps:
1. Open the login page.
2. Enter the email address.
3. Enter the password.
4. Submit the form.

Expected Result:
- Login succeeds.
- User session is established.
- Dashboard is displayed.

Status:
Not Executed
```

### 🖆 Test Scenario

A test scenario describes a high-level situation or functionality that requires verification.

Example:

```text
Scenario:
Verify the user authentication workflow.
```

This scenario can contain multiple test cases for successful login, invalid credentials, locked accounts, and session expiration.

### 🖆 Test Suite

A test suite groups related test cases.

Example:

```text
Authentication Test Suite
├── Valid Login
├── Invalid Password
├── Unknown User
├── Locked Account
├── Password Reset
└── Session Expiration
```

### 🖆 Test Script

A test script contains instructions or executable code that performs a test.

Example:

```javascript
import assert from "node:assert/strict";

function calculateTotal(price, quantity) {
  return price * quantity;
}

assert.equal(calculateTotal(100, 3), 300);
```

### 🖆 Test Data

Test data is the information used to execute a test.

Examples:

* Valid user credentials.
* Invalid email addresses.
* Product records.
* Empty strings.
* Negative numbers.
* Large numeric values.
* Expired tokens.

### 🖆 Test Environment

A test environment provides the infrastructure and configuration needed for test execution.

It may include:

* Application build.
* Operating system.
* Runtime.
* Database.
* Network.
* Environment variables.
* External service dependencies.
* Test accounts.

### 🖆 Test Result

A test result describes the outcome of executing a test.

Common statuses include:

| Status | Meaning |
|---|---|
| Passed | Actual behavior matches expected behavior |
| Failed | Actual behavior differs from expected behavior |
| Blocked | Test cannot proceed because of a dependency or prerequisite |
| Skipped | Test was intentionally not executed |
| Not Executed | Test has not been run |
| Inconclusive | Available evidence is insufficient to determine the outcome |

### 🖆 Defect, Error, and Failure

These terms describe related but different concepts.

**Error:** A human mistake, such as misunderstanding a requirement or writing incorrect logic.

**Defect:** A flaw in a software artifact that can cause incorrect behavior.

**Failure:** An observable deviation from expected system behavior during execution.

Example:

```javascript
function calculateDiscount(price, percentage) {
  return price + (price * percentage) / 100;
}
```

The developer mistakenly uses addition instead of subtraction.

* The developer's mistake is an error.
* The incorrect implementation is a defect.
* The returned price being higher than expected is a failure.

# 🗁 Test Case Design Techniques

Test case design techniques help select meaningful test inputs without attempting every possible combination.

### 🖆 Equivalence Partitioning

Equivalence partitioning divides input values into groups that are expected to behave similarly.

Consider an age field that accepts values from 18 through 60.

Possible partitions:

| Partition | Input range | Expected behavior |
|---|---|---|
| Invalid | Below 18 | Reject |
| Valid | 18–60 | Accept |
| Invalid | Above 60 | Reject |

Instead of testing every age, select representative values from each partition.

Example test inputs:

```text
17 → Invalid
25 → Valid
61 → Invalid
```

This technique reduces the number of test cases while maintaining useful input coverage.

### 🖆 Boundary Value Analysis

Boundary value analysis focuses on values at the edges of valid and invalid ranges.

For an age range of 18–60, test:

| Value | Expected behavior |
|---|---|
| 17 | Reject |
| 18 | Accept |
| 19 | Accept |
| 59 | Accept |
| 60 | Accept |
| 61 | Reject |

Boundary testing is important because defects frequently occur around comparison operators and range checks.

For example:

```javascript
function isEligible(age) {
  return age >= 18 && age <= 60;
}
```

An incorrect implementation might use:

```javascript
function isEligible(age) {
  return age > 18 && age < 60;
}
```

This incorrectly rejects both valid boundary values.

### 🖆 Decision Table Testing

Decision table testing verifies combinations of conditions and their corresponding outcomes.

Consider an application that allows a discount when a customer is a member and has a purchase above a threshold.

| Member | Purchase above threshold | Discount |
|---|---|---|
| Yes | Yes | Apply |
| Yes | No | Do not apply |
| No | Yes | Do not apply |
| No | No | Do not apply |

Decision tables are useful when multiple business conditions interact.

### 🖆 State Transition Testing

State transition testing verifies how an application moves between states.

Consider an account authentication system:

```mermaid
stateDiagram-v2
    [*] --> Active
    Active --> Locked: Too many failed attempts
    Locked --> Active: Unlock operation
    Active --> Disabled: Administrator disables account
    Disabled --> Active: Administrator enables account
```

Possible tests:

* Active account can authenticate.
* Locked account cannot authenticate.
* Disabled account cannot authenticate.
* Unlocking restores the permitted state.

### 🖆 Use Case Testing

Use case testing verifies complete user interactions.

Example: An e-commerce checkout workflow.

1. User opens the product page.
2. User adds a product to the cart.
3. User updates the quantity.
4. User enters shipping information.
5. User selects a payment method.
6. User confirms the order.
7. Application creates the order.

Test both successful and unsuccessful paths.

### 🖆 Pairwise Testing

Pairwise testing selects test combinations so that every pair of parameter values appears at least once.

Suppose an application supports:

* Browsers: Chrome, Firefox, Safari.
* Operating systems: Windows, Linux, macOS.
* User roles: Admin, Customer.

Testing every combination requires:

\[
3 \times 3 \times 2 = 18
\]

A pairwise test suite can cover all pairs with fewer test cases.

Pairwise testing reduces the test space, but it does not guarantee detection of defects that depend on three or more interacting parameters.

### 🖆 Decision Table vs State Transition

| Technique | Best suited for |
|---|---|
| Equivalence partitioning | Grouping similar input values |
| Boundary value analysis | Testing input limits |
| Decision tables | Combinations of business conditions |
| State transition testing | State-dependent behavior |
| Use case testing | Complete user workflows |
| Pairwise testing | Interactions between configuration parameters |

# 🗁 Positive and Negative Testing

Positive and negative testing evaluate different aspects of application behavior.

### 🖆 Positive Testing

Positive testing verifies that valid inputs and supported operations produce expected results.

Examples:

* Registering with a valid email.
* Logging in with correct credentials.
* Creating a valid order.
* Submitting a correctly formatted API request.
* Uploading a supported file.

### 🖆 Negative Testing

Negative testing verifies that the application handles invalid inputs and unsupported operations correctly.

Examples:

* Submitting an empty required field.
* Providing an invalid email.
* Sending an incorrect password.
* Requesting an unauthorized resource.
* Uploading an unsupported file type.
* Submitting an invalid quantity.

### 🖆 Example: Input Validation

```javascript
function validateQuantity(quantity) {
  if (!Number.isInteger(quantity)) {
    throw new Error("Quantity must be an integer");
  }

  if (quantity <= 0) {
    throw new Error("Quantity must be positive");
  }

  return true;
}
```

Positive test:

```javascript
console.log(validateQuantity(5));
```

Negative tests:

```javascript
validateQuantity(0);
validateQuantity(-5);
validateQuantity(2.5);
```

A useful test suite should verify both successful behavior and appropriate rejection of invalid inputs.

# 🗁 Test Oracles

A test oracle determines whether an observed result is correct.

Without a reliable expected result, it can be difficult to determine whether a test passed.

### 🖆 Common Test Oracles

**Specification-based oracle**

Uses documented requirements and acceptance criteria.

**Calculation-based oracle**

Uses mathematical calculations to determine expected results.

**Reference implementation**

Compares output against a trusted implementation.

**Metamorphic oracle**

Checks relationships between multiple executions when the exact expected result is difficult to calculate.

**Historical oracle**

Compares behavior against a previously verified version.

### 🖆 Example: Calculation-Based Oracle

```javascript
function calculateTax(amount, rate) {
  return amount * rate;
}

const actual = calculateTax(1000, 0.15);
const expected = 150;

console.assert(actual === expected);
```

The expected result is calculated independently from the implementation.

### 🖆 Metamorphic Testing Example

Suppose a sorting function should sort values in ascending order.

Even without knowing every expected output in advance, certain properties should hold:

* Output length equals input length.
* Every input element remains present.
* Output is ordered.
* Sorting an already sorted array produces the same result.

These properties can help validate complex operations.

# 🗁 Assertions and Test Verification

Assertions compare actual values with expected values.

They are essential to automated testing because they determine whether a test passes or fails.

### 🖆 Basic Assertions

Using Node.js:

```javascript
import assert from "node:assert/strict";

assert.equal(10 + 5, 15);
assert.equal("hello".toUpperCase(), "HELLO");

assert.deepEqual(
  { id: 1, name: "Alice" },
  { id: 1, name: "Alice" }
);
```

### 🖆 Common Assertion Types

| Assertion | Purpose |
|---|---|
| Equality | Compare values |
| Deep equality | Compare nested structures |
| Truthy | Verify a truthy value |
| Falsy | Verify a falsy value |
| Null | Verify null |
| Undefined | Verify undefined |
| Throws | Verify an expected exception |
| Rejects | Verify a rejected asynchronous operation |
| Resolves | Verify a fulfilled asynchronous operation |

### 🖆 Testing Exceptions

```javascript
import assert from "node:assert/strict";

function divide(a, b) {
  if (b === 0) {
    throw new Error("Division by zero");
  }

  return a / b;
}

assert.equal(divide(10, 2), 5);

assert.throws(
  () => divide(10, 0),
  /Division by zero/
);
```

### 🖆 Testing Asynchronous Operations

```javascript
import assert from "node:assert/strict";

async function getUser() {
  return {
    id: 1,
    name: "Alice"
  };
}

const user = await getUser();

assert.deepEqual(user, {
  id: 1,
  name: "Alice"
});
```

Always await asynchronous operations in tests so that failures are correctly reported.

# 🗁 Test Coverage Fundamentals

Test coverage measures how much of a selected software artifact is exercised or examined by testing.

Coverage is useful for identifying untested areas, but high coverage does not automatically mean high-quality tests.

### 🖆 Line Coverage

Line coverage measures the percentage of executable lines that are executed by tests.

\[
\text{Line Coverage} =
\frac{\text{Executed Lines}}{\text{Total Executable Lines}}
\times 100
\]

### 🖆 Statement Coverage

Statement coverage measures the percentage of executable statements executed by tests.

### 🖆 Branch Coverage

Branch coverage measures whether each decision outcome has been exercised.

Example:

```javascript
function isAdult(age) {
  if (age >= 18) {
    return true;
  }

  return false;
}
```

Tests:

```javascript
isAdult(25);
isAdult(15);
```

Both branches are exercised.

### 🖆 Function Coverage

Function coverage measures whether functions have been called during testing.

### 🖆 Condition Coverage

Condition coverage checks whether individual Boolean conditions have evaluated to both true and false.

### 🖆 Coverage Limitations

A test suite may execute every line while still failing to verify important results.

For example:

```javascript
function calculateTotal(price, quantity) {
  return price * quantity;
}

calculateTotal(100, 5);
```

The function executes, but no assertion verifies the returned result.

Coverage should therefore be combined with meaningful assertions, boundary testing, and risk analysis.

# 🗁 Test Independence and Isolation

Reliable tests should minimize unintended dependencies between test cases.

### 🖆 Independent Tests

An independent test should produce the same result regardless of the execution order of other tests.

Avoid tests that depend on:

* Shared mutable state.
* Execution order.
* Uncontrolled external services.
* Existing local database records.
* Previous test results.

### 🖆 Test Isolation

Isolation ensures that a test's setup and execution do not interfere with unrelated tests.

Example:

```javascript
function createCounter() {
  let count = 0;

  return {
    increment() {
      count += 1;
      return count;
    },

    getValue() {
      return count;
    }
  };
}

const counterA = createCounter();
const counterB = createCounter();

counterA.increment();

console.log(counterA.getValue()); // 1
console.log(counterB.getValue()); // 0
```

Each counter maintains independent state.

### 🖆 Repeatable Tests

A repeatable test produces consistent results under the same controlled conditions.

To improve repeatability:

* Control test data.
* Isolate dependencies.
* Avoid uncontrolled timing.
* Use deterministic inputs.
* Reset state between tests.
* Control external service behavior.

# 🗁 Test Execution and Reporting

Test execution should produce useful and understandable results.

### 🖆 Test Execution Process

1. Prepare the environment.
2. Load required test data.
3. Execute the test suite.
4. Collect actual results.
5. Compare expected and actual results.
6. Record failures.
7. Investigate defects.
8. Retest fixes.
9. Generate a report.

### 🖆 Example Test Report

| Test Case | Expected | Actual | Status |
|---|---|---|---|
| Valid login | Success | Success | Passed |
| Invalid password | Rejected | Rejected | Passed |
| Empty email | Validation error | Server error | Failed |
| Locked account | Access denied | Access denied | Passed |

The empty-email test reveals a mismatch between expected validation behavior and actual server behavior.

### 🖆 Defect Report

A useful defect report should contain:

* Defect ID.
* Summary.
* Environment.
* Preconditions.
* Reproduction steps.
* Expected result.
* Actual result.
* Severity.
* Priority.
* Supporting evidence.
* Related test case.

Example:

```text
Defect ID: BUG-104

Summary:
Empty email submission produces a server error.

Environment:
Development API, Node.js runtime.

Preconditions:
Login endpoint is available.

Steps:
1. Send a POST request to /api/login.
2. Provide an empty email field.
3. Submit the request.

Expected:
HTTP 400 with a validation error.

Actual:
HTTP 500 Internal Server Error.

Severity:
Medium

Evidence:
Request and response logs.
```

### 🖆 Severity and Priority

Severity describes the impact of a defect.

Priority describes how urgently the defect should be addressed.

For example, a defect may have high severity but lower immediate priority if it affects a rarely used feature with a workaround. Conversely, a minor visual defect on a critical launch page may receive high priority.

# 🗁 Practical Testing Example

Consider a function that calculates the final price after applying a discount.

### 🖆 Implementation

```javascript
function calculateDiscount(price, percentage) {
  if (price < 0) {
    throw new Error("Price cannot be negative");
  }

  if (percentage < 0 || percentage > 100) {
    throw new Error("Invalid discount percentage");
  }

  return price - (price * percentage) / 100;
}
```

### 🖆 Design Test Cases

| Input Price | Discount | Expected Result |
|---:|---:|---|
| 100 | 10 | 90 |
| 200 | 25 | 150 |
| 100 | 0 | 100 |
| 100 | 100 | 0 |
| 0 | 10 | 0 |
| -100 | 10 | Error |
| 100 | -5 | Error |
| 100 | 110 | Error |

### 🖆 Automated Tests

```javascript
import test from "node:test";
import assert from "node:assert/strict";

function calculateDiscount(price, percentage) {
  if (price < 0) {
    throw new Error("Price cannot be negative");
  }

  if (percentage < 0 || percentage > 100) {
    throw new Error("Invalid discount percentage");
  }

  return price - (price * percentage) / 100;
}

test("calculates a 10 percent discount", () => {
  assert.equal(calculateDiscount(100, 10), 90);
});

test("supports zero discount", () => {
  assert.equal(calculateDiscount(100, 0), 100);
});

test("supports a 100 percent discount", () => {
  assert.equal(calculateDiscount(100, 100), 0);
});

test("rejects negative prices", () => {
  assert.throws(
    () => calculateDiscount(-100, 10),
    /Price cannot be negative/
  );
});

test("rejects invalid discount percentages", () => {
  assert.throws(
    () => calculateDiscount(100, 110),
    /Invalid discount percentage/
  );
});
```

Run the tests:

```bash
node --test
```

This example demonstrates normal inputs, boundary values, invalid inputs, and exception handling.

# 🗁 Practical Exercises

### 🖆 Exercise: Design a Registration Test Suite

Create test cases for a registration form with:

* Name.
* Email.
* Password.
* Confirm password.

Include:

* Valid input.
* Empty values.
* Invalid email.
* Password mismatch.
* Weak password.
* Duplicate email.
* Minimum and maximum lengths.

Apply equivalence partitioning and boundary value analysis.

### 🖆 Exercise: Test a Banking Function

Create a function that transfers money between two accounts.

Requirements:

* Transfer amount must be positive.
* Source account must have sufficient balance.
* Both accounts must exist.
* Source and destination accounts must be different.
* Successful transfers update both balances.

Design positive, negative, boundary, and state-transition test cases.

### 🖆 Exercise: Test an API Endpoint

Create a user API endpoint.

Test:

* Valid requests.
* Missing required fields.
* Invalid data types.
* Unauthorized access.
* Resource not found.
* Unexpected server errors.

Record expected and actual HTTP status codes.

### 🖆 Exercise: Improve Test Coverage

Create a function with multiple conditions.

Tasks:

* Write tests for normal behavior.
* Identify untested branches.
* Add boundary cases.
* Add negative tests.
* Compare coverage before and after improvements.
* Verify that every test contains meaningful assertions.

# 🗁 Knowledge Check

### 🖆 Questions

1. What is a test case?
2. How does a test scenario differ from a test case?
3. What is a test suite?
4. What is test data?
5. What is the difference between a defect and a failure?
6. What is equivalence partitioning?
7. Why is boundary value analysis important?
8. When should decision table testing be used?
9. What is state transition testing?
10. What is the difference between positive and negative testing?
11. What is a test oracle?
12. What is branch coverage?
13. Does 100% line coverage guarantee defect-free software?
14. Why should automated tests be independent?
15. What information should a defect report contain?

### 🖆 Answers

1. A test case defines a condition, input, execution steps, and expected result.
2. A scenario describes a broader situation, while a test case verifies a specific condition within it.
3. A collection of related test cases.
4. Input information and records used during test execution.
5. A defect is a flaw in software; a failure is observable incorrect behavior during execution.
6. Dividing inputs into groups expected to behave similarly.
7. Many defects occur around the boundaries of valid input ranges.
8. When multiple conditions determine business outcomes.
9. Testing how a system moves between states.
10. Positive testing checks valid behavior; negative testing checks invalid or unsupported behavior.
11. A mechanism or reference used to determine whether a result is correct.
12. A measure of whether decision outcomes have been exercised.
13. No. Coverage does not guarantee meaningful assertions or complete requirement verification.
14. Independence reduces execution-order dependencies and makes results more reliable.
15. Reproduction steps, environment, expected and actual results, severity, priority, and evidence.

# 🗁 Key Takeaways

* Testing fundamentals provide the foundation for effective software quality assurance.
* A test case defines a specific condition and expected behavior.
* Equivalence partitioning reduces redundant input testing.
* Boundary value analysis focuses on input limits.
* Decision tables verify combinations of business conditions.
* State transition testing verifies state-dependent behavior.
* Positive and negative testing evaluate successful and invalid operations.
* Assertions compare actual results with expected results.
* Coverage helps identify untested code but does not prove correctness.
* Independent and repeatable tests improve reliability.
* Useful test reports make failures easier to investigate and resolve.

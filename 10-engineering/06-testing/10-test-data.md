# Test Data

**Test data** is the information used as input during software testing to verify application behavior under different conditions.

It can include:

* User accounts and profiles.
* Products, orders, and transactions.
* Database records.
* API requests and responses.
* Authentication tokens.
* Configuration values.
* Files and documents.
* Invalid, missing, or boundary values.

Good test data helps developers verify that software behaves correctly with realistic inputs, unexpected values, and exceptional conditions.

For example, an authentication system should be tested with valid credentials, incorrect passwords, missing fields, expired tokens, and locked accounts.

# 🗁 Why Test Data Matters

Test data directly affects the quality and reliability of a test suite.

**Behavior verification**

Different inputs help verify different application behaviors.

**Boundary testing**

Carefully selected values reveal problems at the limits of accepted input.

**Error handling**

Invalid data helps verify validation rules and error responses.

**Reproducibility**

Controlled data makes test failures easier to reproduce.

**Realistic scenarios**

Representative data helps uncover problems that artificial or overly simple inputs may hide.

# 🗁 Types of Test Data

Test data can be classified according to its purpose.

| Type | Description | Example |
|---|---|---|
| Valid data | Meets application requirements | Correct email and password |
| Invalid data | Violates validation rules | Malformed email |
| Boundary data | Tests input limits | Maximum allowed username length |
| Empty data | Tests missing values | Empty request body |
| Null data | Tests explicit absence | `null` user identifier |
| Duplicate data | Tests uniqueness rules | Existing email address |
| Large-volume data | Tests scale and performance | One million records |
| Special-character data | Tests encoding and validation | Unicode and punctuation |
| Malicious input | Tests security controls | SQL injection payload |
| Expired data | Tests time-dependent rules | Expired access token |

A comprehensive test suite uses different categories according to the application's requirements.

# 🗁 Valid Test Data

Valid test data satisfies the application's business rules and validation constraints.

Example:

```typescript
interface User {
  name: string;
  email: string;
  age: number;
}

const validUser: User = {
  name: "Alex",
  email: "alex@example.com",
  age: 25,
};
```

This data can be used to verify successful user registration.

# 🗁 Invalid Test Data

Invalid test data violates one or more application requirements.

Examples:

```typescript
const invalidUsers = [
  {
    name: "",
    email: "alex@example.com",
    age: 25,
  },
  {
    name: "Alex",
    email: "invalid-email",
    age: 25,
  },
  {
    name: "Alex",
    email: "alex@example.com",
    age: -5,
  },
];
```

These values can verify that the application rejects empty names, malformed email addresses, and invalid ages.

Invalid data should represent meaningful validation failures rather than arbitrary values with no relationship to application requirements.

# 🗁 Boundary Test Data

Boundary testing checks values at and around the limits of an input range.

Suppose a username must contain between 3 and 20 characters.

Important test values include:

| Input length | Expected result |
|---:|---|
| 0 | Invalid |
| 1 | Invalid |
| 2 | Invalid |
| 3 | Valid |
| 4 | Valid |
| 19 | Valid |
| 20 | Valid |
| 21 | Invalid |

Example:

```typescript
function isValidUsername(username: string): boolean {
  return username.length >= 3 &&
    username.length <= 20;
}

console.log(isValidUsername("ab")); // false
console.log(isValidUsername("abc")); // true
console.log(isValidUsername("abcdefghijklmnopqrst")); // true
console.log(isValidUsername("abcdefghijklmnopqrstu")); // false
```

Boundary tests are particularly valuable for:

* Numeric ranges.
* String lengths.
* Pagination limits.
* File sizes.
* Date ranges.
* Transaction limits.
* Array sizes.

# 🗁 Empty and Null Test Data

Empty and null values represent different conditions and should not automatically be treated as equivalent.

Consider:

```typescript
const testValues = [
  "",
  null,
  undefined,
  [],
  {},
];
```

These values have different meanings:

| Value | Meaning |
|---|---|
| `""` | Empty string |
| `null` | Explicit absence of a value |
| `undefined` | Value not assigned |
| `[]` | Empty array |
| `{}` | Empty object |

A validation system should define how each condition is handled.

Example:

```typescript
function validateEmail(email: string | null): boolean {
  if (email === null || email.trim() === "") {
    return false;
  }

  return /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email);
}
```

Test both explicit absence and empty strings instead of assuming they behave identically.

# 🗁 Duplicate Test Data

Duplicate data is useful for testing uniqueness constraints and conflict handling.

Examples:

* Registering an existing email address.
* Creating a product with an existing SKU.
* Submitting the same payment reference twice.
* Creating duplicate usernames.

Example:

```typescript
const users = [
  {
    id: "user-1",
    email: "alex@example.com",
  },
  {
    id: "user-2",
    email: "alex@example.com",
  },
];
```

A registration service should prevent duplicate email registration when email uniqueness is part of the business rules.

Database integration tests should also verify that the actual database constraint enforces the expected uniqueness behavior.

# 🗁 Large-Volume Test Data

Large-volume test data is used to evaluate application behavior with substantial amounts of information.

It is useful for:

* Database performance testing.
* Pagination testing.
* Search performance.
* Bulk processing.
* Memory consumption.
* Data import and export.
* Report generation.

Example:

```typescript
function generateUsers(count: number) {
  return Array.from(
    { length: count },
    (_, index) => ({
      id: `user-${index + 1}`,
      name: `User ${index + 1}`,
      email: `user${index + 1}@example.com`,
    })
  );
}

const users = generateUsers(10000);

console.log(users.length); // 10000
```

Generated data should have realistic distributions when testing performance. Ten thousand identical records may not expose the same problems as ten thousand records with varied values and relationships.

# 🗁 Special-Character Test Data

Applications frequently process Unicode, punctuation, whitespace, and special characters.

Examples:

```typescript
const specialValues = [
  "O'Reilly",
  "John-Doe",
  "Mary Jane",
  "বাংলাদেশ",
  "東京",
  "José",
  "user+test@example.com",
  "مرحبا",
  "😀",
];
```

These values help test:

* Unicode support.
* Character encoding.
* Input normalization.
* Database storage.
* Search and sorting.
* File exports.
* API serialization.

Do not assume every system handles all Unicode characters identically. Test the actual character and normalization requirements of the application.

# 🗁 Malicious and Security-Oriented Test Data

Security testing uses carefully selected inputs to verify that application boundaries reject or safely handle malicious content.

Examples include:

**SQL injection input**

```text
' OR '1'='1
```

**Cross-site scripting input**

```html
<script>alert("test")</script>
```

**Path traversal input**

```text
../../sensitive-file
```

**Unexpected JSON input**

```json
{
  "role": "admin",
  "isVerified": true
}
```

These examples help verify that an application:

* Uses parameterized database queries.
* Escapes or safely renders untrusted content.
* Restricts file access to authorized locations.
* Enforces authorization on the server.
* Validates unexpected fields.
* Rejects unauthorized privilege changes.

Security test data should be exercised in controlled test environments. A test must verify the actual security boundary, not merely confirm that a validation function returns an expected value.

# 🗁 Test Data Generation

Test data can be created manually, generated programmatically, imported from files, or produced by specialized libraries.

**Manual test data**

Developers explicitly define values.

```typescript
const user = {
  name: "Alex",
  email: "alex@example.com",
};
```

Advantages:

* Easy to understand.
* Predictable.
* Suitable for small test cases.

Disadvantages:

* Repetitive.
* Difficult to maintain for large datasets.

**Programmatically generated data**

Functions create data based on parameters.

```typescript
function createProduct(index: number) {
  return {
    id: `product-${index}`,
    name: `Product ${index}`,
    price: index * 100,
  };
}
```

Advantages:

* Repeatable.
* Scalable.
* Customizable.

Disadvantages:

* Poorly designed generators may produce unrealistic data.
* Random generation can make failures difficult to reproduce.

**Data-generation libraries**

Libraries such as Faker can generate realistic-looking names, addresses, dates, and other values.

Example:

```typescript
import { faker } from "@faker-js/faker";

const user = {
  name: faker.person.fullName(),
  email: faker.internet.email(),
};
```

For reproducible randomized tests, configure a fixed seed when supported:

```typescript
faker.seed(12345);
```

A fixed seed makes generated values repeatable for the same library version and generation sequence.

# 🗁 Test Data Builders

A test data builder provides a structured way to create complex objects with sensible defaults and customizable properties.

Example:

```typescript
interface Order {
  id: string;
  customerId: string;
  total: number;
  status: "pending" | "paid" | "cancelled";
}

class OrderBuilder {
  private order: Order = {
    id: "order-1",
    customerId: "user-1",
    total: 500,
    status: "pending",
  };

  withTotal(total: number): this {
    this.order.total = total;
    return this;
  }

  withStatus(status: Order["status"]): this {
    this.order.status = status;
    return this;
  }

  build(): Order {
    return { ...this.order };
  }
}
```

Usage:

```typescript
const order = new OrderBuilder()
  .withTotal(1500)
  .withStatus("paid")
  .build();
```

Builders are useful when test objects contain many fields and most tests need only a few custom values.

# 🗁 Test Data Management

Test data management covers how data is created, stored, shared, isolated, and cleaned up throughout the test lifecycle.

A good strategy should address:

**Data creation**

Determine whether data should be manually defined, generated, or loaded from fixtures.

**Data ownership**

Make it clear which test or setup process owns each record.

**Data isolation**

Prevent tests from modifying one another's records.

**Data cleanup**

Remove temporary records and restore the required environment.

**Data consistency**

Maintain valid relationships between related entities.

**Data privacy**

Avoid exposing real personal information or production credentials in test environments.

# 🗁 Test Data Isolation

Tests should not unexpectedly depend on records created by other tests.

Consider two tests:

* Test A creates a user.
* Test B assumes that user already exists.

If Test A fails or the tests run in a different order, Test B may fail unexpectedly.

A better approach is to let each test prepare its own required data.

```mermaid
flowchart TD
    A[Test Suite] --> B[Test A]
    A --> C[Test B]
    A --> D[Test C]

    B --> E[Fixture A]
    C --> F[Fixture B]
    D --> G[Fixture C]

    E --> H[Isolated State]
    F --> H
    G --> H
```

For database-backed tests, isolation can be achieved through:

* Separate databases.
* Separate schemas.
* Transactions with rollback.
* Unique test identifiers.
* Dedicated test records.
* Controlled database resets.

The appropriate strategy depends on the database, concurrency model, and test architecture.

# 🗁 Test Data and Environment Configuration

Different environments require different data policies.

| Environment | Typical data approach |
|---|---|
| Local development | Seed data and generated records |
| Unit testing | Small controlled inputs |
| Integration testing | Dedicated database records |
| Staging | Representative non-production data |
| Performance testing | Large generated datasets |
| Production | Real operational data with appropriate access controls |

Never assume that data suitable for local testing is automatically suitable for staging or production.

Production-like data should be appropriately anonymized or synthesized when used outside its original authorized environment.

# 🗁 Deterministic Test Data

Deterministic test data produces the same expected inputs and results across repeated executions under equivalent conditions.

For example:

```typescript
const testOrder = {
  id: "order-123",
  total: 1500,
  createdAt: "2026-01-01T00:00:00.000Z",
};
```

This is preferable to relying on an uncontrolled current timestamp when the exact date matters to the test.

To improve determinism:

* Use fixed dates when testing time-dependent logic.
* Use stable identifiers.
* Seed random generators.
* Control external dependency responses.
* Avoid relying on system locale or timezone defaults.
* Use explicit numeric and string values.
* Isolate mutable state.

# 🗁 Data-Driven Testing

Data-driven testing executes the same test logic against multiple input datasets.

This is useful for validating many combinations without duplicating test code.

Example:

```typescript
import test from "node:test";
import assert from "node:assert/strict";

function isValidAge(age: number): boolean {
  return Number.isInteger(age) &&
    age >= 18 &&
    age <= 120;
}

const cases = [
  { age: 17, expected: false },
  { age: 18, expected: true },
  { age: 25, expected: true },
  { age: 120, expected: true },
  { age: 121, expected: false },
  { age: -1, expected: false },
];

for (const { age, expected } of cases) {
  test(`validates age ${age}`, () => {
    assert.equal(isValidAge(age), expected);
  });
}
```

Each dataset exercises the same validation logic with a different input.

Data-driven tests are particularly useful for:

* Validation rules.
* Pricing calculations.
* Date calculations.
* Authorization rules.
* API request validation.
* Formatting and parsing.

# 🗁 Test Data Quality

The quality of test data matters as much as its quantity.

Good test data should be:

**Relevant**

It should represent meaningful application scenarios.

**Valid**

Records should satisfy required relationships and constraints unless invalid data is intentionally being tested.

**Diverse**

It should include normal, unusual, boundary, and exceptional cases.

**Reproducible**

Failures should be repeatable using the same inputs.

**Maintainable**

Data should be easy to understand and update when application requirements change.

**Safe**

It should not unnecessarily expose personal information, credentials, or confidential production records.

# 🗁 Common Mistakes

**Using only happy-path data**

Testing only successful inputs leaves important validation and error-handling paths untested.

**Depending on production data**

Production records can contain sensitive information and introduce unpredictable dependencies.

**Using uncontrolled randomness**

Random failures can be difficult to reproduce without recording the generated inputs and seed.

**Ignoring boundary values**

Many defects occur at minimum, maximum, empty, and transition values.

**Sharing mutable data between tests**

One test can change the data another test expects.

**Creating unrealistic records**

Invalid relationships or impossible values may cause tests to exercise behavior that does not occur in real applications.

**Ignoring cleanup**

Temporary records can accumulate and affect later test runs.

**Using excessive test data**

Large datasets are unnecessary for ordinary unit tests and can slow execution without improving coverage.

# 🗁 Best Practices

* Define test data according to explicit requirements.
* Cover valid, invalid, boundary, and exceptional inputs.
* Use fixture factories and builders for reusable data.
* Prefer deterministic values for repeatable tests.
* Use seeded randomness when randomized testing is required.
* Keep test records independent.
* Maintain valid relationships between related entities.
* Use realistic datasets for performance testing.
* Separate unit-test data from integration-test data.
* Clean up temporary records and resources.
* Use synthetic or appropriately anonymized data outside production.
* Keep test data easy to understand and maintain.

# 🗁 Practical Exercise

Create test data for a user registration and order management system.

**User registration data**

Include:

* Valid name and email.
* Empty name.
* Invalid email.
* Duplicate email.
* Minimum and maximum supported input lengths.
* Unicode characters.

**Order data**

Include:

* Pending order.
* Paid order.
* Cancelled order.
* Order with zero total, if permitted by the business rules.
* Order with a large total.
* Order referencing a missing customer.
* Order containing unavailable products.

**Implementation requirements**

* Create reusable user and order factories.
* Add a builder for complex order objects.
* Create a data-driven validation test.
* Use deterministic dates and identifiers.
* Ensure each test receives independent mutable data.
* Document the expected result for every scenario.

Suggested directory structure:

```text
tests/
├── data/
│   ├── users.ts
│   ├── products.ts
│   └── orders.ts
├── factories/
│   ├── user.factory.ts
│   ├── product.factory.ts
│   └── order.factory.ts
├── builders/
│   └── order.builder.ts
└── unit/
    ├── registration.test.ts
    └── order.test.ts
```

# 🗁 Knowledge Check

**What is test data?**

Information used as input to verify application behavior during testing.

**What is boundary test data?**

Values at and around the limits of an application's accepted input range.

**Why should random test data use a fixed seed when reproducibility matters?**

A fixed seed makes the generated sequence repeatable under equivalent generation conditions.

**What is a test data builder?**

A reusable construction pattern for creating complex test objects with defaults and customizable properties.

**Why should tests avoid depending on data created by other tests?**

Such dependencies create order-sensitive and unreliable test execution.

**What is data-driven testing?**

Executing the same test logic against multiple input datasets.

**Why should production data be handled carefully in test environments?**

It may contain personal or confidential information and should not be exposed unnecessarily.

# 🗁 Key Takeaways

* Test data determines the scenarios exercised by a test suite.
* Valid, invalid, boundary, duplicate, and security-oriented inputs cover different behaviors.
* Factories and builders simplify test data creation.
* Deterministic data improves reproducibility.
* Data-driven testing reduces repetitive test code.
* Isolation prevents tests from interfering with one another.
* Realistic datasets improve the value of integration and performance testing.
* Test data should be maintained, cleaned up, and handled safely.

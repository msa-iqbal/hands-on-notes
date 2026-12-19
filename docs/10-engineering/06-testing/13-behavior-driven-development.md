# Behavior-Driven Development

Behavior-Driven Development (BDD) is a software development approach that focuses on defining and verifying software behavior through examples that are understandable to developers, testers, product owners, and other stakeholders.

BDD builds on ideas from Test-Driven Development (TDD), but places greater emphasis on collaboration, shared understanding, and business-readable specifications.

Instead of describing only what a function should return, BDD describes how a system should behave in a particular situation.

For example:

**Requirement:** Customers with an order total of at least 100 receive free shipping.

BDD expresses this requirement as:

* Given a customer has an order worth 150.
* When the customer requests standard shipping.
* Then the shipping cost should be zero.

This scenario communicates business behavior without requiring stakeholders to understand implementation details.

# 🗁 Why BDD Matters

BDD helps teams:

* Translate business requirements into concrete examples.
* Reduce misunderstandings between technical and non-technical stakeholders.
* Define expected behavior before implementation.
* Create executable specifications.
* Improve acceptance testing.
* Identify missing requirements and edge cases.
* Keep business expectations aligned with software behavior.

BDD is particularly useful in projects where requirements involve multiple stakeholders, complex workflows, or important business rules.

# 🗁 BDD Fundamentals

### 🖆 Behavior

Behavior describes how a system responds to an action or event under specific conditions.

Examples:

* A registered user can log in with valid credentials.
* An expired token cannot access a protected resource.
* A customer receives free shipping when the order reaches the required threshold.
* An administrator can deactivate an account.

### 🖆 Specification by Example

Specification by Example is the practice of describing requirements through concrete examples.

Rather than relying on vague statements such as:

> The system should calculate shipping correctly.

A team defines specific examples:

| Order Total | Customer Type | Expected Shipping |
|---:|---|---:|
| 50 | Standard | 10 |
| 99 | Standard | 10 |
| 100 | Standard | 0 |
| 150 | Standard | 0 |
| 50 | Premium | 0 |

These examples make the expected behavior explicit and testable.

### 🖆 Collaboration

BDD encourages collaboration among three perspectives:

* Business: Explains the desired business outcome.
* Development: Determines how the system can implement the behavior.
* Testing: Identifies scenarios, boundaries, and failure conditions.

The goal is to establish a shared understanding before implementation.

# 🗁 Given-When-Then Format

Given-When-Then is a common format for writing BDD scenarios.

### 🖆 Given

Describes the initial context or preconditions.

Example:

```gherkin
Given a customer has an order worth 150
```

### 🖆 When

Describes the action or event being performed.

Example:

```gherkin
When the customer calculates standard shipping
```

### 🖆 Then

Describes the expected observable result.

Example:

```gherkin
Then the shipping cost should be 0
```

### 🖆 Complete Scenario

```gherkin
Feature: Shipping cost calculation

  Scenario: Free shipping for qualifying orders
    Given a customer has an order worth 150
    When the customer calculates standard shipping
    Then the shipping cost should be 0
```

The scenario communicates the business rule independently of its implementation.

# 🗁 BDD Workflow

```mermaid
flowchart TD
    A["Discuss business requirement"] --> B["Identify expected behavior"]
    B --> C["Create concrete examples"]
    C --> D["Write Given-When-Then scenarios"]
    D --> E["Review scenarios with stakeholders"]
    E --> F["Automate executable scenarios"]
    F --> G["Implement application behavior"]
    G --> H["Run scenarios"]
    H --> I{"Expected behavior achieved?"}
    I -->|No| G
    I -->|Yes| J["Review and maintain specifications"]
```

### 🖆 Step-by-Step Process

1. Discuss a business requirement with relevant stakeholders.
2. Identify the behavior the system must provide.
3. Explore normal, boundary, and exceptional cases.
4. Express the examples using Given-When-Then.
5. Review the scenarios with business and technical participants.
6. Automate scenarios where appropriate.
7. Implement the required functionality.
8. Execute the scenarios and verify the results.
9. Update the specifications when requirements change.

# 🗁 Features and Scenarios

BDD specifications are commonly organized into features and scenarios.

### 🖆 Feature

A feature describes a capability of the system.

Example:

```gherkin
Feature: User authentication

  As a registered user
  I want to log in
  So that I can access my account
```

This describes the business purpose of the capability.

### 🖆 Scenario

A scenario describes one specific behavior within a feature.

```gherkin
Feature: User authentication

  Scenario: Successful login
    Given a registered user exists
    And the user has a valid password
    When the user submits valid credentials
    Then the user should be authenticated
```

### 🖆 Scenario Outline

A Scenario Outline allows the same behavior to be tested with multiple sets of data.

```gherkin
Feature: User authentication

  Scenario Outline: Login with invalid credentials
    Given a registered user exists
    When the user submits a password "<password>"
    Then authentication should fail

    Examples:
      | password |
      | wrong123 |
      | invalid  |
      | expired  |
```

Each row represents a separate scenario execution.

### 🖆 Background

A Background section defines common setup steps shared by scenarios within a feature.

```gherkin
Feature: Account management

  Background:
    Given the user is authenticated

  Scenario: View account details
    When the user requests account details
    Then the account information should be displayed

  Scenario: Update account details
    When the user updates their display name
    Then the new display name should be saved
```

Use Background for concise shared context. Avoid hiding important scenario-specific setup inside a large collection of background steps.

# 🗁 Writing Effective BDD Scenarios

Good scenarios focus on meaningful business behavior.

### 🖆 Describe Outcomes, Not Implementation

Prefer:

```gherkin
Then the order should be marked as paid
```

Avoid:

```gherkin
Then the paymentService.updateStatus() method should be called
```

The first describes observable behavior. The second describes an implementation detail.

### 🖆 Keep Scenarios Focused

A scenario should normally verify one primary behavior.

Avoid combining account creation, authentication, payment, and order fulfillment into one enormous scenario.

### 🖆 Use Business Language

Use terminology that stakeholders understand.

For example:

* Order
* Customer
* Payment
* Subscription
* Delivery
* Account

Avoid unnecessary references to internal classes, database tables, and private methods.

### 🖆 Include Boundary Conditions

For a minimum purchase requirement of 100, test:

* Below the threshold: 99.
* At the threshold: 100.
* Above the threshold: 101.

Boundary examples often expose defects that ordinary examples miss.

### 🖆 Make Scenarios Independent

Each scenario should establish its own required state and should not depend on another scenario having executed first.

This makes tests easier to run individually, in parallel, and repeatedly.

# 🗁 BDD Example: Shopping Cart

Consider an online store with these requirements:

* Customers can add products to their cart.
* The cart total reflects product prices and quantities.
* Orders worth at least 100 receive free shipping.
* Empty carts cannot be checked out.

### 🖆 Define the Feature

```gherkin
Feature: Shopping cart

  Scenario: Add a product to the cart
    Given the customer has an empty cart
    When the customer adds a product priced at 50
    Then the cart should contain 1 item
    And the cart total should be 50

  Scenario: Calculate free shipping
    Given the customer has products worth 120
    When the customer calculates shipping
    Then the shipping cost should be 0

  Scenario: Reject checkout for an empty cart
    Given the customer has an empty cart
    When the customer attempts checkout
    Then checkout should be rejected
```

### 🖆 Implement the Domain Logic

A small TypeScript implementation can support these behaviors.

```typescript
export class ShoppingCart {
  private items: number[] = [];

  addProduct(price: number): void {
    if (!Number.isFinite(price) || price < 0) {
      throw new Error("Invalid product price");
    }

    this.items.push(price);
  }

  get itemCount(): number {
    return this.items.length;
  }

  get total(): number {
    return this.items.reduce((sum, price) => sum + price, 0);
  }

  calculateShipping(): number {
    return this.total >= 100 ? 0 : 10;
  }

  checkout(): void {
    if (this.items.length === 0) {
      throw new Error("Cannot checkout an empty cart");
    }
  }
}
```

### 🖆 Verify the Behavior with Tests

Using Vitest:

```typescript
import { describe, expect, it } from "vitest";
import { ShoppingCart } from "./shopping-cart";

describe("ShoppingCart", () => {
  it("adds products and calculates the total", () => {
    const cart = new ShoppingCart();

    cart.addProduct(50);

    expect(cart.itemCount).toBe(1);
    expect(cart.total).toBe(50);
  });

  it("provides free shipping for qualifying orders", () => {
    const cart = new ShoppingCart();

    cart.addProduct(120);

    expect(cart.calculateShipping()).toBe(0);
  });

  it("rejects checkout when the cart is empty", () => {
    const cart = new ShoppingCart();

    expect(() => cart.checkout())
      .toThrow("Cannot checkout an empty cart");
  });
});
```

These automated tests verify the same essential behaviors expressed in the Gherkin scenarios.

The example uses direct unit tests to keep the implementation simple. A complete BDD project can connect Gherkin scenarios to executable step definitions using a BDD framework.

# 🗁 BDD Tools and Frameworks

BDD tools help teams write, execute, and maintain executable specifications.

### 🖆 Cucumber

Cucumber is a widely used BDD tool that supports Gherkin specifications.

It connects human-readable scenarios to executable step definitions.

Common language integrations include:

* Cucumber-JS for JavaScript and TypeScript ecosystems.
* Cucumber-JVM for Java and JVM ecosystems.
* Cucumber for Ruby.

Official documentation: <https://cucumber.io/docs/>

### 🖆 Playwright

Playwright is an end-to-end testing framework.

It is not itself a Gherkin-based BDD framework, but it can be used to implement browser-level acceptance scenarios and can be integrated with BDD tooling.

Common capabilities include:

* Browser automation.
* User interaction testing.
* Assertions.
* Network interception.
* Cross-browser testing.

Official documentation: <https://playwright.dev/docs/intro>

### 🖆 SpecFlow

SpecFlow was a popular Gherkin-based BDD framework for .NET. Its project reached end of life in 2025, so new .NET projects should evaluate actively maintained alternatives, including Reqnroll.

### 🖆 Reqnroll

Reqnroll is an open-source BDD framework for .NET projects that supports Gherkin and executable scenarios.

Official documentation: <https://reqnroll.net/>

### 🖆 Jest and Vitest

Jest and Vitest are JavaScript and TypeScript testing frameworks.

They do not provide Gherkin-based BDD by default, but they can support behavior-oriented tests through descriptive test names and explicit examples.

Official documentation:

* <https://jestjs.io/docs/getting-started>
* <https://vitest.dev/guide/>

# 🗁 BDD Step Definitions

In a Gherkin-based framework, step definitions connect scenario statements to executable code.

Example feature:

```gherkin
Feature: Discount calculation

  Scenario: Apply a percentage discount
    Given an item costs 100
    When a discount of 20 percent is applied
    Then the final price should be 80
```

Example Cucumber-JS step definitions:

```typescript
import { Given, When, Then } from "@cucumber/cucumber";
import { strict as assert } from "node:assert";

let price: number;
let discount: number;
let finalPrice: number;

Given("an item costs {int}", (amount: number) => {
  price = amount;
});

When("a discount of {int} percent is applied", (percentage: number) => {
  discount = percentage;
  finalPrice = price - (price * discount) / 100;
});

Then("the final price should be {int}", (expected: number) => {
  assert.equal(finalPrice, expected);
});
```

### 🖆 Step Definition Responsibilities

A step definition should:

* Interpret a Gherkin step.
* Interact with the application or test fixture.
* Capture relevant state.
* Verify the expected behavior where appropriate.
* Avoid duplicating business logic inside the test.

The production application should remain responsible for the actual business rules.

### 🖆 Reusing Step Definitions

Common steps can be reused across scenarios.

However, overly generic step definitions can become difficult to understand. Prefer clear steps that express meaningful behavior rather than building an elaborate framework of generic test commands.

# 🗁 BDD and TDD Comparison

BDD and TDD are related but serve different purposes.

| Aspect | TDD | BDD |
|---|---|---|
| Primary focus | Implementation correctness and design | Shared understanding of expected behavior |
| Typical language | Programming language | Business-readable examples |
| Main participants | Developers | Business, developers, testers |
| Common format | Arrange-Act-Assert | Given-When-Then |
| Typical scope | Unit and component behavior | Acceptance and business behavior |
| Main benefit | Fast feedback and design improvement | Clearer requirements and collaboration |

### 🖆 How They Work Together

TDD and BDD are complementary.

A team can use BDD to define acceptance criteria and TDD to implement the detailed domain logic.

```mermaid
flowchart TD
    A["Business requirement"] --> B["BDD: Define examples"]
    B --> C["Acceptance scenarios"]
    C --> D["TDD: Write unit tests"]
    D --> E["Implement domain logic"]
    E --> F["Refactor"]
    F --> G["Run unit and integration tests"]
    G --> H["Run BDD acceptance scenarios"]
    H --> I["Verify business behavior"]
```

BDD helps answer:

> Are we building the behavior stakeholders expect?

TDD helps answer:

> Are we implementing the behavior correctly at the code level?

# 🗁 BDD Best Practices

* Collaborate with stakeholders before finalizing scenarios.
* Use concrete examples instead of vague requirements.
* Write scenarios in business language.
* Keep scenarios concise and focused.
* Describe observable outcomes rather than internal implementation.
* Cover normal, exceptional, and boundary behavior.
* Keep scenarios independent and deterministic.
* Reuse step definitions carefully.
* Avoid duplicating business rules in step-definition code.
* Automate scenarios that provide meaningful acceptance coverage.
* Keep execution feedback fast enough for regular development.
* Review and update scenarios as requirements change.
* Use unit and integration tests alongside acceptance tests.

# 🗁 Common BDD Mistakes

| Mistake | Problem | Better Approach |
|---|---|---|
| Writing scenarios without stakeholder input | Requirements may be misunderstood | Collaborate on examples |
| Using technical implementation language | Business users cannot easily understand scenarios | Describe observable outcomes |
| Creating enormous scenarios | Difficult to diagnose failures | Split by behavior |
| Duplicating business logic in steps | Tests can repeat the same defects | Call the actual application behavior |
| Overusing scenario outlines | Important cases become hidden in large tables | Keep examples readable |
| Sharing mutable state between scenarios | Tests become order-dependent | Isolate scenario state |
| Automating every minor detail with Gherkin | Creates unnecessary maintenance | Use lower-level tests when appropriate |
| Treating Gherkin as documentation only | Specifications can become outdated | Automate important scenarios |
| Using vague assertions | Tests provide weak confidence | Assert specific business outcomes |

# 🗁 Practical Exercise

Build a BDD specification for a user registration system.

### 🖆 Requirements

The registration system should:

* Accept a valid email address.
* Require a password of at least eight characters.
* Reject an already registered email address.
* Create an account when all conditions are satisfied.
* Prevent registration when required fields are missing.

### 🖆 Write the Scenarios

Start with these examples:

```gherkin
Feature: User registration

  Scenario: Successful registration
    Given an email address that is not registered
    And a password containing at least 8 characters
    When the user submits the registration form
    Then an account should be created

  Scenario: Reject an existing email address
    Given an email address that is already registered
    When the user submits the registration form
    Then registration should be rejected

  Scenario: Reject a short password
    Given an email address that is not registered
    And a password containing fewer than 8 characters
    When the user submits the registration form
    Then registration should be rejected
```

### 🖆 Additional Scenarios

Create scenarios for:

* Invalid email formats.
* Missing email addresses.
* Missing passwords.
* Passwords exactly eight characters long.
* Duplicate registration requests.
* Case-insensitive email uniqueness.

### 🖆 Implementation Tasks

1. Review the scenarios with a hypothetical product owner.
2. Identify the acceptance criteria.
3. Create executable step definitions.
4. Implement the registration service.
5. Write unit tests for individual validation rules.
6. Run the BDD scenarios.
7. Add regression tests for discovered defects.

# 🗁 Knowledge Check

### 🖆 Questions

1. What is Behavior-Driven Development?
2. What is the purpose of Given-When-Then?
3. What is Specification by Example?
4. What is the difference between a feature and a scenario?
5. What is a Scenario Outline?
6. What is the purpose of Background in Gherkin?
7. Why should BDD scenarios describe observable behavior?
8. What is a step definition?
9. How do BDD and TDD complement each other?
10. Why should scenarios be independent?

### 🖆 Answers

1. BDD is a development approach that defines and verifies software behavior through shared examples.
2. It describes the initial context, action, and expected outcome.
3. It expresses requirements using concrete examples.
4. A feature describes a system capability; a scenario describes one behavior within that capability.
5. It executes the same scenario structure with multiple sets of example data.
6. It defines common setup steps for scenarios in a feature.
7. Observable behavior keeps scenarios independent of internal implementation details.
8. A step definition maps a Gherkin statement to executable test code.
9. BDD defines expected business behavior, while TDD helps implement and verify detailed code behavior.
10. Independent scenarios are easier to execute, debug, and run in parallel.

# 🗁 Key Takeaways

* BDD focuses on shared understanding of expected software behavior.
* Given-When-Then expresses context, action, and outcome.
* Specification by Example makes requirements concrete and testable.
* Features organize related business capabilities.
* Scenarios describe specific behaviors.
* Scenario Outlines support multiple data-driven examples.
* Step definitions connect Gherkin specifications to executable code.
* Cucumber is a common Gherkin-based BDD framework.
* BDD and TDD complement each other.
* Good BDD scenarios are concise, independent, business-readable, and focused on observable outcomes.

# Remove Duplication

Removing duplication is a refactoring technique that eliminates repeated code by extracting shared logic into reusable functions, modules, classes, or abstractions.

Duplicated code increases maintenance costs because the same logic may exist in multiple locations. When a requirement changes, developers must identify and update every relevant copy.

The goal is to establish a clear, maintainable implementation of shared behavior without introducing unnecessary abstractions.

### 🖆 Learning Objectives

By the end of this document, you will understand how to:

* Identify duplicated code and repeated business logic.
* Understand the risks of code duplication.
* Apply the DRY principle.
* Extract reusable functions and modules.
* Consolidate duplicated conditional logic.
* Recognize when similar code should remain separate.
* Avoid over-abstraction.
* Safely remove duplication through incremental refactoring.

# 🗁 Understanding Code Duplication

Code duplication occurs when the same or substantially similar implementation appears in multiple places.

Consider:

```typescript
function calculateAdminDiscount(price: number): number {
  return price * 0.1;
}

function calculateCustomerDiscount(price: number): number {
  return price * 0.1;
}

function calculateMemberDiscount(price: number): number {
  return price * 0.1;
}
```

All three functions perform the same calculation.

If the discount rate changes, developers must update multiple implementations.

A shared function removes this duplication:

```typescript
function calculateDiscount(price: number): number {
  return price * 0.1;
}
```

Usage:

```typescript
const adminDiscount = calculateDiscount(1000);
const customerDiscount = calculateDiscount(2000);
const memberDiscount = calculateDiscount(3000);
```

The shared implementation provides one place to maintain the calculation.

### 🖆 Common Types of Duplication

**Exact duplication**

The same implementation is copied into multiple locations.

**Structural duplication**

Different code contains the same general structure but uses different values.

**Logical duplication**

Different implementations express the same business rule.

**Data duplication**

The same configuration, constants, or mapping values are repeated.

**Documentation duplication**

The same instructions or explanations are maintained in multiple documents.

# 🗁 The DRY Principle

DRY stands for Don't Repeat Yourself.

The principle encourages developers to maintain one authoritative representation of each piece of knowledge within a system.

For example, if a tax calculation rule is repeated in multiple services, changing the tax policy may require updating several locations.

A shared implementation reduces this maintenance burden.

### 🖆 Before Applying DRY

```typescript
function calculateInvoiceTax(amount: number): number {
  return amount * 0.15;
}

function calculateProductTax(amount: number): number {
  return amount * 0.15;
}

function calculateServiceTax(amount: number): number {
  return amount * 0.15;
}
```

### 🖆 After Applying DRY

```typescript
const TAX_RATE = 0.15;

function calculateTax(amount: number): number {
  return amount * TAX_RATE;
}

function calculateInvoiceTax(amount: number): number {
  return calculateTax(amount);
}

function calculateProductTax(amount: number): number {
  return calculateTax(amount);
}

function calculateServiceTax(amount: number): number {
  return calculateTax(amount);
}
```

If the domain rules are genuinely identical, the wrappers may also be unnecessary:

```typescript
const TAX_RATE = 0.15;

function calculateTax(amount: number): number {
  return amount * TAX_RATE;
}
```

### 🖆 DRY Does Not Mean Eliminating Every Similar Line

Two implementations may look similar while representing different business concepts.

For example, product tax and service tax may currently use the same rate but be governed by different regulations.

Forcing them into one shared implementation could make future changes harder.

The important distinction is between duplicated knowledge and coincidentally similar code.

# 🗁 Extract Reusable Functions

Extracting repeated logic into a function is one of the most common ways to remove duplication.

### 🖆 Before Refactoring

```typescript
function createAdminAccount(name: string, email: string) {
  const normalizedEmail = email.trim().toLowerCase();

  return {
    id: crypto.randomUUID(),
    name: name.trim(),
    email: normalizedEmail,
    createdAt: new Date()
  };
}

function createCustomerAccount(name: string, email: string) {
  const normalizedEmail = email.trim().toLowerCase();

  return {
    id: crypto.randomUUID(),
    name: name.trim(),
    email: normalizedEmail,
    createdAt: new Date()
  };
}
```

Both functions duplicate account creation logic.

### 🖆 After Refactoring

```typescript
interface Account {
  id: string;
  name: string;
  email: string;
  createdAt: Date;
}

function createAccount(name: string, email: string): Account {
  return {
    id: crypto.randomUUID(),
    name: name.trim(),
    email: email.trim().toLowerCase(),
    createdAt: new Date()
  };
}

function createAdminAccount(name: string, email: string): Account {
  return createAccount(name, email);
}

function createCustomerAccount(name: string, email: string): Account {
  return createAccount(name, email);
}
```

The shared account creation logic now exists in one place.

### 🖆 When to Extract a Function

Consider extraction when:

* The same operation appears multiple times.
* Several functions implement the same business rule.
* A block of code has a meaningful, reusable responsibility.
* A repeated sequence is difficult to maintain.
* The extracted function can have a clear name and contract.

# 🗁 Extract Shared Validation Logic

Validation rules are frequently duplicated across controllers, services, and form handlers.

### 🖆 Before Refactoring

```typescript
function registerUser(email: string) {
  if (!email || !email.includes("@")) {
    throw new Error("Invalid email");
  }

  // Register user.
}

function updateUserEmail(email: string) {
  if (!email || !email.includes("@")) {
    throw new Error("Invalid email");
  }

  // Update email.
}

function inviteUser(email: string) {
  if (!email || !email.includes("@")) {
    throw new Error("Invalid email");
  }

  // Send invitation.
}
```

### 🖆 After Refactoring

```typescript
function validateEmail(email: string): void {
  if (!email || !email.includes("@")) {
    throw new Error("Invalid email");
  }
}

function registerUser(email: string) {
  validateEmail(email);

  // Register user.
}

function updateUserEmail(email: string) {
  validateEmail(email);

  // Update email.
}

function inviteUser(email: string) {
  validateEmail(email);

  // Send invitation.
}
```

This ensures that all three operations use the same validation implementation.

For production applications, email validation may require a dedicated validation library or domain-specific rules rather than a simple `includes("@")` check.

# 🗁 Extract Shared Constants and Configuration

Repeated literal values can create inconsistencies and make changes difficult.

### 🖆 Before Refactoring

```typescript
function calculateBasicDiscount(price: number): number {
  return price * 0.05;
}

function calculatePremiumDiscount(price: number): number {
  return price * 0.15;
}

function calculateVipDiscount(price: number): number {
  return price * 0.25;
}
```

### 🖆 After Refactoring

```typescript
const DISCOUNT_RATES = {
  basic: 0.05,
  premium: 0.15,
  vip: 0.25
} as const;

type MembershipType = keyof typeof DISCOUNT_RATES;

function calculateDiscount(
  price: number,
  membership: MembershipType
): number {
  return price * DISCOUNT_RATES[membership];
}
```

Usage:

```typescript
calculateDiscount(1000, "basic");
calculateDiscount(1000, "premium");
calculateDiscount(1000, "vip");
```

The configuration now provides one authoritative location for the discount rates.

### 🖆 Benefits of Centralized Configuration

* Reduces repeated literals.
* Makes configuration easier to update.
* Improves consistency.
* Makes domain rules easier to discover.
* Reduces the possibility of conflicting values.

Do not centralize values that are coincidentally equal but represent independent configuration decisions.

# 🗁 Remove Duplicated Conditional Logic

Repeated conditions often indicate that a business rule should be extracted.

### 🖆 Before Refactoring

```typescript
function showDashboard(user: User) {
  if (user.isActive && user.isVerified) {
    return "Dashboard";
  }

  return "Access denied";
}

function showReports(user: User) {
  if (user.isActive && user.isVerified) {
    return "Reports";
  }

  return "Access denied";
}

function showSettings(user: User) {
  if (user.isActive && user.isVerified) {
    return "Settings";
  }

  return "Access denied";
}
```

### 🖆 After Refactoring

```typescript
function canAccessApplication(user: User): boolean {
  return user.isActive && user.isVerified;
}

function showDashboard(user: User) {
  if (!canAccessApplication(user)) {
    return "Access denied";
  }

  return "Dashboard";
}

function showReports(user: User) {
  if (!canAccessApplication(user)) {
    return "Access denied";
  }

  return "Reports";
}

function showSettings(user: User) {
  if (!canAccessApplication(user)) {
    return "Access denied";
  }

  return "Settings";
}
```

The shared authorization condition now has a meaningful name.

This also makes it easier to update the rule consistently.

# 🗁 Remove Duplication Across Modules

Duplication is not limited to individual functions. It can also occur across services and modules.

Consider a project:

```text
src/
  services/
    user-service.ts
    customer-service.ts
    admin-service.ts
  utils/
    string-utils.ts
```

Suppose multiple services normalize email addresses independently.

### 🖆 Before Refactoring

```typescript
// user-service.ts

function normalizeEmail(email: string): string {
  return email.trim().toLowerCase();
}
```

```typescript
// customer-service.ts

function normalizeEmail(email: string): string {
  return email.trim().toLowerCase();
}
```

```typescript
// admin-service.ts

function normalizeEmail(email: string): string {
  return email.trim().toLowerCase();
}
```

### 🖆 After Refactoring

Create one shared utility:

```typescript
// string-utils.ts

export function normalizeEmail(email: string): string {
  return email.trim().toLowerCase();
}
```

Import it where required:

```typescript
// user-service.ts

import { normalizeEmail } from "../utils/string-utils";
```

```typescript
// customer-service.ts

import { normalizeEmail } from "../utils/string-utils";
```

```typescript
// admin-service.ts

import { normalizeEmail } from "../utils/string-utils";
```

The shared implementation reduces duplication across module boundaries.

However, avoid creating a large generic utility module containing unrelated business logic. Organize shared code according to its responsibility and domain.

# 🗁 Use Composition to Share Behavior

When multiple classes contain the same behavior, composition can help eliminate duplication.

### 🖆 Before Refactoring

```typescript
class EmailNotificationService {
  send(message: string) {
    this.log(message);
    console.log("Sending email:", message);
  }

  private log(message: string) {
    console.log("Notification:", message);
  }
}

class SmsNotificationService {
  send(message: string) {
    this.log(message);
    console.log("Sending SMS:", message);
  }

  private log(message: string) {
    console.log("Notification:", message);
  }
}
```

Both classes duplicate logging behavior.

### 🖆 After Refactoring

```typescript
class NotificationLogger {
  log(message: string): void {
    console.log("Notification:", message);
  }
}

class EmailNotificationService {
  constructor(private logger: NotificationLogger) {}

  send(message: string): void {
    this.logger.log(message);
    console.log("Sending email:", message);
  }
}

class SmsNotificationService {
  constructor(private logger: NotificationLogger) {}

  send(message: string): void {
    this.logger.log(message);
    console.log("Sending SMS:", message);
  }
}
```

Usage:

```typescript
const logger = new NotificationLogger();

const emailService = new EmailNotificationService(logger);
const smsService = new SmsNotificationService(logger);

emailService.send("Welcome");
smsService.send("Your verification code is 123456");
```

Both services reuse the same logging component.

Composition is especially useful when shared behavior has an independent responsibility or needs to be configured and tested separately.

# 🗁 Avoid Over-Abstraction

Removing duplication does not mean creating abstractions for every repeated expression.

### 🖆 Similar Code Is Not Always Shared Knowledge

Consider:

```typescript
function calculateProductTax(price: number): number {
  return price * 0.15;
}

function calculateServiceTax(price: number): number {
  return price * 0.15;
}
```

The calculations are identical today.

However, product tax and service tax may follow different legal rules.

A single shared function may couple two independent domain concepts.

A better design might preserve separate domain functions:

```typescript
function calculateProductTax(price: number): number {
  return price * PRODUCT_TAX_RATE;
}

function calculateServiceTax(price: number): number {
  return price * SERVICE_TAX_RATE;
}
```

The underlying arithmetic could be shared if useful:

```typescript
function calculateTax(
  amount: number,
  taxRate: number
): number {
  return amount * taxRate;
}
```

This shares the general calculation while keeping domain-specific policies separate.

### 🖆 The Rule of Three

The Rule of Three is a practical heuristic:

* First occurrence: implement the behavior normally.
* Second occurrence: notice the similarity and avoid premature abstraction.
* Third occurrence: evaluate whether the duplication represents genuinely shared knowledge.

It is not a strict rule. Extract shared behavior earlier when the duplication is clearly harmful or a common abstraction already exists.

### 🖆 Warning Signs of Over-Abstraction

* Generic functions with many unrelated parameters.
* Complex configuration objects for simple behavior.
* Deep inheritance hierarchies.
* Excessive utility modules.
* Abstractions used only once without a clear design benefit.
* Shared code that couples independent business concepts.

# 🗁 Duplication in Different Software Layers

Duplication can appear in several architectural layers.

### 🖆 Frontend Applications

Common examples:

* Repeated form validation.
* Duplicate API request handling.
* Repeated loading and error states.
* Similar UI formatting functions.
* Duplicate event handling.

Possible solutions:

* Shared hooks.
* Reusable components.
* Validation schemas.
* API client abstractions.
* Shared formatting utilities.

Example:

```typescript
function formatCurrency(amount: number): string {
  return new Intl.NumberFormat("en-US", {
    style: "currency",
    currency: "USD"
  }).format(amount);
}
```

The same formatting implementation can be reused across components.

### 🖆 Backend Applications

Common examples:

* Repeated authorization checks.
* Duplicate input validation.
* Repeated database access patterns.
* Duplicate error handling.
* Similar request processing.

Possible solutions:

* Middleware.
* Service functions.
* Shared validators.
* Repository abstractions.
* Domain services.

Example:

```typescript
function requireAuthenticatedUser(user: User | null): User {
  if (!user) {
    throw new Error("Authentication required");
  }

  return user;
}
```

This centralizes a shared authentication prerequisite.

### 🖆 Database Layer

Duplication can occur in:

* Repeated SQL expressions.
* Duplicate views.
* Repeated stored procedures.
* Multiple copies of the same business calculation.

Example:

```sql
CREATE VIEW active_customers AS
SELECT id, name, email
FROM customers
WHERE is_active = TRUE;
```

A view can provide one reusable definition of a database query.

However, database views, functions, and stored procedures should be introduced according to actual query and maintenance requirements.

### 🖆 API Layer

Repeated API response formatting can be centralized.

Before:

```typescript
function getUserResponse(user: User) {
  return {
    success: true,
    data: user,
    message: "Request successful"
  };
}

function getProductResponse(product: Product) {
  return {
    success: true,
    data: product,
    message: "Request successful"
  };
}
```

After:

```typescript
function successResponse<T>(data: T) {
  return {
    success: true,
    data,
    message: "Request successful"
  };
}
```

Usage:

```typescript
const userResponse = successResponse(user);
const productResponse = successResponse(product);
```

This works when both responses genuinely follow the same API contract.

# 🗁 Safe Duplication Removal Workflow

Removing duplication should be incremental and supported by tests.

### 🖆 Recommended Process

* Identify repeated implementations.
* Determine whether they represent the same business knowledge.
* Examine existing behavior and dependencies.
* Choose an appropriate shared abstraction.
* Extract the shared implementation.
* Update each original location to use it.
* Verify all affected modules.
* Run automated tests.
* Review the final changes.

### 🖆 Workflow Diagram

```mermaid
flowchart TD
    A["Identify duplicated code"] --> B["Compare implementations"]
    B --> C["Understand business meaning"]
    C --> D{"Same underlying responsibility?"}
    D -->|No| E["Keep implementations separate"]
    D -->|Yes| F["Choose shared abstraction"]
    F --> G["Extract common implementation"]
    G --> H["Update original references"]
    H --> I["Run tests and static checks"]
    I --> J{"All checks pass?"}
    J -->|No| K["Investigate and correct"]
    K --> H
    J -->|Yes| L["Review and commit"]
```

### 🖆 Git Workflow

Start from a clean working tree:

```bash
git status
git switch -c refactor/remove-duplication
```

Inspect the changes:

```bash
git diff
```

Run the project's verification commands:

```bash
npx tsc --noEmit
npm run lint
npm test
```

Commit the refactoring:

```bash
git add .
git commit -m "refactor: remove duplicated logic"
```

# 🗁 Testing After Removing Duplication

Tests help verify that shared code behaves consistently across its consumers.

### 🖆 Unit Testing Shared Functions

Example:

```typescript
function calculateDiscount(
  price: number,
  rate: number
): number {
  return price * rate;
}
```

Tests:

```typescript
describe("calculateDiscount", () => {
  it("calculates a discount correctly", () => {
    expect(calculateDiscount(1000, 0.1)).toBe(100);
  });

  it("returns zero for a zero discount rate", () => {
    expect(calculateDiscount(1000, 0)).toBe(0);
  });

  it("returns zero for a zero price", () => {
    expect(calculateDiscount(0, 0.1)).toBe(0);
  });
});
```

### 🖆 Test All Consumers

After extracting a shared function, verify the modules that depend on it.

For example, if three services now use a shared email normalizer, test:

* User registration.
* Customer updates.
* Administrative account creation.

The shared function may pass its unit tests while a consumer still uses it incorrectly.

### 🖆 Regression Testing

Compare the behavior before and after refactoring.

Important cases include:

* Valid inputs.
* Invalid inputs.
* Boundary values.
* Error conditions.
* Side effects.
* External API responses.
* Database interactions.

For high-risk refactoring, characterization tests can capture existing behavior before implementation changes.

# 🗁 Common Mistakes

### 🖆 Extracting Code Without Understanding It

Two code blocks may look similar but have different business responsibilities.

Understand their purpose before creating a shared abstraction.

### 🖆 Creating a Giant Utility Module

Putting unrelated functions into one utility file can create a poorly organized module.

Group shared functionality by responsibility and domain.

### 🖆 Passing Too Many Configuration Parameters

A generic function with many flags can become more complicated than the original duplicated code.

Prefer clear interfaces and cohesive responsibilities.

### 🖆 Removing Duplication That Improves Isolation

Sometimes independent implementations are intentionally separate to prevent changes in one domain from affecting another.

Preserve that separation when it provides architectural value.

### 🖆 Refactoring Without Tests

Removing duplicated code can accidentally change validation, error handling, calculation order, or side effects.

Verify behavior before considering the refactoring complete.

# 🗁 Practical Exercise

### 🖆 Exercise: Refactor Duplicate User Operations

Consider the following code:

```typescript
interface User {
  id: string;
  name: string;
  email: string;
}

function createAdmin(
  name: string,
  email: string
): User {
  return {
    id: crypto.randomUUID(),
    name: name.trim(),
    email: email.trim().toLowerCase()
  };
}

function createCustomer(
  name: string,
  email: string
): User {
  return {
    id: crypto.randomUUID(),
    name: name.trim(),
    email: email.trim().toLowerCase()
  };
}

function createGuest(
  name: string,
  email: string
): User {
  return {
    id: crypto.randomUUID(),
    name: name.trim(),
    email: email.trim().toLowerCase()
  };
}
```

### 🖆 Requirements

* Identify the duplicated account creation logic.
* Extract a shared function.
* Preserve the `User` interface.
* Keep role-specific functions if they are useful to the application's public API.
* Ensure email normalization remains consistent.
* Add tests for the shared function.
* Verify that all original functions still work.

### 🖆 Suggested Solution

```typescript
interface User {
  id: string;
  name: string;
  email: string;
}

function createUser(name: string, email: string): User {
  return {
    id: crypto.randomUUID(),
    name: name.trim(),
    email: email.trim().toLowerCase()
  };
}

function createAdmin(name: string, email: string): User {
  return createUser(name, email);
}

function createCustomer(name: string, email: string): User {
  return createUser(name, email);
}

function createGuest(name: string, email: string): User {
  return createUser(name, email);
}
```

The common implementation is now centralized.

If role-specific behavior is introduced later, it can be added to the appropriate domain operations without duplicating basic user creation.

# 🗁 Best Practices Checklist

### 🖆 Before Refactoring

* [ ] Identify repeated code.
* [ ] Compare the implementations.
* [ ] Understand the underlying business concepts.
* [ ] Check whether differences are intentional.
* [ ] Identify shared dependencies.
* [ ] Review existing tests.

### 🖆 During Refactoring

* [ ] Apply the DRY principle appropriately.
* [ ] Extract reusable functions where beneficial.
* [ ] Centralize genuinely shared constants.
* [ ] Reuse validation and business rules.
* [ ] Organize shared modules by responsibility.
* [ ] Avoid unnecessary abstractions.
* [ ] Preserve independent domain behavior.

### 🖆 After Refactoring

* [ ] Update all relevant consumers.
* [ ] Run unit tests.
* [ ] Run integration tests where appropriate.
* [ ] Run linting and type checks.
* [ ] Review error handling and side effects.
* [ ] Inspect the final diff.
* [ ] Confirm that behavior remains unchanged.

# 🗁 Knowledge Check

### 🖆 Questions

1. What is code duplication?
2. What does the DRY principle mean?
3. Why does duplicated business logic increase maintenance costs?
4. What is the difference between exact duplication and logical duplication?
5. How can extracting a function eliminate duplication?
6. What is the Rule of Three?
7. Why should similar-looking business rules sometimes remain separate?
8. How can composition help remove duplicated class behavior?
9. What is the danger of creating a giant utility module?
10. Why should all consumers of a shared function be tested?

### 🖆 Answers

1. Repeated or substantially similar implementation across multiple locations.
2. Don't Repeat Yourself: maintain one authoritative representation of shared knowledge.
3. Every duplicated implementation may need to be updated when the underlying rule changes.
4. Exact duplication repeats the same implementation; logical duplication expresses the same underlying rule through different code.
5. It moves shared behavior into one reusable function that multiple callers can invoke.
6. A heuristic that suggests evaluating an abstraction after a third occurrence of similar code.
7. They may represent independent domain rules that could evolve differently.
8. Shared behavior can be moved into a separate component that multiple classes use.
9. It creates unrelated responsibilities and makes the module difficult to understand and maintain.
10. A shared implementation may work correctly in isolation but be used incorrectly by a particular consumer.

# 🗁 Key Takeaways

* Duplication increases maintenance effort and inconsistency risk.
* DRY encourages one authoritative representation of shared knowledge.
* Extract functions, modules, and components when they represent genuinely shared responsibilities.
* Centralize shared configuration and business rules where appropriate.
* Similar-looking code does not always represent the same domain concept.
* Composition can eliminate duplicated behavior across classes.
* Avoid premature abstraction and oversized utility modules.
* Test both shared implementations and their consumers.
* Refactor incrementally and preserve existing behavior.

The objective is not to eliminate every repeated line. It is to eliminate duplicated knowledge while preserving clear boundaries between independent responsibilities.

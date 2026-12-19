# Rename Refactoring

Rename refactoring is the process of changing an identifier to make its purpose, responsibility, or meaning clearer without changing the program's externally observable behavior.

A good name communicates intent. A poor name forces developers to inspect implementation details before understanding what a variable, function, class, or module does.

Rename refactoring is one of the simplest and most frequently used refactoring techniques, but it requires care because identifiers can be referenced throughout an application and sometimes form part of external contracts.

### 🖆 Learning Objectives

By the end of this document, you will understand how to:

* Identify unclear, misleading, and inconsistent identifiers.
* Choose meaningful names for variables, functions, classes, and modules.
* Apply rename refactoring safely.
* Distinguish internal identifier changes from public API changes.
* Use IDE rename-symbol functionality effectively.
* Verify that renaming has not introduced regressions.

# 🗁 Why Naming Matters

Names are part of a software system's documentation. They communicate the intention behind code without requiring additional explanations.

Consider:

```typescript
function calc(a: number, b: number): number {
  return a * b;
}
```

The implementation is simple, but the function name and parameter names do not communicate what is being calculated.

A clearer version:

```typescript
function calculateRectangleArea(
  width: number,
  height: number
): number {
  return width * height;
}
```

The second version communicates intent directly.

### 🖆 Benefits of Meaningful Names

* **Readability:** Developers understand code more quickly.
* **Maintainability:** Future changes require less investigation.
* **Communication:** Names establish a shared vocabulary across a team.
* **Debugging:** Meaningful identifiers make stack traces and logs easier to interpret.
* **Reduced ambiguity:** Clear names distinguish similar concepts.
* **Better code reviews:** Reviewers can focus on behavior instead of deciphering identifiers.

### 🖆 Characteristics of Good Names

A good identifier should be:

* Meaningful and descriptive.
* Consistent with the project's naming conventions.
* Specific enough to distinguish its responsibility.
* Easy to understand without excessive comments.
* Appropriate to its scope and abstraction level.
* Neither unnecessarily long nor excessively abbreviated.

# 🗁 What Can Be Renamed?

Rename refactoring applies to almost every named element in a codebase.

### 🖆 Variables

Variables should describe the value they represent.

Before:

```typescript
const x = 500;
const d = 30;
const u = getUser();
```

After:

```typescript
const accountBalance = 500;
const retentionDays = 30;
const currentUser = getUser();
```

Avoid names that communicate only the variable's data type or implementation.

For example, `userDataObject` is often less meaningful than `userProfile`.

### 🖆 Functions and Methods

Function names should communicate the action being performed.

Before:

```typescript
function data() {
  // Fetch customer records.
}

function process(user: User) {
  // Activate the user account.
}
```

After:

```typescript
function fetchCustomerRecords() {
  // Fetch customer records.
}

function activateUserAccount(user: User) {
  // Activate the user account.
}
```

Use verbs or verb phrases for operations:

* `createInvoice()`
* `calculateTax()`
* `validateEmail()`
* `sendNotification()`
* `deleteExpiredSessions()`

### 🖆 Classes and Interfaces

Classes and interfaces should generally use meaningful nouns or noun phrases.

Before:

```typescript
class Manager {
  // Manages customer subscriptions.
}

interface Data {
  id: string;
  email: string;
}
```

After:

```typescript
class SubscriptionManager {
  // Manages customer subscriptions.
}

interface Customer {
  id: string;
  email: string;
}
```

Avoid generic names such as `Manager`, `Helper`, `Handler`, and `Data` when a more specific name communicates the responsibility.

### 🖆 Boolean Identifiers

Boolean names should communicate a condition or state.

Prefer prefixes such as:

* `is` — `isActive`, `isVerified`
* `has` — `hasPermission`, `hasSubscription`
* `can` — `canEdit`, `canDelete`
* `should` — `shouldRetry`, `shouldNotify`

Before:

```typescript
const active = true;
const permission = false;
const retry = true;
```

After:

```typescript
const isActive = true;
const hasPermission = false;
const shouldRetry = true;
```

A condition should read naturally:

```typescript
if (isActive && hasPermission) {
  // Perform the operation.
}
```

### 🖆 Constants

Constants should describe the meaning of their values rather than their implementation.

Before:

```typescript
const n = 86400;
const p = 0.15;
```

After:

```typescript
const SECONDS_PER_DAY = 86400;
const DISCOUNT_RATE = 0.15;
```

Follow the naming convention established by the project. Uppercase snake case is common for module-level constants, but it is not mandatory in every language or codebase.

### 🖆 Parameters and Properties

Parameter names should communicate what callers must provide.

Before:

```typescript
function calculatePrice(a: number, b: number) {
  return a - b;
}
```

After:

```typescript
function calculateDiscountedPrice(
  originalPrice: number,
  discountAmount: number
) {
  return originalPrice - discountAmount;
}
```

Property names should communicate the meaning of stored information:

```typescript
interface Order {
  orderId: string;
  customerId: string;
  totalAmount: number;
  createdAt: Date;
}
```

### 🖆 Files, Modules, and Folders

File and module names should communicate their responsibility.

Before:

```text
helper.ts
manager.ts
data.ts
```

After:

```text
date-formatter.ts
subscription-manager.ts
customer-repository.ts
```

Use consistent naming conventions across the project. A file should not be renamed independently of its imports, exports, build configuration, or framework conventions.

# 🗁 Naming Conventions and Patterns

Different programming languages and projects use different naming conventions. Consistency within a project is more important than applying one convention everywhere.

### 🖆 Common Naming Styles

| Convention | Example | Typical usage |
|---|---|---|
| camelCase | `userName` | Variables and functions |
| PascalCase | `UserProfile` | Classes, types, interfaces |
| snake_case | `user_name` | Python identifiers, database fields |
| SCREAMING_SNAKE_CASE | `MAX_RETRIES` | Constants |
| kebab-case | `user-profile.ts` | File and URL names |

### 🖆 Avoid Ambiguous Abbreviations

Before:

```typescript
const usrCnt = 25;
const invAmt = 1500;
const tmp = calculateTotal();
```

After:

```typescript
const userCount = 25;
const invoiceAmount = 1500;
const invoiceTotal = calculateTotal();
```

Common, well-understood abbreviations such as `id`, `URL`, and `HTTP` can remain appropriate.

Avoid abbreviations that require developers to guess their meaning.

### 🖆 Avoid Misleading Names

An identifier should accurately describe its behavior.

Misleading:

```typescript
function getUser() {
  return database.deleteExpiredUsers();
}
```

Better:

```typescript
function deleteExpiredUsers() {
  return database.deleteExpiredUsers();
}
```

Likewise, avoid naming a variable `isValid` if it actually indicates whether an operation has completed.

### 🖆 Avoid Redundant Names

Names should provide useful information without repeating information already obvious from their context.

Redundant:

```typescript
class UserClass {
  userName: string;

  getUserName(): string {
    return this.userName;
  }
}
```

Clearer:

```typescript
class User {
  name: string;

  getName(): string {
    return this.name;
  }
}
```

However, do not remove meaningful context merely to shorten an identifier.

# 🗁 Applying Rename Refactoring

Rename refactoring should improve clarity while preserving behavior.

Consider an existing implementation:

```typescript
interface User {
  id: string;
  name: string;
  email: string;
}

function getData(id: string): User | undefined {
  const result = users.find((item) => item.id === id);

  return result;
}
```

The function and local variable names are generic.

A refactored implementation:

```typescript
interface User {
  id: string;
  name: string;
  email: string;
}

function findUserById(userId: string): User | undefined {
  const matchingUser = users.find(
    (user) => user.id === userId
  );

  return matchingUser;
}
```

The business logic remains unchanged. The identifiers now communicate the intention of each operation.

### 🖆 Before and After Comparison

| Original identifier | Improved identifier | Reason |
|---|---|---|
| `getData()` | `findUserById()` | Describes the operation |
| `id` | `userId` | Identifies the value |
| `result` | `matchingUser` | Explains the result |
| `item` | `user` | Describes the collection element |
| `processOrder()` | `calculateOrderTotal()` | Specifies the responsibility |
| `flag` | `isAuthenticated` | Communicates a Boolean state |

### 🖆 Rename a Class and Its References

Before:

```typescript
class Manager {
  createUser(name: string) {
    return {
      id: crypto.randomUUID(),
      name
    };
  }
}

const manager = new Manager();

const user = manager.createUser("Alex");
```

After:

```typescript
class UserFactory {
  createUser(name: string) {
    return {
      id: crypto.randomUUID(),
      name
    };
  }
}

const userFactory = new UserFactory();

const user = userFactory.createUser("Alex");
```

When renaming a class, update all references that refer to the same symbol.

# 🗁 Safe Rename Techniques

### 🖆 Use IDE Rename Symbol

Modern IDEs provide language-aware rename functionality.

Common examples include:

* Visual Studio Code: Rename Symbol (`F2` by default).
* IntelliJ IDEA: Rename refactoring.
* WebStorm: Rename refactoring.
* Visual Studio: Rename refactoring.

A language-aware rename operation can identify references to the same symbol and update them together.

For example, renaming a TypeScript function can update:

* Function declarations.
* Function calls.
* Imports and exports.
* Type references where applicable.
* Other statically discoverable references.

The exact coverage depends on the IDE, language server, project configuration, and whether references are statically discoverable.

### 🖆 Avoid Blind Find and Replace

Consider:

```typescript
const user = {
  id: "U001",
  name: "Alex"
};

function findUser(userId: string) {
  return users.find((user) => user.id === userId);
}
```

A global text replacement of `user` with `customer` could unintentionally change unrelated identifiers, property names, strings, comments, or external contracts.

Prefer rename-symbol functionality for source-code identifiers.

Use text replacement only when the intended matches have been reviewed carefully.

### 🖆 Rename Across Multiple Files

A typical TypeScript project might contain:

```text
src/
  models/
    user.ts
  services/
    user-service.ts
  controllers/
    user-controller.ts
  routes/
    user-routes.ts
```

Renaming an exported class, function, or type may require changes across multiple modules.

Example:

Before:

```typescript
// models/user.ts

export class UserManager {}
```

```typescript
// services/user-service.ts

import { UserManager } from "../models/user";

const manager = new UserManager();
```

After:

```typescript
// models/user.ts

export class CustomerManager {}
```

```typescript
// services/user-service.ts

import { CustomerManager } from "../models/user";

const manager = new CustomerManager();
```

The file name and import path remain unchanged in this example because only the exported class identifier was renamed.

### 🖆 Rename Files and Imports

Renaming a file may affect:

* Relative imports.
* Path aliases.
* Barrel exports.
* Build configuration.
* Test discovery.
* Framework-specific file conventions.
* Dynamic module loading.

Use IDE file rename functionality where available and inspect the resulting import changes.

# 🗁 Internal Names Versus External Contracts

Not every name can be changed safely using ordinary source-code rename refactoring.

Some identifiers are part of contracts consumed by other systems.

### 🖆 Internal Identifier Rename

An internal variable can usually be renamed without affecting external consumers.

Before:

```typescript
function calculateTotal(price: number, tax: number) {
  const result = price + tax;

  return result;
}
```

After:

```typescript
function calculateTotal(price: number, tax: number) {
  const totalAmount = price + tax;

  return totalAmount;
}
```

The function's behavior and public signature remain unchanged.

### 🖆 Public API Rename

Consider an exported function:

```typescript
export function getUserById(userId: string) {
  // Retrieve user.
}
```

External applications may depend on its name:

```typescript
import { getUserById } from "user-library";
```

Changing the exported name directly can break consumers.

A compatibility approach is to introduce the new name while preserving the old export:

```typescript
export function findUserById(userId: string) {
  // Retrieve user.
}

export const getUserById = findUserById;
```

The old name can later be deprecated and removed according to the project's versioning and compatibility policy.

### 🖆 JSON and API Properties

Renaming a TypeScript property does not automatically mean that an external JSON property should change.

Suppose an API currently returns:

```json
{
  "user_name": "Alex"
}
```

Changing the API response to:

```json
{
  "username": "Alex"
}
```

may break existing clients.

An internal mapping can preserve the external contract:

```typescript
interface User {
  username: string;
}

function serializeUser(user: User) {
  return {
    user_name: user.username
  };
}
```

Keep internal naming decisions separate from API schema decisions.

### 🖆 Database Columns

Database column names can be part of a persistent data contract.

For example:

```sql
SELECT user_name
FROM users;
```

Renaming `user_name` to `username` requires coordinated changes to:

* Database schema.
* SQL queries.
* ORM mappings.
* Database views.
* Stored procedures.
* Reports and integrations.
* Migration scripts.

Use database migrations rather than assuming that source-code rename refactoring will update the database safely.

### 🖆 Dynamic References

Some references cannot be discovered reliably by static analysis.

Examples include:

```typescript
const methodName = "getUser";

service[methodName]();
```

Other potential dependencies include:

* Reflection.
* Decorators.
* Serialization metadata.
* Dependency injection tokens.
* Environment variable names.
* Configuration keys.
* String-based registry lookups.
* Dynamically constructed module paths.

Search for these references and verify their behavior separately.

# 🗁 Rename Refactoring Workflow

A disciplined workflow reduces the chance of accidentally changing behavior.

### 🖆 Recommended Steps

* Understand the identifier's responsibility.
* Choose a precise replacement name.
* Inspect its declaration and references.
* Determine whether it is internal or externally exposed.
* Use language-aware rename functionality.
* Review all changed files.
* Update documentation and relevant tests.
* Run formatting, linting, and type checks.
* Execute automated tests.
* Commit the change with a descriptive message.

### 🖆 Workflow Diagram

```mermaid
flowchart TD
    A["Identify unclear identifier"] --> B["Determine intended meaning"]
    B --> C["Choose a better name"]
    C --> D["Inspect references and scope"]
    D --> E{"External contract?"}
    E -->|Yes| F["Plan compatibility changes"]
    E -->|No| G["Perform rename refactoring"]
    F --> G
    G --> H["Review all affected files"]
    H --> I["Run compiler, lint, and tests"]
    I --> J{"All checks pass?"}
    J -->|No| K["Investigate and correct issues"]
    K --> H
    J -->|Yes| L["Commit the refactoring"]
```

### 🖆 Git-Based Workflow

Before making changes:

```bash
git status
git switch -c refactor/improve-identifiers
```

After renaming:

```bash
git diff
```

For a TypeScript project, typical verification commands include:

```bash
npx tsc --noEmit
npm run lint
npm test
```

Use the commands configured by the actual project. Not every project provides all three scripts.

Commit the change:

```bash
git add .
git commit -m "refactor: improve identifier names"
```

# 🗁 Common Rename Refactoring Mistakes

### 🖆 Renaming Without Understanding Context

A short name might have a specific meaning within a business domain.

For example, `account` and `customer` may represent different domain entities.

Do not rename identifiers based only on personal naming preferences.

### 🖆 Changing Behavior Along With Names

Rename refactoring should not introduce unrelated logic changes.

Avoid combining a large rename operation with architectural restructuring or business-rule modifications.

Separate these changes whenever practical.

### 🖆 Renaming Public Interfaces Without Compatibility Planning

Changing an exported function, API field, event name, or database column can affect external consumers.

Identify compatibility requirements before changing the contract.

### 🖆 Overly Long Names

Descriptive names are useful, but excessive verbosity makes code harder to scan.

For example:

```typescript
const currentAuthenticatedUserAccountInformation = {};
```

A better alternative might be:

```typescript
const currentUserAccount = {};
```

Choose a name that provides enough context without unnecessary words.

### 🖆 Inconsistent Naming

Using several names for the same concept creates confusion.

For example:

```typescript
const customerId = "C001";
const clientId = "C002";
const buyerId = "C003";
```

If all three identifiers represent the same domain concept, establish one consistent term.

# 🗁 Practical Exercise

### 🖆 Exercise: Improve Unclear Identifiers

Refactor the following TypeScript code by improving its identifiers without changing its behavior.

```typescript
interface D {
  id: string;
  n: string;
  p: number;
}

function f(a: D[], x: string): number {
  const r = a.find((i) => i.id === x);

  if (!r) {
    return 0;
  }

  const v = r.p * 0.1;

  return v;
}
```

### 🖆 Requirements

* Rename the interface to a meaningful domain name.
* Rename its properties where appropriate.
* Rename the function and its parameters.
* Rename local variables.
* Replace the unexplained numeric value with a meaningful constant.
* Preserve the original calculation and return behavior.
* Add a descriptive return type if necessary.
* Run TypeScript checks after refactoring.

### 🖆 Suggested Solution

```typescript
interface Product {
  id: string;
  name: string;
  price: number;
}

const TAX_RATE = 0.1;

function calculateProductTax(
  products: Product[],
  productId: string
): number {
  const matchingProduct = products.find(
    (product) => product.id === productId
  );

  if (!matchingProduct) {
    return 0;
  }

  const taxAmount = matchingProduct.price * TAX_RATE;

  return taxAmount;
}
```

The calculation remains unchanged. The identifiers now communicate the domain concepts and operations.

# 🗁 Best Practices Checklist

### 🖆 Before Renaming

* [ ] Understand the identifier's purpose.
* [ ] Confirm the intended replacement name.
* [ ] Check naming conventions.
* [ ] Identify all references.
* [ ] Determine whether the identifier is part of a public contract.
* [ ] Check for dynamic references and external dependencies.

### 🖆 During Renaming

* [ ] Prefer IDE rename-symbol functionality.
* [ ] Avoid blind global replacements.
* [ ] Keep the change focused.
* [ ] Preserve business logic.
* [ ] Update imports and exports where required.
* [ ] Preserve compatibility when necessary.

### 🖆 After Renaming

* [ ] Review the complete diff.
* [ ] Run formatting and linting.
* [ ] Run type checks or compilation.
* [ ] Execute relevant tests.
* [ ] Update documentation.
* [ ] Commit the change with a meaningful message.

# 🗁 Knowledge Check

### 🖆 Questions

1. What is rename refactoring?
2. Why should function names generally describe actions?
3. What naming prefixes are commonly used for Boolean variables?
4. Why is IDE rename-symbol functionality safer than blind text replacement?
5. What is the difference between renaming an internal variable and renaming a public API property?
6. Why can dynamically referenced identifiers be difficult to rename?
7. How can a library preserve backward compatibility when renaming an exported function?
8. Which verification steps should follow a rename operation?
9. Why should renaming and business-logic changes generally be separated?
10. What is the risk of renaming a database column without a migration plan?

### 🖆 Answers

1. Changing an identifier to improve clarity while preserving behavior.
2. Action-oriented names communicate what the function does.
3. `is`, `has`, `can`, and `should`.
4. It understands symbol references and can update related source-code references more accurately.
5. An internal variable is generally implementation detail; a public API property may be consumed by external clients.
6. Static analysis may not discover references stored or constructed as strings at runtime.
7. Introduce the new export while temporarily retaining the old export as a compatibility alias.
8. Review the diff, run linting, type checks, compilation, and automated tests.
9. Separating changes makes regressions easier to identify and review.
10. Existing queries, applications, integrations, and stored database objects may stop working.

# 🗁 Key Takeaways

* Naming is a fundamental part of code quality and maintainability.
* Rename refactoring improves communication without changing behavior.
* Use descriptive names for variables, functions, classes, interfaces, and modules.
* Follow consistent naming conventions.
* Prefer language-aware rename tools over blind text replacement.
* Inspect dynamic references and external contracts.
* Preserve backward compatibility when public interfaces change.
* Review the diff and run automated checks after renaming.

A well-named codebase reduces the cognitive effort required to understand, debug, review, and extend software.

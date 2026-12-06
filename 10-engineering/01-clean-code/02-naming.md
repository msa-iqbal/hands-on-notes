# Naming

Naming is one of the most important aspects of clean code. Meaningful names communicate the purpose, responsibility, and behavior of variables, functions, classes, methods, modules, and other programming elements.

Developers spend considerable time reading and understanding existing code. Good naming reduces the effort required to understand an implementation and makes software easier to maintain, debug, review, and extend.

A good name should explain what something represents or does without requiring unnecessary comments or investigation.

# 🗁 Why Naming Matters

Consider this implementation:

```javascript
function calc(a, b) {
  return a * b;
}

const x = calc(10, 5);
```

The code works, but its intent is unclear. A developer must inspect the implementation to determine what `a`, `b`, and `calc` represent.

A clearer implementation:

```javascript
function calculateTotalPrice(unitPrice, quantity) {
  return unitPrice * quantity;
}

const totalPrice = calculateTotalPrice(10, 5);
```

The second implementation communicates its purpose through descriptive names.

Good naming improves:

* Code readability.
* Developer productivity.
* Maintainability.
* Code review efficiency.
* Debugging and troubleshooting.
* Collaboration across development teams.
* Understanding of business rules.

# 🗁 Characteristics of Good Names

### 🖆 Meaningful

Names should communicate the actual purpose of the element.

```javascript
// Poor
const d = 30;

// Better
const trialPeriodDays = 30;
```

### 🖆 Descriptive

Use enough information to distinguish similar concepts.

```javascript
// Poor
const data = getUsers();

// Better
const activeUsers = getActiveUsers();
```

### 🖆 Pronounceable

Names should be easy to pronounce during technical discussions.

```javascript
// Poor
const genymdhms = getCurrentTimestamp();

// Better
const generatedTimestamp = getCurrentTimestamp();
```

### 🖆 Searchable

Names should be distinctive enough to locate through IDE search tools and codebase searches.

```javascript
// Poor
const value = calculateTax();

// Better
const annualIncomeTax = calculateTax();
```

### 🖆 Consistent

Use the same terminology for the same concepts throughout the project.

For example, if a project uses `customer` to represent a buyer, avoid randomly switching between `customer`, `client`, `buyer`, and `consumer` when they all mean the same domain entity.

### 🖆 Unambiguous

Avoid names that can be interpreted in multiple ways.

```javascript
// Ambiguous
function processOrder(order) {}

// More specific
function submitOrderForPayment(order) {}
```

The second name communicates the intended operation more clearly.

# 🗁 Naming Variables

Variables should describe the data they store or represent.

**Poor naming:**

```javascript
const x = 100;
const y = 20;
const z = x - y;
```

**Improved naming:**

```javascript
const accountBalance = 100;
const withdrawalAmount = 20;
const remainingBalance = accountBalance - withdrawalAmount;
```

### 🖆 Boolean Variables

Boolean names should communicate a true-or-false condition.

Common prefixes include:

* `is`
* `has`
* `can`
* `should`
* `was`

```javascript
const isAuthenticated = true;
const hasPermission = false;
const canEdit = true;
const shouldRetry = false;
const wasSuccessful = true;
```

Avoid vague names:

```javascript
// Poor
const active = true;
const check = false;
const flag = true;
```

Prefer names that explain the condition:

```javascript
const isAccountActive = true;
const hasPendingChanges = false;
const isEmailVerified = true;
```

### 🖆 Collection Variables

Collection names should indicate that they contain multiple elements.

```javascript
const users = [];
const products = [];
const activeOrders = [];
const pendingPayments = [];
```

Avoid naming an array with a singular name unless it represents a single entity.

```javascript
// Poor
const user = getAllUsers();

// Better
const users = getAllUsers();
```

### 🖆 Constants

Use descriptive names for values that are intended to remain unchanged.

```javascript
const MAX_LOGIN_ATTEMPTS = 5;
const DEFAULT_PAGE_SIZE = 20;
const SESSION_TIMEOUT_MINUTES = 30;
```

Constant naming conventions depend on the language and project style guide. JavaScript projects commonly use uppercase snake case for module-level constants representing fixed configuration values.

Not every variable declared with `const` needs uppercase naming. A locally scoped immutable variable can use ordinary camelCase:

```javascript
const userName = "Alex";
const totalPrice = 250;
```

# 🗁 Naming Functions and Methods

Function names should describe the action they perform.

A useful convention is to begin function names with a verb.

```javascript
function createUser() {}
function updateProfile() {}
function deleteProduct() {}
function calculateTax() {}
function validateEmail() {}
function sendNotification() {}
```

Avoid generic function names that do not communicate the operation.

```javascript
// Poor
function handle() {}
function process() {}
function execute() {}
function manage() {}
```

These names may be appropriate when the context makes their meaning explicit, but they should not replace more specific names when the operation is known.

### 🖆 Use Intention-Revealing Names

A function name should make its purpose clear without requiring the reader to inspect its implementation.

```javascript
// Poor
function check(user) {
  return user.age >= 18;
}

// Better
function isEligibleToVote(user) {
  return user.age >= 18;
}
```

### 🖆 Name Functions According to Their Side Effects

Function names should not imply a harmless operation when they modify external state.

```javascript
// Misleading
function getUser() {
  database.users.updateLastAccess();
  return database.users.findById(10);
}

// More explicit
function getUserAndUpdateLastAccess() {
  database.users.updateLastAccess();
  return database.users.findById(10);
}
```

Where possible, separate reading and modification operations to make their behavior easier to understand.

# 🗁 Naming Classes and Objects

Class names should generally use nouns or noun phrases because they represent entities, concepts, or responsibilities.

```javascript
class User {}
class PaymentProcessor {}
class EmailService {}
class OrderRepository {}
class AuthenticationManager {}
```

Avoid vague class names:

```javascript
class Data {}
class Manager {}
class Helper {}
class Common {}
```

These names may hide unclear responsibilities.

### 🖆 Use Specific Object Names

```javascript
// Poor
const obj = {
  name: "Alex",
  email: "alex@example.com"
};

// Better
const customer = {
  name: "Alex",
  email: "alex@example.com"
};
```

The improved name communicates the domain concept.

# 🗁 Naming Interfaces and Types

In statically typed languages, interfaces and types should communicate the contract or data structure they represent.

TypeScript example:

```typescript
interface User {
  id: number;
  name: string;
  email: string;
}

interface PaymentGateway {
  charge(amount: number): Promise<boolean>;
}

type OrderStatus =
  | "pending"
  | "confirmed"
  | "cancelled";
```

A descriptive interface name makes its expected role easier to understand.

For implementation classes, use names that communicate their specific behavior.

```typescript
class StripePaymentGateway implements PaymentGateway {
  async charge(amount: number): Promise<boolean> {
    // Payment implementation
    return true;
  }
}
```

Avoid unnecessary prefixes such as `IUser` unless an established language or project convention explicitly requires them.

# 🗁 Naming Conventions

Different programming languages use different naming conventions. Follow the conventions of the language and existing project rather than forcing one universal style.

| Convention | Example | Common Usage |
|---|---|---|
| camelCase | `userName` | JavaScript variables and functions |
| PascalCase | `UserService` | JavaScript classes and TypeScript types |
| snake_case | `user_name` | Python variables and functions |
| SCREAMING_SNAKE_CASE | `MAX_RETRIES` | Constants in many languages |
| kebab-case | `user-profile` | URLs, CSS classes, and filenames |
| lowercase | `index` | Packages and modules in some languages |

### 🖆 JavaScript and TypeScript

```typescript
const firstName = "Alex";
const MAX_RETRIES = 3;

function calculateTotal() {}

class UserService {}

interface UserProfile {}

type PaymentStatus = "pending" | "completed";
```

### 🖆 Python

```python
first_name = "Alex"
MAX_RETRIES = 3

def calculate_total():
    pass

class UserService:
    pass
```

### 🖆 Java

```java
String firstName = "Alex";

final int MAX_RETRIES = 3;

class UserService {
    void calculateTotal() {
    }
}
```

The examples illustrate common conventions, not mandatory rules for every codebase.

# 🗁 Naming Parameters

Function parameters should communicate what information the function expects.

**Poor naming:**

```javascript
function calculate(a, b, c) {
  return a * b - c;
}
```

**Improved naming:**

```javascript
function calculateFinalPrice(unitPrice, quantity, discount) {
  return unitPrice * quantity - discount;
}
```

For functions with multiple related parameters, consider using an object.

```javascript
function createUser({
  firstName,
  lastName,
  email,
  role
}) {
  // Create user
}

createUser({
  firstName: "Alex",
  lastName: "Morgan",
  email: "alex@example.com",
  role: "admin"
});
```

Object parameters make function calls more readable, particularly when several arguments have similar types.

However, do not introduce object parameters unnecessarily for simple functions with only one or two obvious arguments.

# 🗁 Naming Database Elements

Database naming should be consistent and reflect the domain model.

Example relational database naming:

```sql
CREATE TABLE users (
    id BIGINT PRIMARY KEY,
    first_name VARCHAR(100) NOT NULL,
    last_name VARCHAR(100) NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL,
    created_at TIMESTAMP NOT NULL
);

CREATE TABLE orders (
    id BIGINT PRIMARY KEY,
    user_id BIGINT NOT NULL,
    total_amount DECIMAL(12, 2) NOT NULL,
    created_at TIMESTAMP NOT NULL
);
```

Recommended conventions:

* Use descriptive table names.
* Use consistent column naming.
* Prefer names that reflect business concepts.
* Use consistent foreign-key naming.
* Avoid reserved SQL keywords.
* Avoid unexplained abbreviations.
* Follow the database's established case and naming conventions.

For example, `user_id` is more descriptive than `uid` when clarity is important.

# 🗁 Naming API Resources and Endpoints

API resource names should communicate the domain entity being accessed.

Common REST-style conventions use plural nouns for collections.

```http
GET    /users
GET    /users/42
POST   /users
PATCH  /users/42
DELETE /users/42
```

Avoid vague endpoint names:

```http
GET /getData
POST /doAction
GET /process
```

Prefer resource-oriented endpoints and use HTTP methods to communicate the operation.

For action-oriented operations that do not map naturally to CRUD, a clearly named endpoint can be appropriate.

# 🗁 Naming Files and Directories

File and directory names should communicate their contents or responsibility.

Example:

```text
src/
├── users/
│   ├── user.controller.ts
│   ├── user.service.ts
│   ├── user.repository.ts
│   └── user.validation.ts
├── payments/
│   ├── payment.controller.ts
│   ├── payment.service.ts
│   └── payment.gateway.ts
└── shared/
    └── logger.ts
```

Avoid vague filenames such as:

```text
data.js
common.js
misc.js
stuff.js
helper.js
```

These filenames are not always wrong, but they can become difficult to navigate when their contents grow.

# 🗁 Naming Anti-Patterns

### 🖆 Single-Letter Names

Single-letter names are usually unsuitable for variables whose meaning is not obvious.

```javascript
// Poor
const u = getUser();
const p = calculatePrice(u);
```

Better:

```javascript
const user = getUser();
const price = calculatePrice(user);
```

Short names can be appropriate for conventional contexts, such as loop indices or mathematical formulas.

```javascript
for (let i = 0; i < users.length; i++) {
  console.log(users[i]);
}
```

### 🖆 Misleading Names

Never name a variable in a way that contradicts its actual contents.

```javascript
// Misleading
const activeUsers = users.filter(
  (user) => user.isDisabled
);
```

Better:

```javascript
const disabledUsers = users.filter(
  (user) => user.isDisabled
);
```

### 🖆 Unnecessary Abbreviations

```javascript
// Poor
const usrCnt = 25;
const invAmt = 500;
const custAddr = "Dhaka";
```

Better:

```javascript
const userCount = 25;
const invoiceAmount = 500;
const customerAddress = "Dhaka";
```

Use well-established abbreviations when they improve clarity and are understood consistently by the team.

### 🖆 Redundant Names

Avoid repeating information already obvious from the surrounding context.

```javascript
class User {
  getUserName() {
    return this.userName;
  }
}
```

A simpler method name may be sufficient:

```javascript
class User {
  getName() {
    return this.name;
  }
}
```

### 🖆 Boolean Names Without Context

```javascript
// Poor
if (user.active) {
  // ...
}
```

Better:

```javascript
if (user.isActive) {
  // ...
}
```

The improved name makes the condition more explicit.

### 🖆 Names That Hide Side Effects

```javascript
// Misleading
function getAccountBalance() {
  account.balance -= 100;
  return account.balance;
}
```

A function named `getAccountBalance` should normally retrieve a value rather than modify account state.

Prefer separating the operations:

```javascript
function withdrawFromAccount(account, amount) {
  account.balance -= amount;
}

function getAccountBalance(account) {
  return account.balance;
}
```

In production financial systems, withdrawal operations also require appropriate validation, transactional guarantees, and concurrency controls.

# 🗁 Context and Scope in Naming

The surrounding context influences how descriptive a name needs to be.

For example, inside a `UserRepository` class, a method named `findById` may be clear because the class already establishes the user context.

```typescript
class UserRepository {
  findById(id: number) {
    // Retrieve user
  }
}
```

Outside that context, a more explicit function name may be useful:

```typescript
function findUserById(userId: number) {
  // Retrieve user
}
```

A name should provide enough information for its intended scope without becoming unnecessarily long.

# 🗁 A Practical Naming Decision Process

Use the following process when choosing a name:

```mermaid
flowchart TD
    A["Identify the Element"] --> B["Understand Its Purpose"]
    B --> C["Identify Its Responsibility or Data"]
    C --> D["Choose a Descriptive Name"]
    D --> E["Check Language Conventions"]
    E --> F["Check Existing Project Terminology"]
    F --> G["Review for Ambiguity"]
    G --> H{"Does the Name Communicate Its Intent?"}
    H -->|No| D
    H -->|Yes| I["Use the Name"]
```

# 🗁 Practical Exercise

Create a small e-commerce module containing users, products, orders, and payments.

Refactor the following implementation by improving its naming.

**Original code:**

```javascript
function p(a, b) {
  const x = a * b;

  if (x > 1000) {
    return x * 0.9;
  }

  return x;
}

const u = {
  n: "Alex",
  e: "alex@example.com",
  a: true
};

const r = p(250, 5);
```

**Requirements:**

* Replace vague function names.
* Replace single-letter variable names.
* Use meaningful object properties.
* Make Boolean properties explicit.
* Give constants appropriate names.
* Keep the implementation simple and readable.
* Explain why each new name is more meaningful.

# 🗁 Naming Review Checklist

Before completing a code review, consider the following questions:

* Does the name communicate its purpose?
* Is it easy to pronounce and understand?
* Does it use the project's naming conventions?
* Does it avoid unnecessary abbreviations?
* Does it avoid misleading or ambiguous terminology?
* Does a function name describe its actual behavior?
* Does a Boolean name communicate a condition?
* Does a collection name indicate multiple elements?
* Are domain terms used consistently?
* Can another developer understand the name without inspecting unrelated code?

# 🗁 Knowledge Check

1. Why are meaningful names important for maintainability?
2. What is the difference between a descriptive name and an unnecessarily long name?
3. Which naming conventions are commonly used in JavaScript and Python?
4. Why should Boolean variables often begin with `is`, `has`, or `can`?
5. Why should function names generally describe actions?
6. When is a single-letter variable name acceptable?
7. What is a misleading variable name?
8. Why should database and API naming conventions remain consistent?
9. How can context influence the length of a name?
10. Why should function names accurately communicate side effects?

# 🗁 Key Takeaways

* Names are a fundamental part of code documentation.
* Choose names that communicate purpose and responsibility.
* Use verbs for functions and methods and nouns for classes and domain entities.
* Prefer descriptive Boolean and collection names.
* Follow language conventions and existing project terminology.
* Avoid misleading names, unexplained abbreviations, and unnecessary redundancy.
* Make function names accurately reflect their behavior.
* Consider scope and context when choosing the appropriate level of detail.

Good naming makes code easier to understand before a developer even examines its implementation. A meaningful name is one of the simplest and most effective ways to improve software quality.

# Software Engineering Principles

Software engineering principles are fundamental guidelines that help developers design, build, test, deploy, and maintain software systems effectively.

They provide a foundation for making technical decisions that improve code quality, reduce complexity, and support long-term system evolution.

These principles apply across programming languages, frameworks, architectural styles, and development methodologies.

Understanding them helps developers move beyond simply making software work toward building software that remains understandable, reliable, and adaptable.

### 🖆 Learning Objectives

By the end of this document, you should be able to:

* Understand fundamental software engineering principles.
* Apply separation of concerns.
* Understand abstraction and encapsulation.
* Design modular systems.
* Improve cohesion and reduce coupling.
* Apply composition over inheritance.
* Understand DRY, KISS, and YAGNI.
* Use defensive programming appropriately.
* Apply fail-fast design.
* Evaluate engineering trade-offs.
* Recognize when principles are being misapplied.

# 🗁 Separation of Concerns

### 🖆 What Is Separation of Concerns?

Separation of Concerns (SoC) is a software design principle that divides a system into distinct parts, with each part addressing a specific responsibility or concern.

A concern represents an area of functionality or behavior that the system must handle.

Examples include:

* Authentication.
* Authorization.
* Business logic.
* Data persistence.
* User interface.
* Logging.
* Error handling.
* Configuration.

Instead of combining all these responsibilities into one component, separate them into appropriate modules or layers.

### 🖆 Example: Poor Separation of Concerns

```typescript
async function registerUser(request: Request) {
  const body = await request.json();

  if (!body.email || !body.password) {
    return new Response("Invalid input", {
      status: 400
    });
  }

  const hashedPassword = await bcrypt.hash(
    body.password,
    12
  );

  await database.query(
    "INSERT INTO users (email, password) VALUES ($1, $2)",
    [body.email, hashedPassword]
  );

  await emailService.send(
    body.email,
    "Welcome to our application"
  );

  return new Response("User registered", {
    status: 201
  });
}
```

This function handles:

* Request parsing.
* Input validation.
* Password hashing.
* Database operations.
* Email delivery.
* HTTP response construction.

Changes to one responsibility can affect the entire function.

### 🖆 Improved Separation of Concerns

```typescript
class UserController {
  constructor(
    private readonly userService: UserService
  ) {}

  async register(request: Request) {
    const input = await request.json();

    const user = await this.userService.register(input);

    return Response.json(user, {
      status: 201
    });
  }
}

class UserService {
  constructor(
    private readonly userRepository: UserRepository,
    private readonly passwordHasher: PasswordHasher,
    private readonly emailService: EmailService
  ) {}

  async register(input: RegisterUserInput) {
    const passwordHash = await this.passwordHasher.hash(
      input.password
    );

    const user = await this.userRepository.create({
      email: input.email,
      passwordHash
    });

    await this.emailService.sendWelcomeEmail(user.email);

    return user;
  }
}
```

The responsibilities are distributed across components.

### 🖆 Benefits

* Easier maintenance.
* Better testability.
* Reduced complexity.
* Improved readability.
* Independent changes.
* Better reuse.

### 🖆 When to Apply It

Use separation of concerns when:

* A module handles unrelated responsibilities.
* Changes in one area frequently break another.
* Testing requires extensive setup.
* Business logic is mixed with infrastructure details.
* Multiple teams work on different system areas.

# 🗁 Abstraction

### 🖆 What Is Abstraction?

Abstraction hides unnecessary implementation details and exposes only the functionality required by consumers.

It allows developers to interact with a system through a simplified interface.

For example, a developer can call a database repository method without knowing how SQL queries, connection pooling, or transactions are implemented internally.

### 🖆 Example

Without abstraction:

```typescript
const result = await database.query(
  "SELECT * FROM users WHERE id = $1",
  [userId]
);
```

With abstraction:

```typescript
const user = await userRepository.findById(userId);
```

The second example hides the database implementation behind a meaningful interface.

### 🖆 Abstraction Through Interfaces

```typescript
interface PaymentGateway {
  charge(
    amount: number,
    currency: string
  ): Promise<PaymentResult>;
}
```

Different payment providers can implement the same abstraction.

```typescript
class StripeGateway implements PaymentGateway {
  async charge(
    amount: number,
    currency: string
  ): Promise<PaymentResult> {
    // Stripe-specific implementation
    return {
      success: true,
      transactionId: "txn_123"
    };
  }
}
```

```typescript
class PayPalGateway implements PaymentGateway {
  async charge(
    amount: number,
    currency: string
  ): Promise<PaymentResult> {
    // PayPal-specific implementation
    return {
      success: true,
      transactionId: "txn_456"
    };
  }
}
```

The application depends on the `PaymentGateway` contract instead of a specific provider implementation.

### 🖆 Benefits

* Reduces implementation complexity.
* Improves flexibility.
* Supports interchangeable implementations.
* Simplifies testing.
* Reduces direct dependencies.

### 🖆 Important Consideration

Abstraction should hide complexity, not create unnecessary layers.

An abstraction that has only one trivial implementation and no meaningful design benefit may make the system harder to understand.

# 🗁 Encapsulation

### 🖆 What Is Encapsulation?

Encapsulation combines data and the operations that manage that data within a unit while controlling access to its internal state.

It prevents external components from modifying internal data in ways that violate the object's rules.

### 🖆 Example Without Encapsulation

```typescript
class BankAccount {
  balance = 1000;
}

const account = new BankAccount();

account.balance = -5000;
```

The balance can be changed without validation.

### 🖆 Example With Encapsulation

```typescript
class BankAccount {
  private balance: number;

  constructor(initialBalance: number) {
    if (initialBalance < 0) {
      throw new Error("Invalid initial balance");
    }

    this.balance = initialBalance;
  }

  deposit(amount: number): void {
    if (amount <= 0) {
      throw new Error("Deposit must be positive");
    }

    this.balance += amount;
  }

  withdraw(amount: number): void {
    if (amount <= 0 || amount > this.balance) {
      throw new Error("Invalid withdrawal");
    }

    this.balance -= amount;
  }

  getBalance(): number {
    return this.balance;
  }
}
```

The internal balance is protected by controlled operations.

### 🖆 Benefits

* Protects object invariants.
* Controls state modification.
* Reduces accidental misuse.
* Improves maintainability.
* Keeps business rules near the data they protect.

### 🖆 Encapsulation vs. Abstraction

| Concept | Primary Focus |
|---|---|
| Abstraction | Hiding unnecessary implementation details |
| Encapsulation | Protecting internal state and controlling access |

They are related but solve different design problems.

# 🗁 Modularity

### 🖆 What Is Modularity?

Modularity is the practice of dividing a software system into smaller, independent, well-defined components.

Each module should have a clear responsibility and a controlled interface.

### 🖆 Example Project Structure

```text
src/
├── auth/
│   ├── auth.controller.ts
│   ├── auth.service.ts
│   └── auth.repository.ts
├── users/
│   ├── user.controller.ts
│   ├── user.service.ts
│   └── user.repository.ts
├── payments/
│   ├── payment.controller.ts
│   ├── payment.service.ts
│   └── payment.gateway.ts
└── shared/
    ├── errors/
    └── utilities/
```

Each module represents a distinct functional area.

### 🖆 Characteristics of Good Modules

* Clear responsibilities.
* Well-defined interfaces.
* Minimal unnecessary dependencies.
* High internal cohesion.
* Controlled access to internal details.
* Independent testability.

### 🖆 Benefits

* Easier development.
* Improved collaboration.
* Better test organization.
* Easier debugging.
* Reduced change impact.
* Improved reuse where appropriate.

### 🖆 Avoid Excessive Modularity

Creating a separate module for every small operation can introduce unnecessary complexity.

Modules should represent meaningful boundaries.

# 🗁 Loose Coupling

### 🖆 What Is Coupling?

Coupling describes the degree of dependency between software components.

Highly coupled components depend heavily on one another's implementation details.

Loosely coupled components interact through stable contracts and have fewer assumptions about each other's internals.

### 🖆 Example of Tight Coupling

```typescript
class OrderService {
  private paymentGateway = new StripeGateway();

  async checkout(order: Order) {
    return this.paymentGateway.charge(
      order.total,
      "USD"
    );
  }
}
```

The service directly creates and depends on a specific payment implementation.

Replacing the provider requires modifying the service.

### 🖆 Example of Loose Coupling

```typescript
class OrderService {
  constructor(
    private readonly paymentGateway: PaymentGateway
  ) {}

  async checkout(order: Order) {
    return this.paymentGateway.charge(
      order.total,
      "USD"
    );
  }
}
```

Now the implementation can be supplied externally.

### 🖆 Benefits

* Easier replacement of implementations.
* Better unit testing.
* Reduced change propagation.
* Improved extensibility.
* Easier integration.

### 🖆 Coupling Is Not Always Bad

Components must communicate to perform useful work.

The goal is not to eliminate coupling, but to manage it through appropriate boundaries and stable contracts.

# 🗁 High Cohesion

### 🖆 What Is Cohesion?

Cohesion describes how closely related the responsibilities within a module are.

A highly cohesive module focuses on one meaningful area of functionality.

### 🖆 Example of Low Cohesion

```typescript
class ApplicationManager {
  createUser() {}
  generateInvoice() {}
  sendEmail() {}
  resizeImage() {}
  calculateTax() {}
  connectDatabase() {}
}
```

The class contains unrelated responsibilities.

### 🖆 Example of High Cohesion

```typescript
class InvoiceService {
  generateInvoice() {}
  calculateInvoiceTotal() {}
  applyInvoiceDiscount() {}
}
```

The methods are related to invoice management.

### 🖆 Benefits

* Better readability.
* Clearer module responsibilities.
* Easier testing.
* More predictable changes.
* Better maintainability.

### 🖆 Cohesion and Coupling Together

A common design goal is:

* High cohesion within modules.
* Low unnecessary coupling between modules.

```mermaid id="q4pq8d"
flowchart TD
    A["Good Module Design"] --> B["High Cohesion"]
    A --> C["Low Unnecessary Coupling"]
    B --> D["Related Responsibilities Stay Together"]
    C --> E["Modules Depend on Stable Contracts"]
    D --> F["Maintainable System"]
    E --> F
```

# 🗁 Composition Over Inheritance

### 🖆 What Is Composition?

Composition builds complex behavior by combining smaller objects or components.

Instead of inheriting all behavior from a parent class, an object receives or contains the capabilities it needs.

### 🖆 Inheritance Example

```typescript
class Vehicle {
  move() {}
}

class ElectricCar extends Vehicle {
  chargeBattery() {}
}

class FuelCar extends Vehicle {
  refuel() {}
}
```

Inheritance may become difficult when capabilities overlap or the hierarchy becomes complicated.

### 🖆 Composition Example

```typescript
interface Engine {
  start(): void;
}

interface EnergySource {
  supplyEnergy(): void;
}

class ElectricEngine implements Engine {
  start() {}
}

class Battery implements EnergySource {
  supplyEnergy() {}
}

class Car {
  constructor(
    private readonly engine: Engine,
    private readonly energySource: EnergySource
  ) {}

  drive() {
    this.energySource.supplyEnergy();
    this.engine.start();
  }
}
```

The car receives its required capabilities through composition.

### 🖆 Benefits

* More flexible behavior.
* Reduced inheritance hierarchy complexity.
* Easier testing.
* Better component reuse.
* Runtime implementation replacement.

### 🖆 When Inheritance Is Appropriate

Inheritance can be useful when a genuine subtype relationship exists and the child can safely fulfill the parent's contract.

Avoid using inheritance merely to reuse a few methods.

# 🗁 DRY Principle

### 🖆 What Is DRY?

DRY stands for Don't Repeat Yourself.

The principle encourages developers to reduce duplicated knowledge and maintain each important piece of logic in an appropriate authoritative location.

### 🖆 Example of Duplication

```typescript
function calculateRegularPrice(price: number) {
  return price + price * 0.15;
}

function calculatePremiumPrice(price: number) {
  return price + price * 0.15;
}
```

The tax calculation is duplicated.

### 🖆 Improved Example

```typescript
function addTax(
  price: number,
  taxRate: number
): number {
  return price + price * taxRate;
}

function calculateRegularPrice(price: number) {
  return addTax(price, 0.15);
}

function calculatePremiumPrice(price: number) {
  return addTax(price, 0.15);
}
```

The calculation now has a single implementation.

### 🖆 Benefits

* Reduced maintenance effort.
* Fewer inconsistent implementations.
* Easier bug fixes.
* Better reuse.

### 🖆 Important Distinction

Not all similar code represents duplicated knowledge.

Two pieces of code may look alike but represent different business rules that are expected to evolve independently.

Prematurely combining them can create unnecessary coupling.

DRY is primarily about avoiding duplicated knowledge, not eliminating every repeated line.

# 🗁 KISS Principle

### 🖆 What Is KISS?

KISS stands for Keep It Simple, Stupid.

It encourages developers to prefer straightforward solutions over unnecessarily complicated designs.

### 🖆 Example of Unnecessary Complexity

```typescript
function getStatus(value: number): string {
  const result = ((value > 0) ? true : false)
    ? "active"
    : "inactive";

  return result;
}
```

### 🖆 Simplified Example

```typescript
function getStatus(value: number): string {
  return value > 0 ? "active" : "inactive";
}
```

The simpler implementation is easier to understand.

### 🖆 Benefits

* Better readability.
* Easier debugging.
* Reduced cognitive load.
* Lower maintenance cost.
* Fewer unnecessary abstractions.

### 🖆 Simplicity Does Not Mean Oversimplification

Complex domains sometimes require complex implementations.

The goal is to avoid complexity that does not provide meaningful value.

# 🗁 YAGNI Principle

### 🖆 What Is YAGNI?

YAGNI stands for You Aren't Gonna Need It.

It advises developers not to implement speculative functionality until there is a real requirement.

### 🖆 Example of Violating YAGNI

A project currently supports email notifications.

A developer decides to build an entire notification platform with:

* Email.
* SMS.
* Push notifications.
* Multiple third-party integrations.
* User-defined notification workflows.
* Custom delivery rules.

However, the product only requires email notifications.

This introduces unnecessary development and maintenance costs.

### 🖆 Better Approach

Implement the required functionality using a design that does not unnecessarily prevent future extension.

Add additional capabilities when actual requirements justify them.

### 🖆 Benefits

* Less unnecessary code.
* Faster delivery.
* Lower maintenance cost.
* Reduced speculative complexity.

### 🖆 YAGNI vs. Extensibility

YAGNI does not mean ignoring future design considerations.

It means avoiding expensive features that are not currently justified.

# 🗁 Principle of Least Astonishment

### 🖆 What Is the Principle of Least Astonishment?

The Principle of Least Astonishment states that software behavior should match reasonable user and developer expectations.

An interface should behave in a predictable and unsurprising way.

### 🖆 Example

A function named:

```typescript
function calculateTotal(items: Item[]): number
```

should calculate a total, not unexpectedly send an email or modify a database record.

### 🖆 Good Practices

* Use descriptive names.
* Follow established conventions.
* Avoid unexpected side effects.
* Keep APIs predictable.
* Use consistent error behavior.
* Avoid surprising defaults.

### 🖆 Benefits

* Easier onboarding.
* Better usability.
* Reduced integration mistakes.
* More predictable maintenance.

# 🗁 Fail-Fast Design

### 🖆 What Is Fail-Fast?

Fail-fast design detects invalid conditions as early as possible and reports them clearly.

Instead of allowing invalid state to propagate through the application, the system rejects it near its source.

### 🖆 Example

```typescript
function createUser(email: string) {
  if (!email.includes("@")) {
    throw new Error("Invalid email address");
  }

  return {
    email
  };
}
```

The function validates its input before creating the user.

### 🖆 Fail-Fast Workflow

```mermaid id="8n6zce"
flowchart TD
    A["Receive Input"] --> B["Validate Input"]
    B --> C{"Valid?"}
    C -->|"No"| D["Return or Raise Clear Error"]
    C -->|"Yes"| E["Execute Operation"]
    E --> F["Return Result"]
```

### 🖆 Benefits

* Errors are easier to locate.
* Invalid states are less likely to spread.
* Debugging becomes simpler.
* Failures become more predictable.

### 🖆 Important Consideration

Fail-fast should be applied according to the context.

For example, an application processing a batch of independent records may collect validation errors and report them together rather than terminating after the first invalid record.

# 🗁 Defensive Programming

### 🖆 What Is Defensive Programming?

Defensive programming involves designing software to handle invalid inputs, unexpected states, and environmental failures safely.

It recognizes that assumptions may be violated at runtime.

### 🖆 Input Validation

Validate data at trust boundaries.

```typescript
function calculateDiscount(
  price: number,
  discount: number
): number {
  if (!Number.isFinite(price) || price < 0) {
    throw new Error("Invalid price");
  }

  if (
    !Number.isFinite(discount) ||
    discount < 0 ||
    discount > 100
  ) {
    throw new Error("Invalid discount");
  }

  return price - price * (discount / 100);
}
```

### 🖆 Null and Undefined Handling

```typescript
function getDisplayName(
  user?: { name?: string }
): string {
  return user?.name?.trim() || "Anonymous";
}
```

### 🖆 Boundary Validation

Validate:

* Numeric ranges.
* String lengths.
* Array sizes.
* Object structure.
* Date ranges.
* Resource identifiers.

### 🖆 External Dependency Handling

External services may fail because of:

* Network problems.
* Timeouts.
* Rate limits.
* Invalid responses.
* Service outages.

Use appropriate timeouts, error handling, retries, and fallback behavior.

### 🖆 Avoid Excessive Defensive Checks

Do not repeat validation everywhere when a trusted boundary already guarantees the required invariant.

Validate at appropriate boundaries and preserve clear contracts between internal components.

# 🗁 Immutability

### 🖆 What Is Immutability?

Immutability means that an object's value cannot be changed after it has been created.

Instead of modifying existing data, operations produce new values.

### 🖆 Mutable Example

```typescript
const user = {
  name: "Alex",
  role: "user"
};

user.role = "admin";
```

The original object changes.

### 🖆 Immutable Update

```typescript
const user = {
  name: "Alex",
  role: "user"
};

const updatedUser = {
  ...user,
  role: "admin"
};
```

A new object is created while the original remains unchanged.

### 🖆 Benefits

* Predictable state changes.
* Easier reasoning.
* Reduced accidental mutation.
* Better compatibility with functional programming.
* Simpler state management in many applications.

### 🖆 Important Consideration

JavaScript's `const` prevents reassignment of a variable binding, not mutation of the object referenced by that variable.

Deep immutability may require additional techniques or libraries.

# 🗁 Explicitness Over Implicit Behavior

### 🖆 What Is Explicitness?

Explicit software communicates its behavior clearly through names, parameters, return types, configuration, and interfaces.

It avoids relying on hidden assumptions.

### 🖆 Implicit Example

```typescript
function createOrder(data: any) {
  return process(data);
}
```

The expected structure and behavior are unclear.

### 🖆 Explicit Example

```typescript
interface CreateOrderInput {
  customerId: string;
  productIds: string[];
  currency: "USD" | "EUR";
}

function createOrder(
  input: CreateOrderInput
): Promise<Order> {
  return processOrder(input);
}
```

The function's contract is easier to understand.

### 🖆 Benefits

* Clearer APIs.
* Better type safety.
* Easier code review.
* Fewer hidden assumptions.
* Better developer experience.

# 🗁 Design by Contract

### 🖆 What Is Design by Contract?

Design by Contract describes software components through explicit conditions that define how they should be used and what they guarantee.

A contract commonly includes:

* Preconditions.
* Postconditions.
* Invariants.

### 🖆 Preconditions

Conditions that must be true before an operation executes.

Example:

```typescript
function withdraw(amount: number) {
  if (amount <= 0) {
    throw new Error("Amount must be positive");
  }
}
```

### 🖆 Postconditions

Conditions that should be true after a successful operation.

For example, after a successful withdrawal:

* The account balance is reduced by the withdrawal amount.
* The resulting balance is not negative.

### 🖆 Invariants

Conditions that must remain true throughout an object's valid lifecycle.

Example:

```typescript
class BankAccount {
  private balance = 0;

  deposit(amount: number) {
    if (amount <= 0) {
      throw new Error("Invalid amount");
    }

    this.balance += amount;
  }

  getBalance() {
    return this.balance;
  }
}
```

The account maintains the invariant that its balance cannot become negative through its supported operations.

### 🖆 Benefits

* Clearer component contracts.
* Better validation.
* More predictable behavior.
* Easier testing.
* Fewer invalid states.

# 🗁 Principle of Least Privilege

### 🖆 What Is Least Privilege?

The Principle of Least Privilege requires users, processes, and components to receive only the permissions necessary to perform their responsibilities.

### 🖆 Example

A reporting service that only reads database records should not have permission to delete tables or modify database roles.

### 🖆 Application Areas

* Database permissions.
* Cloud IAM roles.
* API authorization.
* Filesystem permissions.
* Service accounts.
* CI/CD credentials.
* Container capabilities.

### 🖆 Benefits

* Reduced attack surface.
* Limited damage from compromised accounts.
* Better access control.
* Improved operational security.

# 🗁 Occam's Razor in Software Design

### 🖆 What Is Occam's Razor?

Occam's Razor is a reasoning principle that favors simpler explanations when they adequately explain the available evidence.

In software engineering, it can encourage developers to investigate straightforward explanations before introducing unnecessary complexity.

### 🖆 Example

A slow API endpoint might be caused by:

* An unindexed database query.
* An unnecessary network request.
* Excessive serialization.
* A complex algorithm.

Do not immediately assume that the system requires a distributed architecture or a complete rewrite.

Measure the problem and investigate its likely causes.

### 🖆 Important Consideration

The simplest explanation is not automatically correct.

Use evidence, measurements, and technical analysis to select an appropriate solution.

# 🗁 Balancing Engineering Principles

### 🖆 Principles Can Conflict

Software engineering principles are guidelines, not absolute rules.

Applying one principle without considering others can create new problems.

Examples:

| Principle | Potential Conflict |
|---|---|
| DRY | Premature abstraction can increase coupling |
| YAGNI | Excessive avoidance of planning can create expensive redesign |
| Modularity | Too many modules can increase complexity |
| Defensive programming | Excessive checks can duplicate validation |
| Abstraction | Too many layers can obscure behavior |
| Immutability | Copying large structures can increase resource usage |

### 🖆 Engineering Judgment

A good engineer evaluates:

* Current requirements.
* Expected system evolution.
* Operational constraints.
* Performance requirements.
* Security requirements.
* Team capabilities.
* Maintenance costs.

### 🖆 Decision-Making Model

```mermaid id="m3p8hc"
flowchart TD
    A["Identify Engineering Problem"] --> B["Understand Requirements"]
    B --> C["Consider Applicable Principles"]
    C --> D["Evaluate Trade-offs"]
    D --> E["Compare Possible Solutions"]
    E --> F["Select Proportionate Design"]
    F --> G["Implement and Test"]
    G --> H["Review Real-World Results"]
    H --> I{"Solution Effective?"}
    I -->|"No"| D
    I -->|"Yes"| J["Document Important Decisions"]
```

# 🗁 Practical Examples

### 🖆 Example: Building an Authentication Module

Consider an authentication module responsible for user login.

Apply the principles:

**Separation of Concerns**

Separate HTTP request handling, authentication logic, password verification, and persistence.

**Abstraction**

Define a repository interface for user lookup.

**Encapsulation**

Keep sensitive authentication state and implementation details inside appropriate components.

**Modularity**

Place authentication functionality inside a dedicated module.

**Loose Coupling**

Depend on interfaces rather than constructing concrete infrastructure services inside business logic.

**Fail-Fast**

Reject malformed requests and invalid configuration early.

**Defensive Programming**

Handle database failures and malformed external responses.

**Least Privilege**

Give the authentication service only the permissions it requires.

### 🖆 Example Architecture

```mermaid id="d3q5fg"
flowchart TD
    A["HTTP Request"] --> B["Authentication Controller"]
    B --> C["Authentication Service"]
    C --> D["Password Hasher"]
    C --> E["User Repository Interface"]
    E --> F["Database Repository"]
    C --> G["Token Service"]
    C --> H["Authentication Result"]
    H --> I["HTTP Response"]
```

The architecture separates responsibilities while allowing the application to depend on stable contracts.

# 🗁 Common Mistakes

### 🖆 Applying Principles Mechanically

Developers sometimes apply a principle without understanding the problem it is intended to solve.

**Better approach:** Understand the motivation and evaluate whether the principle fits the context.

### 🖆 Creating Too Many Abstractions

Every operation is wrapped in multiple interfaces and classes.

**Better approach:** Introduce abstractions when they provide meaningful flexibility, isolation, or clarity.

### 🖆 Overusing Inheritance

Large inheritance hierarchies make behavior difficult to understand.

**Better approach:** Prefer composition when combining independent capabilities.

### 🖆 Confusing DRY with Code Elimination

Similar-looking code is forced into a common abstraction even when the underlying business rules differ.

**Better approach:** Identify duplicated knowledge before introducing shared implementations.

### 🖆 Overengineering for Future Requirements

Features are implemented before they are justified.

**Better approach:** Follow YAGNI while keeping reasonable extension points.

### 🖆 Excessive Defensive Programming

The same internal assumptions are validated repeatedly throughout trusted code.

**Better approach:** Validate at boundaries and use explicit contracts.

### 🖆 Ignoring Trade-offs

A principle is treated as more important than actual system requirements.

**Better approach:** Evaluate correctness, performance, security, maintainability, and complexity together.

# 🗁 Best Practices Checklist

### 🖆 Design

* [ ] Separate unrelated responsibilities.
* [ ] Use meaningful abstractions.
* [ ] Encapsulate internal state.
* [ ] Organize code into cohesive modules.
* [ ] Reduce unnecessary coupling.
* [ ] Prefer composition when appropriate.

### 🖆 Implementation

* [ ] Avoid duplicated business knowledge.
* [ ] Prefer simple solutions.
* [ ] Avoid speculative features.
* [ ] Use explicit interfaces and contracts.
* [ ] Validate untrusted input.
* [ ] Detect invalid conditions early.
* [ ] Protect important invariants.

### 🖆 Security

* [ ] Apply least privilege.
* [ ] Validate trust boundaries.
* [ ] Protect sensitive data.
* [ ] Handle external dependency failures.
* [ ] Avoid unsafe assumptions.

### 🖆 Maintenance

* [ ] Keep modules focused.
* [ ] Use meaningful names.
* [ ] Test important behavior.
* [ ] Document significant design decisions.
* [ ] Review trade-offs as requirements evolve.

# 🗁 Knowledge Check

### 🖆 Questions

1. What are software engineering principles?
2. What is separation of concerns?
3. How does abstraction differ from encapsulation?
4. What is modularity?
5. What is the difference between coupling and cohesion?
6. Why is high cohesion desirable?
7. What does composition over inheritance mean?
8. What does DRY actually aim to eliminate?
9. What is the KISS principle?
10. What does YAGNI discourage?
11. What is the Principle of Least Astonishment?
12. What does fail-fast design accomplish?
13. What is defensive programming?
14. What is immutability?
15. What are preconditions, postconditions, and invariants?
16. What is the Principle of Least Privilege?
17. Why can blindly applying DRY create problems?
18. How should engineers resolve conflicts between principles?

### 🖆 Practical Exercises

**Exercise: Identify Design Problems**

Inspect a class that handles authentication, database operations, email delivery, and HTTP responses.

Identify violations of separation of concerns, cohesion, and coupling principles.

Propose a better design.

**Exercise: Refactor Tight Coupling**

Replace a concrete payment provider dependency with a suitable abstraction.

Write tests using a fake implementation.

**Exercise: Apply DRY Carefully**

Find duplicated logic in a small project.

Determine whether the duplicated code represents the same business rule before extracting a shared function.

**Exercise: Simplify Complex Code**

Select an unnecessarily complicated function.

Refactor it using KISS while preserving behavior.

**Exercise: Apply Fail-Fast Design**

Create a function that accepts user input.

Validate its preconditions and return meaningful errors for invalid input.

**Exercise: Design by Contract**

Choose a bank account, shopping cart, or inventory component.

Define its preconditions, postconditions, and invariants.

**Exercise: Evaluate Trade-offs**

Design a notification system.

Explain which engineering principles influence your architecture and where applying them too aggressively could introduce complexity.

# 🗁 Key Takeaways

* Software engineering principles provide a foundation for building maintainable systems.
* Separation of concerns keeps unrelated responsibilities independent.
* Abstraction hides unnecessary implementation details.
* Encapsulation protects internal state and invariants.
* Modularity divides systems into meaningful components.
* Loose coupling reduces unnecessary dependencies.
* High cohesion keeps related responsibilities together.
* Composition provides flexible alternatives to inheritance.
* DRY prevents duplicated knowledge.
* KISS encourages understandable solutions.
* YAGNI discourages speculative implementation.
* Fail-fast design detects invalid conditions early.
* Defensive programming handles unexpected inputs and failures safely.
* Immutability makes state changes more predictable.
* Design by Contract defines component expectations.
* Least privilege limits unnecessary access.
* Engineering principles must be applied with judgment and awareness of trade-offs.

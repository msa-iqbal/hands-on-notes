# Liskov Substitution Principle (LSP)

The Liskov Substitution Principle (LSP) is the third principle of SOLID. It states:

> Objects of a superclass should be replaceable with objects of its subclasses without altering the correctness of the program.

The principle focuses on behavioral compatibility between abstractions and their implementations.

A subtype must honor the expectations established by its parent type or interface. It should not introduce unexpected restrictions, violate promised behavior, or produce incompatible results.

LSP helps developers build reliable inheritance hierarchies and interchangeable implementations.

# 🗁 Understanding Substitutability

Substitutability means that an implementation can replace another implementation without requiring changes to the code that uses it.

Consider a payment system with a common payment contract.

```typescript
interface PaymentMethod {
  pay(amount: number): boolean;
}

class CardPayment implements PaymentMethod {
  pay(amount: number): boolean {
    console.log(`Card payment: ${amount}`);
    return true;
  }
}

class WalletPayment implements PaymentMethod {
  pay(amount: number): boolean {
    console.log(`Wallet payment: ${amount}`);
    return true;
  }
}
```

Both implementations satisfy the `PaymentMethod` contract.

A service can use either implementation:

```typescript
class CheckoutService {
  constructor(
    private readonly paymentMethod: PaymentMethod
  ) {}

  checkout(amount: number): boolean {
    return this.paymentMethod.pay(amount);
  }
}
```

Usage:

```typescript
const cardCheckout = new CheckoutService(
  new CardPayment()
);

const walletCheckout = new CheckoutService(
  new WalletPayment()
);

cardCheckout.checkout(500);
walletCheckout.checkout(500);
```

The checkout service does not need to know which payment implementation it receives.

This is substitutability: both implementations can be used through the same contract.

# 🗁 A Common LSP Violation

Consider a basic bird hierarchy.

```javascript
class Bird {
  fly() {
    console.log("Bird is flying");
  }
}

class Sparrow extends Bird {
  fly() {
    console.log("Sparrow is flying");
  }
}

class Penguin extends Bird {
  fly() {
    throw new Error("Penguins cannot fly");
  }
}
```

The design assumes every bird can fly.

However, penguins cannot fly. The `Penguin` implementation cannot honor the behavior promised by the parent class.

A function that expects every `Bird` to fly may fail:

```javascript
function makeBirdFly(bird) {
  bird.fly();
}

makeBirdFly(new Sparrow());
makeBirdFly(new Penguin());
```

The second call throws an exception.

The problem is not the penguin. The problem is that the abstraction promises behavior that is not valid for every subtype.

# 🗁 Refactoring Toward LSP

Separate the general bird concept from the ability to fly.

```javascript
class Bird {
  eat() {
    console.log("Bird is eating");
  }
}

class FlyingBird extends Bird {
  fly() {
    console.log("Bird is flying");
  }
}

class Sparrow extends FlyingBird {
  fly() {
    console.log("Sparrow is flying");
  }
}

class Penguin extends Bird {
  swim() {
    console.log("Penguin is swimming");
  }
}
```

Now each class inherits only behavior it can legitimately support.

A function that requires flying behavior can explicitly accept a flying bird.

```javascript
function makeBirdFly(bird) {
  bird.fly();
}

makeBirdFly(new Sparrow());
```

The `Penguin` is not passed to this function because it does not provide the required capability.

This design aligns the abstraction with the actual behavior of its implementations.

# 🗁 Behavioral Contracts

LSP is fundamentally about contracts.

A contract defines what callers can expect from a component.

It includes:

* Preconditions.
* Postconditions.
* Invariants.
* Exceptions and failure behavior.
* State changes.
* Observable side effects.

A subtype must preserve the behavioral expectations of its parent abstraction.

# 🗁 Preconditions and Postconditions

Preconditions describe what must be true before an operation executes.

Postconditions describe what must be true after the operation completes successfully.

LSP places important constraints on how subtypes change these conditions.

**Preconditions**

A subtype should not strengthen the preconditions of its parent operation.

If the parent accepts a certain range of valid inputs, a subtype should not arbitrarily accept a narrower range.

**Postconditions**

A subtype should not weaken the postconditions of its parent operation.

If the parent promises a valid result, a subtype must preserve that promise.

Example:

```typescript
class Document {
  save(content: string): boolean {
    if (content.length === 0) {
      return false;
    }

    return true;
  }
}

class StrictDocument extends Document {
  save(content: string): boolean {
    if (content.length < 100) {
      return false;
    }

    return true;
  }
}
```

The subtype introduces a stricter requirement: content must contain at least 100 characters.

A caller that validly uses the original `Document` with 20 characters may now fail when given a `StrictDocument`.

This violates substitutability because the subtype strengthens the precondition.

# 🗁 Invariants

An invariant is a condition that must remain true throughout the lifetime of an object or during its valid operations.

A subtype should preserve the invariants expected by its parent abstraction.

For example, consider a bank account:

* The account balance must remain non-negative.
* Withdrawals must follow the account's permitted rules.
* Deposits must update the balance correctly.

A subtype that allows invalid balances may violate the contract of the original account.

Invariants are especially important when designing domain models and stateful objects.

# 🗁 Exception and Failure Behavior

A subtype should not unexpectedly introduce failures that callers cannot reasonably anticipate from the parent contract.

For example, if a storage abstraction promises that valid writes are supported, an implementation that always throws an unsupported-operation exception is not a valid replacement.

Failure behavior must be part of the abstraction's contract.

Expected failures can be represented explicitly through:

* Exceptions.
* Result types.
* Error objects.
* Status values.
* Documented failure conditions.

# 🗁 LSP and the Rectangle-Square Problem

A classic example of LSP involves the relationship between rectangles and squares.

Mathematically, a square is a special kind of rectangle.

However, representing a square as a mutable rectangle subtype can violate behavioral expectations.

Consider:

```javascript
class Rectangle {
  constructor(width, height) {
    this.width = width;
    this.height = height;
  }

  setWidth(width) {
    this.width = width;
  }

  setHeight(height) {
    this.height = height;
  }

  getArea() {
    return this.width * this.height;
  }
}

class Square extends Rectangle {
  setWidth(width) {
    this.width = width;
    this.height = width;
  }

  setHeight(height) {
    this.width = height;
    this.height = height;
  }
}
```

A caller may expect width and height to be independently configurable.

```javascript
function resizeRectangle(rectangle) {
  rectangle.setWidth(10);
  rectangle.setHeight(5);

  return rectangle.getArea();
}

const rectangle = new Rectangle(2, 3);
const square = new Square(2, 2);

console.log(resizeRectangle(rectangle)); // 50
console.log(resizeRectangle(square));    // 25
```

The square does not preserve the behavior expected by the function.

The mathematical relationship between the shapes does not guarantee that their mutable object representations are behaviorally substitutable.

A better design may use separate classes implementing a common shape contract.

```typescript
interface Shape {
  getArea(): number;
}

class Rectangle implements Shape {
  constructor(
    private readonly width: number,
    private readonly height: number
  ) {}

  getArea(): number {
    return this.width * this.height;
  }
}

class Square implements Shape {
  constructor(
    private readonly side: number
  ) {}

  getArea(): number {
    return this.side * this.side;
  }
}
```

Both shapes can be used wherever a `Shape` is expected.

# 🗁 LSP and Interface-Based Design

LSP applies to interfaces as well as class inheritance.

Implementing an interface does not automatically guarantee behavioral compatibility.

Consider:

```typescript
interface FileStorage {
  save(filename: string, content: string): void;
  read(filename: string): string;
  delete(filename: string): void;
}
```

A read-only storage implementation might be forced to implement operations it cannot support.

```typescript
class ReadOnlyStorage implements FileStorage {
  save(filename: string, content: string): void {
    throw new Error("Read-only storage");
  }

  read(filename: string): string {
    return "File content";
  }

  delete(filename: string): void {
    throw new Error("Read-only storage");
  }
}
```

Although this class satisfies the TypeScript interface, it does not honor the behavioral expectations implied by the contract.

This problem also relates to the Interface Segregation Principle.

A more suitable design separates capabilities.

```typescript
interface ReadableStorage {
  read(filename: string): string;
}

interface WritableStorage {
  save(filename: string, content: string): void;
}

interface DeletableStorage {
  delete(filename: string): void;
}
```

A read-only implementation can now implement only `ReadableStorage`.

# 🗁 Covariance and Contravariance

LSP is closely related to type-system concepts such as covariance and contravariance.

These concepts describe how input and output types behave when substituting one type for another.

**Covariance**

A subtype can return a more specific type than the parent contract, when the language's type rules permit it.

**Contravariance**

A subtype can accept a more general input type than the parent contract, when the language's type rules permit it.

These relationships support substitutability by ensuring that implementations do not unexpectedly narrow accepted inputs or broaden returned results beyond the expected contract.

The exact rules depend on the programming language and its type system.

# 🗁 LSP in JavaScript

JavaScript does not enforce interface contracts at compile time, but LSP still applies.

Developers must ensure that objects follow the expected behavior.

```javascript
function processPayment(paymentMethod, amount) {
  if (typeof paymentMethod.pay !== "function") {
    throw new TypeError("Invalid payment method");
  }

  return paymentMethod.pay(amount);
}

const cardPayment = {
  pay(amount) {
    return {
      success: true,
      amount
    };
  }
};

const walletPayment = {
  pay(amount) {
    return {
      success: true,
      amount
    };
  }
};

processPayment(cardPayment, 500);
processPayment(walletPayment, 500);
```

Both objects provide the required operation and compatible results.

In larger JavaScript applications, runtime validation and automated tests can help enforce these contracts.

# 🗁 LSP and Unit Testing

LSP-oriented tests should verify that every implementation satisfies the expectations of its abstraction.

For example:

```typescript
interface PaymentMethod {
  pay(amount: number): boolean;
}

class CardPayment implements PaymentMethod {
  pay(amount: number): boolean {
    return amount > 0;
  }
}

class WalletPayment implements PaymentMethod {
  pay(amount: number): boolean {
    return amount > 0;
  }
}
```

A reusable contract test can verify both implementations.

```typescript
import { describe, it, expect } from "vitest";

function paymentContract(
  name: string,
  createPayment: () => PaymentMethod
) {
  describe(`${name} contract`, () => {
    it("accepts a valid positive amount", () => {
      const payment = createPayment();

      expect(payment.pay(100)).toBe(true);
    });

    it("rejects a non-positive amount", () => {
      const payment = createPayment();

      expect(payment.pay(0)).toBe(false);
    });
  });
}

paymentContract("CardPayment", () => new CardPayment());
paymentContract("WalletPayment", () => new WalletPayment());
```

Contract tests help detect implementations that behave differently from what callers expect.

# 🗁 LSP in Software Architecture

LSP is important wherever an architecture supports interchangeable implementations.

Examples include:

| Architecture area | Substitutability requirement |
|---|---|
| Repository pattern | Different repositories honor the same data-access contract |
| Payment gateways | Providers follow consistent payment behavior |
| Storage systems | Storage implementations preserve read/write guarantees |
| Notification services | Providers honor delivery and failure contracts |
| Authentication providers | Implementations preserve authentication expectations |
| Cache implementations | Cache providers follow the expected retrieval and expiration behavior |

The abstraction should describe behavior, not merely method names.

# 🗁 Common LSP Violations

**Throwing unsupported-operation exceptions**

An implementation inherits or implements operations it cannot meaningfully support.

**Strengthening preconditions**

A subtype accepts fewer valid inputs than the original contract.

**Weakening postconditions**

A subtype fails to guarantee results promised by the parent.

**Breaking invariants**

An implementation allows states that the abstraction promises to prevent.

**Changing expected side effects**

An implementation unexpectedly modifies unrelated data or state.

**Returning incompatible results**

An implementation returns values that violate the meaning or guarantees of the original contract.

**Using inheritance based only on domain terminology**

Two concepts may be related in the real world without being behaviorally substitutable in software.

# 🗁 Practical Refactoring Workflow

Use this workflow when reviewing inheritance or interface implementations.

```mermaid id="p8s1xq"
flowchart TD
    A["Identify an Abstraction"] --> B["Document Its Behavioral Contract"]
    B --> C["Inspect Each Implementation"]
    C --> D["Check Preconditions"]
    D --> E["Check Postconditions"]
    E --> F["Check Invariants and Side Effects"]
    F --> G{"Does Every Implementation Honor the Contract?"}
    G -->|No| H["Redesign the Abstraction or Implementation"]
    H --> B
    G -->|Yes| I["Run Shared Contract Tests"]
    I --> J["Verify Substitutability"]
```

# 🗁 Practical Exercise

Design a storage system with the following requirements:

* Support local file storage.
* Support cloud object storage.
* Support read-only storage.
* Allow application services to use compatible storage implementations.

Complete these tasks:

1. Define the expected storage behavior.
2. Identify the capabilities required by the application.
3. Create a local storage implementation.
4. Create a cloud storage implementation.
5. Create a read-only storage implementation.
6. Identify operations that read-only storage cannot support.
7. Refine the interfaces to represent separate capabilities.
8. Ensure each implementation honors its contract.
9. Write shared contract tests.
10. Verify that application services can use compatible implementations without special-case logic.

# 🗁 LSP Review Checklist

* [ ] Does each subtype preserve the behavior of its abstraction?
* [ ] Does an implementation accept the inputs promised by its contract?
* [ ] Does it preserve the expected postconditions?
* [ ] Does it maintain required invariants?
* [ ] Does it avoid unexpected exceptions?
* [ ] Does it preserve expected side effects?
* [ ] Can callers replace one implementation with another?
* [ ] Are unsupported capabilities represented through appropriate abstractions?
* [ ] Are shared contract tests available?
* [ ] Is inheritance based on behavioral compatibility rather than naming alone?

# 🗁 Knowledge Check

1. What does the Liskov Substitution Principle guarantee?
2. What is behavioral substitutability?
3. Why does the penguin example violate LSP?
4. What is the difference between a precondition and a postcondition?
5. Why should a subtype not strengthen preconditions?
6. What is an invariant?
7. Why can implementing an interface still violate LSP?
8. How does the rectangle-square problem demonstrate behavioral incompatibility?
9. What are contract tests?
10. How does LSP support extensible software architecture?

# 🗁 Key Takeaways

* LSP requires implementations to preserve the behavioral expectations of their abstractions.
* Substitutability is about correctness, not simply matching method signatures.
* Subtypes should not strengthen preconditions or weaken postconditions.
* Invariants, exceptions, side effects, and state changes are part of behavioral contracts.
* Inheritance should represent genuine behavioral compatibility.
* Interfaces also require behavioral discipline.
* Shared contract tests help verify interchangeable implementations.
* A well-designed abstraction describes capabilities that its implementations can consistently support.

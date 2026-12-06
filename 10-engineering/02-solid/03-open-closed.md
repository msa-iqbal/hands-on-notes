# Open/Closed Principle (OCP)

The Open/Closed Principle (OCP) is the second principle of SOLID. It states:

> Software entities should be open for extension but closed for modification.

The principle encourages developers to design components that can support new behavior without repeatedly modifying their existing, stable implementation.

Instead of changing a component every time a new requirement appears, developers should introduce suitable extension mechanisms such as interfaces, composition, polymorphism, callbacks, or configuration.

OCP helps software evolve while reducing the risk of breaking existing functionality.

# 🗁 Understanding Open for Extension

A component is open for extension when its behavior can be expanded to support new requirements.

For example, an application initially supports credit card payments. Later, it needs to support:

* Debit card payments.
* Digital wallet payments.
* Bank transfers.
* Mobile payments.

An extensible payment system should allow these payment methods to be introduced without rewriting the central order-processing workflow.

Extension can be achieved through:

* Interfaces and implementations.
* Inheritance and polymorphism.
* Composition.
* Strategy objects.
* Plugin systems.
* Event handlers.
* Configuration-driven behavior.

The appropriate mechanism depends on the application's requirements.

# 🗁 Understanding Closed for Modification

Closed for modification does not mean existing code can never change.

Software must still evolve when requirements, defects, or architectural needs demand changes.

Instead, OCP encourages protecting stable components from unnecessary modifications whenever new behavior can be introduced through an existing extension point.

For example, adding a new payment provider should not require changing a well-tested checkout service if that service already works with a suitable payment abstraction.

# 🗁 Violating the Open/Closed Principle

Consider a payment processor that uses conditional statements to select a payment method.

```javascript
class PaymentProcessor {
  processPayment(type, amount) {
    if (type === "card") {
      console.log(`Processing card payment: ${amount}`);
    } else if (type === "wallet") {
      console.log(`Processing wallet payment: ${amount}`);
    } else if (type === "bank") {
      console.log(`Processing bank transfer: ${amount}`);
    } else {
      throw new Error("Unsupported payment method");
    }
  }
}
```

Every new payment method requires modifying the existing `PaymentProcessor` class.

As payment methods increase, the class accumulates more conditional branches.

This can lead to:

* Increasing complexity.
* Repeated modifications to stable code.
* Greater regression risk.
* Difficult unit testing.
* Poor separation of payment-specific behavior.

The problem is not that conditional statements are inherently bad. The problem is that this design requires the central processor to know every payment implementation.

# 🗁 Refactoring Toward OCP

Introduce a common payment contract and separate implementations.

```javascript
class CardPayment {
  pay(amount) {
    console.log(`Processing card payment: ${amount}`);
  }
}

class WalletPayment {
  pay(amount) {
    console.log(`Processing wallet payment: ${amount}`);
  }
}

class BankTransfer {
  pay(amount) {
    console.log(`Processing bank transfer: ${amount}`);
  }
}

class PaymentProcessor {
  constructor(paymentMethod) {
    this.paymentMethod = paymentMethod;
  }

  processPayment(amount) {
    return this.paymentMethod.pay(amount);
  }
}
```

Usage:

```javascript
const cardPayment = new CardPayment();
const processor = new PaymentProcessor(cardPayment);

processor.processPayment(500);
```

A new payment method can be introduced without changing `PaymentProcessor`.

```javascript
class CryptoPayment {
  pay(amount) {
    console.log(`Processing crypto payment: ${amount}`);
  }
}

const cryptoPayment = new CryptoPayment();
const cryptoProcessor = new PaymentProcessor(cryptoPayment);

cryptoProcessor.processPayment(1000);
```

The processor depends on a consistent behavior contract rather than a list of concrete payment types.

JavaScript uses structural typing at runtime in this example: any object providing the expected `pay()` method can be supplied.

# 🗁 OCP with TypeScript Interfaces

TypeScript can make extension contracts explicit.

```typescript
interface PaymentMethod {
  pay(amount: number): void;
}

class CardPayment implements PaymentMethod {
  pay(amount: number): void {
    console.log(`Card payment: ${amount}`);
  }
}

class WalletPayment implements PaymentMethod {
  pay(amount: number): void {
    console.log(`Wallet payment: ${amount}`);
  }
}

class BankTransfer implements PaymentMethod {
  pay(amount: number): void {
    console.log(`Bank transfer: ${amount}`);
  }
}

class PaymentProcessor {
  constructor(
    private readonly paymentMethod: PaymentMethod
  ) {}

  processPayment(amount: number): void {
    this.paymentMethod.pay(amount);
  }
}
```

Adding another implementation requires satisfying the `PaymentMethod` contract.

The processor does not need to know which implementation it receives.

# 🗁 OCP Through the Strategy Pattern

The Strategy Pattern is a common way to implement OCP.

It defines interchangeable algorithms behind a shared contract.

For example, an application may calculate shipping costs using different strategies.

```typescript
interface ShippingStrategy {
  calculate(weight: number): number;
}

class StandardShipping implements ShippingStrategy {
  calculate(weight: number): number {
    return weight * 5;
  }
}

class ExpressShipping implements ShippingStrategy {
  calculate(weight: number): number {
    return weight * 10;
  }
}

class InternationalShipping implements ShippingStrategy {
  calculate(weight: number): number {
    return weight * 20;
  }
}

class ShippingCalculator {
  constructor(
    private readonly strategy: ShippingStrategy
  ) {}

  calculateCost(weight: number): number {
    return this.strategy.calculate(weight);
  }
}
```

Usage:

```typescript
const shipping = new ShippingCalculator(
  new ExpressShipping()
);

console.log(shipping.calculateCost(3));
```

A new shipping strategy can be added independently, provided it follows the expected contract.

# 🗁 OCP Through Composition

Composition allows a component to receive other objects that provide specific behavior.

This approach avoids creating large inheritance hierarchies.

```javascript
class DiscountCalculator {
  constructor(discountStrategy) {
    this.discountStrategy = discountStrategy;
  }

  calculate(price) {
    return this.discountStrategy.apply(price);
  }
}

const seasonalDiscount = {
  apply(price) {
    return price * 0.8;
  }
};

const loyaltyDiscount = {
  apply(price) {
    return price * 0.9;
  }
};

const calculator = new DiscountCalculator(seasonalDiscount);

console.log(calculator.calculate(1000));
```

The discount behavior can be replaced without modifying the calculator.

# 🗁 OCP in Real-World Applications

OCP is useful in many software domains.

| Application area | Extension example |
|---|---|
| Payment processing | Add another payment provider |
| Authentication | Add OAuth or another identity provider |
| Notifications | Add SMS or push delivery |
| Shipping | Introduce a new delivery strategy |
| Reporting | Add another export format |
| Logging | Add another logging destination |
| File processing | Support another file format |
| Tax calculation | Introduce another jurisdiction's rules |

These examples share a common idea: isolate variable behavior behind a stable contract.

# 🗁 OCP and Conditional Logic

Conditional statements are not automatically violations of OCP.

A simple condition can be the clearest solution when:

* There are only a few stable cases.
* New cases are unlikely.
* The behavior is small and cohesive.
* An abstraction would introduce unnecessary complexity.

For example:

```javascript
function getAccessLevel(role) {
  if (role === "admin") {
    return "full";
  }

  if (role === "user") {
    return "limited";
  }

  return "none";
}
```

There is no need to create a class hierarchy merely to replace this small function.

However, when new cases repeatedly require changes across several locations, a strategy, registry, or plugin-based design may be more suitable.

# 🗁 OCP and the Plugin Architecture

A plugin architecture is a more advanced application of OCP.

The core application defines extension contracts. External or independently developed modules provide implementations.

```mermaid
flowchart TD
    A["Core Application"] --> B["Plugin Contract"]
    B --> C["Plugin Registry"]
    C --> D["Payment Plugin"]
    C --> E["Notification Plugin"]
    C --> F["Reporting Plugin"]
    D --> G["Payment Provider"]
    E --> H["Notification Provider"]
    F --> I["Report Generator"]
```

The core application can support additional plugins without containing the implementation details of every plugin.

Plugin architectures are useful for:

* Content management systems.
* IDE extensions.
* E-commerce platforms.
* Build systems.
* Monitoring platforms.
* Enterprise applications.

They require additional considerations such as plugin discovery, compatibility, versioning, security, and lifecycle management.

# 🗁 OCP and the Other SOLID Principles

OCP works closely with the other SOLID principles.

| Principle | Relationship with OCP |
|---|---|
| SRP | Focused components provide clearer extension boundaries |
| OCP | New behavior is introduced without unnecessary changes to stable code |
| LSP | Replacement implementations must preserve expected behavior |
| ISP | Small contracts make extensions easier to implement |
| DIP | High-level components depend on abstractions that support interchangeable implementations |

For example, a payment system may use:

* SRP to separate payment validation from payment execution.
* ISP to define focused payment capabilities.
* DIP to make the processor depend on an abstraction.
* LSP to ensure each provider behaves correctly.
* OCP to support new payment implementations.

# 🗁 Common OCP Mistakes

**Creating abstractions too early**

Not every component needs an extension interface. Avoid predicting every possible future requirement.

**Using inheritance for everything**

Inheritance can introduce tight coupling and fragile hierarchies. Composition is often more flexible.

**Creating oversized interfaces**

A large interface can make new implementations difficult. Prefer contracts that represent meaningful capabilities.

**Allowing implementations to violate contracts**

An extension that does not preserve expected behavior can break the system even when the code compiles.

**Assuming closed for modification means never changing code**

Existing implementations sometimes need legitimate fixes and redesigns. OCP is a design goal, not a prohibition.

**Building unnecessary plugin infrastructure**

A plugin system can be excessive for a small application with a few stable implementations.

# 🗁 Practical Refactoring Workflow

Use the following workflow to introduce OCP where it provides real value.

```mermaid
flowchart TD
    A["Identify Frequently Changing Behavior"] --> B["Find Stable Responsibilities"]
    B --> C["Define the Extension Contract"]
    C --> D["Extract Existing Implementation"]
    D --> E["Make the Core Depend on the Contract"]
    E --> F["Add a New Implementation"]
    F --> G["Test Existing and New Behavior"]
    G --> H{"Does the Core Need Modification?"}
    H -->|Yes| I["Review the Extension Boundary"]
    H -->|No| J["Verify Compatibility and Maintainability"]
    I --> C
```

# 🗁 Testing OCP-Oriented Designs

Each implementation should be tested independently, and the component that uses the abstraction should be tested with different implementations.

Example using Vitest:

```typescript
import { describe, it, expect, vi } from "vitest";

interface PaymentMethod {
  pay(amount: number): boolean;
}

class PaymentProcessor {
  constructor(
    private readonly paymentMethod: PaymentMethod
  ) {}

  process(amount: number): boolean {
    return this.paymentMethod.pay(amount);
  }
}

describe("PaymentProcessor", () => {
  it("uses the configured payment implementation", () => {
    const paymentMethod: PaymentMethod = {
      pay: vi.fn().mockReturnValue(true)
    };

    const processor = new PaymentProcessor(paymentMethod);

    expect(processor.process(500)).toBe(true);
    expect(paymentMethod.pay).toHaveBeenCalledWith(500);
  });
});
```

This test verifies that the processor delegates payment behavior through the contract.

Additional tests should verify that every real payment implementation honors the same behavioral expectations.

# 🗁 Practical Exercise

Build an extensible notification system.

Initial requirements:

* Support email notifications.
* Support SMS notifications.
* Allow new notification channels to be added.
* Keep the notification coordinator independent of provider-specific implementations.

Complete these tasks:

1. Implement an initial notification coordinator using conditional statements.
2. Identify why adding new channels requires modifying the coordinator.
3. Define a notification delivery contract.
4. Implement email and SMS notification classes.
5. Refactor the coordinator to use the contract.
6. Add a push notification implementation.
7. Verify that the coordinator does not require modification.
8. Write unit tests for each implementation.
9. Test the coordinator with a fake notification implementation.
10. Evaluate whether the abstraction provides enough value to justify its complexity.

# 🗁 OCP Review Checklist

* [ ] Is frequently changing behavior isolated?
* [ ] Does the component depend on a suitable abstraction?
* [ ] Can new implementations be introduced independently?
* [ ] Do implementations follow the expected contract?
* [ ] Are extension points focused and understandable?
* [ ] Does adding a new behavior avoid unnecessary changes to stable code?
* [ ] Are existing behaviors covered by tests?
* [ ] Has unnecessary inheritance been avoided?
* [ ] Is the abstraction justified by actual requirements?
* [ ] Is the design simpler than repeatedly modifying the original component?

# 🗁 Knowledge Check

1. What does open for extension but closed for modification mean?
2. Why can a large conditional statement become difficult to maintain?
3. How can interfaces support OCP?
4. What is the relationship between OCP and the Strategy Pattern?
5. How does composition help introduce new behavior?
6. Are conditional statements always violations of OCP?
7. How does LSP support interchangeable implementations?
8. What is the role of a plugin architecture?
9. Why can premature abstraction be harmful?
10. Does OCP prohibit modifying existing code?

# 🗁 Key Takeaways

* OCP encourages extending behavior without unnecessarily modifying stable components.
* Abstractions provide boundaries between core logic and variable implementations.
* Interfaces, composition, polymorphism, strategies, and plugins can support extensibility.
* Every extension must preserve its expected behavioral contract.
* Conditional logic is not automatically a design problem.
* OCP should be applied where changing requirements justify an extension mechanism.
* Avoid premature abstraction and unnecessary architectural complexity.

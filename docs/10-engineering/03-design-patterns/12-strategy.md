# Strategy Pattern

The **Strategy Pattern** is a behavioral design pattern that defines a family of interchangeable algorithms, encapsulates each algorithm in a separate class or object, and makes them interchangeable at runtime.

Instead of implementing multiple algorithm variations inside a single class using conditional statements, the Strategy Pattern delegates the behavior to separate strategy implementations.

The client or context can select an appropriate strategy without depending on its internal implementation.

# 🗁 Intent

Define a family of algorithms, encapsulate each one, and make them interchangeable independently of the clients that use them.

# 🗁 The Problem

Consider an e-commerce application that supports multiple payment methods:

* Credit card.
* PayPal.
* Bank transfer.
* Mobile payment.
* Digital wallet.

A straightforward implementation might use conditional statements:

```typescript
class PaymentService {
  pay(
    method: string,
    amount: number
  ): void {
    if (method === "card") {
      console.log(`Paying ${amount} using card`);
    } else if (method === "paypal") {
      console.log(`Paying ${amount} using PayPal`);
    } else if (method === "bank") {
      console.log(`Paying ${amount} using bank transfer`);
    } else {
      throw new Error("Unsupported payment method");
    }
  }
}
```

As the application grows, more payment methods introduce additional problems:

* Conditional logic becomes complicated.
* The payment service becomes difficult to maintain.
* Adding new algorithms requires modifying existing code.
* Individual algorithms are difficult to test independently.
* Different parts of the application may duplicate the same logic.

# 🗁 Solution

Define a common strategy interface and implement each algorithm separately.

The context delegates the operation to the selected strategy.

For example:

* `CreditCardPayment` handles card payments.
* `PayPalPayment` handles PayPal payments.
* `BankTransferPayment` handles bank transfers.

The payment service depends on the common interface instead of specific payment implementations.

# 🗁 Structure

The Strategy Pattern contains three primary participants:

* **Strategy:** Defines a common interface for interchangeable algorithms.
* **Concrete Strategy:** Implements a specific algorithm.
* **Context:** Maintains a reference to a strategy and delegates operations to it.

# 🗁 Class Diagram

```mermaid
classDiagram
    class PaymentStrategy {
        <<interface>>
        +pay(amount)
    }

    class CreditCardPayment {
        +pay(amount)
    }

    class PayPalPayment {
        +pay(amount)
    }

    class BankTransferPayment {
        +pay(amount)
    }

    class PaymentContext {
        -strategy: PaymentStrategy
        +setStrategy(strategy)
        +checkout(amount)
    }

    PaymentStrategy <|.. CreditCardPayment
    PaymentStrategy <|.. PayPalPayment
    PaymentStrategy <|.. BankTransferPayment
    PaymentContext o--> PaymentStrategy
```

# 🗁 Execution Flow

```mermaid
sequenceDiagram
    participant Client
    participant Context as PaymentContext
    participant Strategy as PaymentStrategy
    participant Provider as PaymentProvider

    Client->>Context: setStrategy(CreditCardPayment)
    Client->>Context: checkout(amount)
    Context->>Strategy: pay(amount)
    Strategy->>Provider: Process payment
    Provider-->>Strategy: Payment result
    Strategy-->>Context: Result
    Context-->>Client: Checkout result
```

# 🗁 TypeScript Implementation

**Strategy interface**

```typescript
interface PaymentStrategy {
  pay(amount: number): Promise<void>;
}
```

**Credit card strategy**

```typescript
class CreditCardPayment implements PaymentStrategy {
  async pay(amount: number): Promise<void> {
    console.log(`Processing card payment: ${amount}`);

    // Integrate with a payment provider.
  }
}
```

**PayPal strategy**

```typescript
class PayPalPayment implements PaymentStrategy {
  async pay(amount: number): Promise<void> {
    console.log(`Processing PayPal payment: ${amount}`);

    // Integrate with PayPal.
  }
}
```

**Bank transfer strategy**

```typescript
class BankTransferPayment implements PaymentStrategy {
  async pay(amount: number): Promise<void> {
    console.log(`Processing bank transfer: ${amount}`);

    // Integrate with a banking provider.
  }
}
```

**Context**

```typescript
class PaymentContext {
  constructor(
    private strategy: PaymentStrategy
  ) {}

  setStrategy(strategy: PaymentStrategy): void {
    this.strategy = strategy;
  }

  async checkout(amount: number): Promise<void> {
    if (amount <= 0) {
      throw new Error("Payment amount must be positive");
    }

    await this.strategy.pay(amount);
  }
}
```

**Client code**

```typescript
async function main(): Promise<void> {
  const payment = new PaymentContext(
    new CreditCardPayment()
  );

  await payment.checkout(100);

  payment.setStrategy(
    new PayPalPayment()
  );

  await payment.checkout(200);

  payment.setStrategy(
    new BankTransferPayment()
  );

  await payment.checkout(300);
}

main();
```

The context uses the same `checkout()` method for every payment method. Changing the strategy does not require modifying the context.

# 🗁 Strategy Selection at Runtime

Strategies can be selected dynamically based on configuration, user preferences, application requirements, or business rules.

For example:

```typescript
type PaymentMethod = "card" | "paypal" | "bank";

const paymentStrategies: Record<
  PaymentMethod,
  PaymentStrategy
> = {
  card: new CreditCardPayment(),
  paypal: new PayPalPayment(),
  bank: new BankTransferPayment()
};

function createPaymentContext(
  method: PaymentMethod
): PaymentContext {
  return new PaymentContext(
    paymentStrategies[method]
  );
}

const payment = createPaymentContext("paypal");

await payment.checkout(150);
```

In production systems, strategy selection should be validated against trusted configuration and the user's permitted payment options.

# 🗁 Real-World Applications

**Payment processing**

Different payment providers implement the same payment contract.

**Sorting algorithms**

An application can select different sorting algorithms based on dataset size or characteristics.

**Discount calculation**

Different discount policies can be implemented independently:

* Percentage discount.
* Fixed discount.
* Membership discount.
* Seasonal discount.

**Authentication**

Different authentication strategies can be used for:

* Password authentication.
* OAuth authentication.
* Token authentication.
* Certificate authentication.

**Shipping calculation**

Different shipping strategies can calculate delivery costs based on:

* Standard shipping.
* Express shipping.
* International shipping.
* Same-day delivery.

**File compression**

Different compression algorithms can be selected according to the required format or performance characteristics.

# 🗁 Strategy vs Conditional Logic

Consider two approaches.

**Conditional approach**

```typescript
function calculateDiscount(
  type: string,
  price: number
): number {
  switch (type) {
    case "student":
      return price * 0.1;

    case "member":
      return price * 0.2;

    case "premium":
      return price * 0.3;

    default:
      return 0;
  }
}
```

**Strategy approach**

```typescript
interface DiscountStrategy {
  calculate(price: number): number;
}

class StudentDiscount implements DiscountStrategy {
  calculate(price: number): number {
    return price * 0.1;
  }
}

class MemberDiscount implements DiscountStrategy {
  calculate(price: number): number {
    return price * 0.2;
  }
}

class PremiumDiscount implements DiscountStrategy {
  calculate(price: number): number {
    return price * 0.3;
  }
}
```

The Strategy Pattern becomes particularly valuable when algorithms have substantial independent logic, need independent testing, or must be selected dynamically.

A simple conditional may remain clearer when there are only a few trivial variations.

# 🗁 Strategy vs Other Patterns

| Pattern | Primary purpose |
|---|---|
| Strategy | Encapsulates interchangeable algorithms |
| State | Changes behavior based on an object's internal state |
| Template Method | Defines algorithm structure in a base class |
| Command | Encapsulates a request as an object |
| Factory Method | Delegates object creation to subclasses |

Strategy and State often have similar structures, but their intentions differ:

* Strategy represents an algorithm selected to perform an operation.
* State represents behavior that changes according to an object's current state.

# 🗁 Advantages

* Separates algorithms from their consumers.
* Reduces complicated conditional logic.
* Supports runtime algorithm selection.
* Makes individual algorithms easier to test.
* Follows the Open/Closed Principle when adding new strategies.
* Encourages composition over inheritance.
* Makes algorithm implementations reusable.
* Keeps the context independent of concrete algorithms.

# 🗁 Disadvantages

* Introduces additional classes or objects.
* Requires a strategy-selection mechanism.
* Clients may need to understand the available strategies.
* Some algorithms may require different configuration parameters.
* Can be unnecessary for simple conditional behavior.

# 🗁 When to Use

Use the Strategy Pattern when:

* Multiple algorithms perform the same conceptual operation.
* An algorithm must be selected at runtime.
* Conditional statements are becoming difficult to maintain.
* Different implementations need independent testing.
* New algorithm variations are expected.
* You want to isolate business rules from orchestration logic.

Avoid it when the algorithm variations are trivial and a simple conditional is easier to understand.

# 🗁 Best Practices

* Define a clear and stable strategy interface.
* Keep each strategy focused on one algorithm.
* Make the context depend on abstractions.
* Prefer constructor injection when the strategy is fixed for the context's lifetime.
* Use a setter when runtime strategy replacement is genuinely required.
* Keep strategy selection separate from algorithm execution.
* Validate strategy-specific configuration.
* Handle errors consistently across strategies.
* Avoid forcing unrelated algorithms into an unnecessarily complicated common interface.
* Test each strategy independently.

# 🗁 Testing Strategies

Important test cases include:

**Individual strategy tests**

* Each strategy performs its intended algorithm.
* Invalid input is handled correctly.
* Expected results are returned.
* Errors are propagated appropriately.

**Context tests**

* Delegates operations to the selected strategy.
* Uses a newly selected strategy after replacement.
* Validates shared input constraints.
* Handles strategy failures correctly.

**Integration tests**

* Correct strategy is selected for each business scenario.
* Strategy-specific configuration is passed correctly.
* The overall workflow produces the expected result.

# 🗁 Practical Exercise

Build a shipping-cost calculator using the Strategy Pattern.

Create the following strategies:

* `StandardShipping`: Calculates standard delivery costs.
* `ExpressShipping`: Calculates express delivery costs.
* `InternationalShipping`: Calculates international delivery costs.

Start with this interface:

```typescript
interface ShippingStrategy {
  calculateCost(weight: number): number;
}
```

Create a `ShippingContext` that accepts a strategy and calculates the shipping cost.

Requirements:

1. Support all three shipping strategies.
2. Allow the strategy to be changed at runtime.
3. Reject zero or negative package weights.
4. Keep each pricing algorithm independent.
5. Write unit tests for each strategy.
6. Add a strategy-selection function based on a shipping method.

# 🗁 Knowledge Check

**What is the primary purpose of the Strategy Pattern?**

To encapsulate interchangeable algorithms behind a common interface.

**What does the context do?**

It maintains a reference to a strategy and delegates operations to it.

**Can a strategy be changed at runtime?**

Yes, when the context supports replacing its current strategy.

**How does Strategy differ from State?**

Strategy selects an algorithm for an operation, while State changes behavior according to an object's internal state.

**Does every conditional statement require the Strategy Pattern?**

No. It is most useful when variations contain meaningful independent algorithms or need runtime interchangeability.

**Which design principle does Strategy encourage?**

Composition over inheritance, along with the Open/Closed Principle.

# 🗁 Key Takeaways

* Strategy is a behavioral design pattern.
* It encapsulates a family of interchangeable algorithms.
* Each algorithm implements a common strategy interface.
* The context delegates work to the selected strategy.
* Strategies can be selected or replaced at runtime.
* It reduces complex conditional logic.
* It improves testability and algorithm reuse.
* It is useful for payments, discounts, shipping, authentication, and sorting.
* Strategy and State have similar structures but different intentions.

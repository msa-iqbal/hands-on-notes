# Domain Services

Domain Services are components in Domain-Driven Design (DDD) that encapsulate domain operations that do not naturally belong to a single Entity or Value Object.

They represent business behavior that involves multiple domain objects or performs an operation that requires domain knowledge but does not have a natural owner within the existing domain model.

Domain Services help keep business logic inside the domain layer instead of placing it in application services, repositories, or infrastructure components.

# 🗁 What Is a Domain Service?

A Domain Service is an object that represents a domain operation.

Some business operations cannot be assigned naturally to a single entity or value object.

For example, consider a banking application that supports transferring money between two accounts.

The transfer operation involves:

* A source account.
* A destination account.
* A transfer amount.
* Business rules governing the transfer.

Although each account has its own behavior, the transfer operation involves both accounts.

A Domain Service can coordinate this domain operation while keeping the relevant business rules inside the domain layer.

```typescript
class MoneyTransferService {
  transfer(
    source: Account,
    destination: Account,
    amount: Money
  ): void {
    if (source.id === destination.id) {
      throw new Error("Cannot transfer to the same account.");
    }

    source.withdraw(amount);
    destination.deposit(amount);
  }
}
```

This example illustrates domain behavior involving multiple domain objects.

# 🗁 Why Domain Services Are Needed

Domain Services help when business behavior does not naturally belong to an Entity or Value Object.

Their purposes include:

* Encapsulating operations involving multiple domain objects.
* Keeping business rules inside the domain layer.
* Preventing entities from becoming overloaded with unrelated responsibilities.
* Representing domain operations explicitly.
* Supporting reusable domain behavior.
* Maintaining a clear separation between domain logic and application orchestration.

A Domain Service should exist because the domain requires it, not simply because a class is needed to organize code.

# 🗁 Domain Service Characteristics

A well-designed Domain Service generally has these characteristics:

**Domain-Oriented**

Its interface and behavior use domain concepts such as entities, value objects, and domain-specific types.

**Stateless**

It usually does not maintain mutable business state between operations.

**Business-Focused**

It represents meaningful domain behavior rather than technical operations.

**Independent of Infrastructure**

Its business logic should not depend directly on databases, HTTP clients, message brokers, or frameworks.

**Explicit Responsibilities**

It should perform a clearly defined domain operation.

# 🗁 Domain Service vs Entity

An Entity represents an object with a distinct identity and lifecycle.

A Domain Service represents behavior that does not naturally belong to one entity.

Consider a banking system:

* `Account` represents a bank account.
* `Money` represents a monetary value.
* `MoneyTransferService` represents the operation of transferring money between accounts.

The account should own account-specific behavior, such as withdrawing or depositing money.

The transfer service coordinates the business operation involving both accounts.

```mermaid
classDiagram
    class Account {
        +AccountId id
        +Money balance
        +withdraw(amount)
        +deposit(amount)
    }

    class Money {
        +decimal amount
        +string currency
    }

    class MoneyTransferService {
        +transfer(source, destination, amount)
    }

    MoneyTransferService --> Account
    Account --> Money
```

# 🗁 Domain Service vs Application Service

Domain Services and Application Services operate at different architectural levels.

| Aspect | Domain Service | Application Service |
|---|---|---|
| Responsibility | Domain business behavior | Application use-case coordination |
| Layer | Domain | Application |
| Focus | Business rules | Workflow orchestration |
| Domain knowledge | High | Coordinates domain behavior |
| Database access | Normally none directly | Uses repositories |
| Infrastructure dependencies | Avoided | May use infrastructure abstractions |

For example, an application service may coordinate a money transfer by retrieving accounts, invoking a Domain Service, and saving the updated aggregates.

```typescript
class TransferApplicationService {
  constructor(
    private readonly accounts: AccountRepository,
    private readonly transfers: MoneyTransferService
  ) {}

  async execute(
    sourceId: string,
    destinationId: string,
    amount: Money
  ): Promise<void> {
    const source = await this.accounts.findById(sourceId);
    const destination = await this.accounts.findById(destinationId);

    if (!source || !destination) {
      throw new Error("Account not found.");
    }

    this.transfers.transfer(
      source,
      destination,
      amount
    );

    await this.accounts.save(source);
    await this.accounts.save(destination);
  }
}
```

The application service manages the use-case workflow.

The Domain Service performs the business operation.

# 🗁 Domain Service vs Infrastructure Service

These services have different responsibilities.

**Domain Service**

Contains business rules and domain operations.

Examples:

* Calculate an insurance premium according to business rules.
* Determine whether a customer qualifies for a discount.
* Calculate an exchange amount using a supplied rate.

**Infrastructure Service**

Provides technical capabilities.

Examples:

* Sending email.
* Uploading files.
* Connecting to external APIs.
* Publishing messages.
* Accessing cloud storage.

An infrastructure service may support a domain operation, but its technical implementation should not be confused with the business rule itself.

# 🗁 Examples of Domain Services

Domain Services are useful in different business domains.

**Banking**

* Transferring money between accounts.
* Calculating loan eligibility.
* Applying account transfer rules.

**E-Commerce**

* Calculating order discounts involving multiple products.
* Determining shipping eligibility.
* Applying complex pricing rules.

**Healthcare**

* Calculating treatment eligibility.
* Determining appointment compatibility.
* Applying domain-specific clinical scheduling rules.

**Insurance**

* Calculating insurance premiums.
* Determining policy eligibility.
* Evaluating coverage conditions.

# 🗁 Domain Service Example: Discount Calculation

Suppose an e-commerce application calculates a discount based on a customer and an order.

The discount rule depends on both objects.

```typescript
class DiscountService {
  calculateDiscount(
    customer: Customer,
    order: Order
  ): Money {
    if (!customer.isPremium()) {
      return Money.zero(order.currency);
    }

    if (order.total().isLessThan(Money.from(100))) {
      return Money.zero(order.currency);
    }

    return order.total().multiply(0.10);
  }
}
```

The operation uses domain concepts and business rules.

The service does not need to know how customers or orders are stored.

# 🗁 Domain Service Example: Shipping Eligibility

Shipping eligibility may depend on the order, destination, and delivery policy.

```typescript
class ShippingEligibilityService {
  constructor(
    private readonly policy: ShippingPolicy
  ) {}

  canShip(
    order: Order,
    destination: Address
  ): boolean {
    if (order.isCancelled()) {
      return false;
    }

    if (order.containsRestrictedItems()) {
      return false;
    }

    return this.policy.supports(destination);
  }
}
```

The service evaluates a business operation using domain objects and a domain policy.

The `ShippingPolicy` should represent a domain concept, not an HTTP client or database implementation.

# 🗁 Domain Services and Domain Policies

A Domain Policy represents a business rule or decision criterion.

A Domain Service can use a policy to execute an operation.

For example:

```typescript
interface LoanEligibilityPolicy {
  isEligible(
    applicant: LoanApplicant,
    loan: LoanRequest
  ): boolean;
}

class LoanEligibilityService {
  constructor(
    private readonly policy: LoanEligibilityPolicy
  ) {}

  evaluate(
    applicant: LoanApplicant,
    loan: LoanRequest
  ): boolean {
    return this.policy.isEligible(applicant, loan);
  }
}
```

Policies are useful when business rules need to be replaceable, configurable, or independently tested.

Not every business rule requires a separate policy abstraction.

# 🗁 Domain Services and Value Objects

Domain Services can operate on Value Objects when an operation does not naturally belong to one of them.

For example, currency conversion involves two monetary currencies and an exchange rate.

```typescript
class CurrencyConversionService {
  convert(
    amount: Money,
    targetCurrency: Currency,
    rate: ExchangeRate
  ): Money {
    if (!rate.supports(
      amount.currency,
      targetCurrency
    )) {
      throw new Error("Unsupported currency conversion.");
    }

    return Money.create(
      amount.amount * rate.value,
      targetCurrency
    );
  }
}
```

The `Money` and `ExchangeRate` objects represent domain values.

The service coordinates the conversion operation.

# 🗁 Domain Services and Domain Events

A Domain Service may execute an operation that causes domain state to change.

The affected aggregate or domain model may produce a Domain Event describing a significant business occurrence.

For example, a successful money transfer may result in a `MoneyTransferred` event.

The service should not become responsible for all event infrastructure concerns.

The domain event represents the business occurrence, while publication and delivery are handled through the appropriate application and infrastructure mechanisms.

# 🗁 Domain Service Interfaces

A Domain Service interface should describe a business operation.

For example:

```typescript
interface PricingService {
  calculatePrice(
    product: Product,
    customer: Customer
  ): Money;
}
```

Avoid interfaces that expose technical details such as SQL statements, HTTP response objects, database connections, or framework-specific types.

The interface should remain understandable to someone familiar with the business domain.

# 🗁 Domain Service Dependencies

Domain Services may depend on other domain abstractions.

They should not directly depend on infrastructure implementations.

For example, a pricing service may require an exchange rate provider abstraction.

```typescript
interface ExchangeRateProvider {
  getRate(
    source: Currency,
    target: Currency
  ): Promise<ExchangeRate>;
}

class PricingService {
  constructor(
    private readonly rates: ExchangeRateProvider
  ) {}

  async convertPrice(
    amount: Money,
    target: Currency
  ): Promise<Money> {
    const rate = await this.rates.getRate(
      amount.currency,
      target
    );

    return Money.create(
      amount.amount * rate.value,
      target
    );
  }
}
```

The abstraction expresses a capability required by the domain operation.

A concrete provider can be implemented in the infrastructure layer.

The example uses asynchronous behavior because obtaining an exchange rate may involve an external resource. Pure domain calculations should remain synchronous when no asynchronous dependency is needed.

# 🗁 Domain Service Placement

Domain Services belong to the domain layer.

A typical layered architecture may look like this:

```mermaid
flowchart TD
    A[Presentation Layer] --> B[Application Layer]
    B --> C[Domain Layer]

    C --> D[Entities]
    C --> E[Value Objects]
    C --> F[Domain Services]
    C --> G[Domain Policies]

    B --> H[Repository Interfaces]
    H -.-> I[Infrastructure Implementations]
    I --> J[(Database)]
```

The domain layer contains business concepts and rules.

Infrastructure provides technical implementations for external capabilities.

# 🗁 Domain Service Testing

Domain Services should be tested against their business requirements.

Testing should focus on behavior rather than implementation details.

Example:

```typescript
describe("DiscountService", () => {
  it("should apply a discount to premium customers", () => {
    const customer = Customer.createPremium();
    const order = Order.create({
      total: Money.from(200, "USD")
    });

    const service = new DiscountService();

    const discount = service.calculateDiscount(
      customer,
      order
    );

    expect(discount.amount).toBe(20);
  });
});
```

Useful testing scenarios include:

* Valid domain operations.
* Invalid business conditions.
* Boundary values.
* Different domain object combinations.
* Policy variations.
* Expected domain exceptions.

When a Domain Service depends on an abstraction, test doubles can be used to isolate the business behavior.

# 🗁 Common Domain Service Mistakes

**Creating Services for Every Operation**

Not every operation needs a Domain Service. Behavior that naturally belongs to an Entity or Value Object should remain there.

**Moving All Business Logic into Services**

This creates an anemic domain model where entities become simple data containers.

**Mixing Application Orchestration with Domain Behavior**

Database retrieval, HTTP requests, and workflow coordination generally belong outside the Domain Service.

**Creating God Services**

A single service responsible for unrelated business operations becomes difficult to understand, test, and maintain.

**Using Infrastructure Dependencies Directly**

Domain Services should not depend directly on concrete database clients, message brokers, or web frameworks.

**Using Services Without Domain Meaning**

A class named `UtilityService` or `CommonService` often indicates unclear responsibilities.

# 🗁 Best Practices

* Create Domain Services only when behavior does not naturally belong to an Entity or Value Object.
* Use domain terminology in service names and method signatures.
* Keep services focused on specific business operations.
* Prefer stateless services.
* Keep infrastructure concerns outside the domain layer.
* Use domain abstractions for required external capabilities.
* Keep application workflow coordination in Application Services.
* Test business rules independently.
* Avoid unnecessary service abstractions.
* Preserve aggregate boundaries and consistency rules.

# 🗁 Summary

Domain Services encapsulate domain operations that do not naturally belong to a single Entity or Value Object.

They are particularly useful for business behavior involving multiple domain objects or external domain policies.

A well-designed Domain Service is focused, domain-oriented, and independent of infrastructure implementation details.

The central design principle is to place business behavior where it best represents the domain, rather than moving every operation into a service class.

# Entities

An Entity is a fundamental building block of Domain-Driven Design (DDD) that represents an object with a distinct and persistent identity.

Unlike objects that are defined only by their attributes, entities remain identifiable even when their properties change.

Entities are used to model business concepts that have identity, lifecycle, and behavior.

# 🗁 What Is an Entity?

An entity is a domain object whose identity distinguishes it from other objects of the same type.

For example, consider two customers:

| Property | Customer A | Customer B |
|---|---|---|
| Customer ID | CUST-1001 | CUST-1002 |
| Name | Muhammad | Muhammad |
| Email | <user@example.com> | <user@example.com> |

Even if both customers have identical attributes, they represent different customers because their identities are different.

The identity is what makes each object a distinct entity.

# 🗁 Entity Identity

Identity is the primary characteristic of an entity.

An entity's identity:

* Uniquely distinguishes it from other entities.
* Remains stable throughout its lifecycle.
* Allows the entity to be referenced by other domain objects.
* Is independent of its mutable attributes.

Common identity types include:

* Integer IDs.
* UUIDs.
* ULIDs.
* Business identifiers.
* Composite identifiers.

Example:

```typescript
class Customer {
  constructor(
    public readonly id: string,
    public name: string,
    public email: string
  ) {}
}

const customer1 = new Customer(
  "CUST-1001",
  "Muhammad",
  "muhammad@example.com"
);

const customer2 = new Customer(
  "CUST-1002",
  "Muhammad",
  "muhammad@example.com"
);

console.log(customer1.id !== customer2.id); // true
```

The customers have different identities even if their other attributes happen to match.

# 🗁 Entity vs Value Object

Entities and Value Objects are both domain model building blocks, but they have different identity semantics.

An entity is identified by its identity.

A value object is defined by its values.

| Aspect | Entity | Value Object |
|---|---|---|
| Identity | Has a distinct identity | Has no independent identity |
| Equality | Based on identity | Based on values |
| Mutability | May change over time | Preferably immutable |
| Lifecycle | Has a lifecycle | Usually created and replaced |
| Example | Customer, Order, Account | Money, Address, Coordinates |

Consider two customer objects with the same name but different IDs. They are different entities.

Consider two money objects with the same currency and amount. They represent equivalent values.

# 🗁 Entity Lifecycle

Entities often move through different states during their lifecycle.

For example, an order may move through:

* Draft.
* Confirmed.
* Processing.
* Shipped.
* Delivered.
* Cancelled.

Not every transition should be permitted.

```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> Confirmed: Confirm order
    Draft --> Cancelled: Cancel order
    Confirmed --> Processing: Start processing
    Processing --> Shipped: Dispatch shipment
    Shipped --> Delivered: Confirm delivery
    Confirmed --> Cancelled: Cancel if permitted
    Delivered --> [*]
    Cancelled --> [*]
```

The domain model should control valid state transitions.

For example, a delivered order should not normally return to the draft state.

# 🗁 Entity Attributes

An entity contains attributes that describe its current state.

A customer entity may contain:

* Customer ID.
* Name.
* Email address.
* Phone number.
* Registration date.
* Account status.

Some attributes may change while the identity remains the same.

Example:

```typescript
class Customer {
  constructor(
    public readonly id: string,
    private name: string,
    private email: string
  ) {}

  updateName(name: string): void {
    if (!name.trim()) {
      throw new Error("Customer name is required.");
    }

    this.name = name;
  }

  updateEmail(email: string): void {
    if (!email.includes("@")) {
      throw new Error("Invalid email address.");
    }

    this.email = email;
  }

  getName(): string {
    return this.name;
  }

  getEmail(): string {
    return this.email;
  }
}
```

The customer's attributes can change without changing the customer's identity.

# 🗁 Entity Behavior

Entities should contain behavior related to their business responsibilities.

A domain entity should not necessarily be a simple data structure.

For example, a bank account can manage deposits and withdrawals.

```typescript
class BankAccount {
  constructor(
    public readonly accountId: string,
    private balance: number
  ) {}

  deposit(amount: number): void {
    if (amount <= 0) {
      throw new Error("Deposit amount must be positive.");
    }

    this.balance += amount;
  }

  withdraw(amount: number): void {
    if (amount <= 0) {
      throw new Error("Withdrawal amount must be positive.");
    }

    if (amount > this.balance) {
      throw new Error("Insufficient balance.");
    }

    this.balance -= amount;
  }

  getBalance(): number {
    return this.balance;
  }
}
```

The entity protects its business rules instead of allowing unrestricted modification of its internal state.

# 🗁 Entity Equality

Entity equality is determined by identity rather than by comparing every attribute.

Two entities may have identical attributes but still represent different business objects.

Example:

```typescript
class Product {
  constructor(
    public readonly id: string,
    public name: string,
    public price: number
  ) {}

  equals(other: Product): boolean {
    return this.id === other.id;
  }
}

const product1 = new Product("P-101", "Keyboard", 50);
const product2 = new Product("P-101", "Updated Keyboard", 60);

console.log(product1.equals(product2)); // true
```

Both objects represent the same product identity, even though their attributes differ.

In a production implementation, equality methods should also handle null values and potentially compare compatible entity types.

# 🗁 Identity Generation

Entity identity can be generated using different strategies.

**Database-Generated Identity**

The database generates an identifier, often using an auto-incrementing column.

```sql
CREATE TABLE customers (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(150) NOT NULL,
    email VARCHAR(255) NOT NULL
);
```

**UUID**

A UUID provides a globally unique identifier with a very low probability of collision.

```typescript
import { randomUUID } from "node:crypto";

const customerId = randomUUID();
```

**ULID**

A ULID is a unique identifier designed to be lexicographically sortable and time-oriented.

**Business Identifier**

An organization may use meaningful identifiers such as:

* ORDER-2026-0001.
* EMP-10025.
* INV-2026-0010.

Business identifiers should be designed carefully because business numbering rules can change.

# 🗁 Technical Identity vs Business Identity

An entity may have both a technical identifier and a business identifier.

**Technical Identity**

Used internally by the application to identify an entity.

Examples:

* UUID.
* Database primary key.
* ULID.

**Business Identity**

Used by business operations and stakeholders.

Examples:

* Invoice Number.
* Account Number.
* Employee Number.
* Order Reference.

Example:

```typescript
class Invoice {
  constructor(
    public readonly id: string,
    public readonly invoiceNumber: string,
    public readonly total: number
  ) {}
}
```

Here, `id` is the technical identity and `invoiceNumber` is the business identity.

They serve different purposes and should not automatically be treated as interchangeable.

# 🗁 Entity Associations

Entities can be associated with other entities and domain objects.

For example:

* A customer can place multiple orders.
* An order can contain multiple order items.
* An employee can belong to a department.
* A bank account can contain multiple transactions.

```mermaid
classDiagram
    class Customer {
        +customerId
        +name
    }

    class Order {
        +orderId
        +status
    }

    class OrderItem {
        +quantity
        +unitPrice
    }

    Customer "1" --> "*" Order
    Order "1" --> "1..*" OrderItem
```

Associations should reflect meaningful business relationships.

Avoid creating unnecessary relationships merely because two database tables contain related identifiers.

# 🗁 Entity Consistency

An entity should protect the validity of its own state.

This means:

* Important attributes should not be modified arbitrarily.
* Business rules should be enforced through domain operations.
* Invalid transitions should be rejected.
* Identity should remain stable.
* State changes should preserve domain invariants.

For example, a payment entity should prevent an already completed payment from being completed again.

```typescript
type PaymentStatus =
  | "pending"
  | "completed"
  | "failed";

class Payment {
  constructor(
    public readonly id: string,
    private status: PaymentStatus
  ) {}

  complete(): void {
    if (this.status !== "pending") {
      throw new Error(
        "Only pending payments can be completed."
      );
    }

    this.status = "completed";
  }

  getStatus(): PaymentStatus {
    return this.status;
  }
}
```

# 🗁 Entity and Aggregate Root

An entity can exist independently or as part of an aggregate.

An aggregate is a consistency boundary that groups related domain objects.

The aggregate root is the primary entity through which external objects interact with the aggregate.

For example, an order may be the aggregate root, while order items belong to that order.

```mermaid
classDiagram
    class Order {
        +orderId
        +status
        +addItem()
        +removeItem()
    }

    class OrderItem {
        +productId
        +quantity
        +unitPrice
    }

    Order "1" *-- "1..*" OrderItem
```

External components should use the aggregate root to perform operations that affect the aggregate's consistency.

Aggregate design is covered in detail in the dedicated aggregates documentation.

# 🗁 Entity Persistence

Entities usually need to survive beyond a single application request.

Persistence allows an entity's state to be stored and retrieved.

Common persistence technologies include:

* PostgreSQL.
* MySQL.
* MongoDB.
* SQL Server.
* Oracle Database.

A repository abstraction can provide access to entities or aggregates without exposing database implementation details to the domain model.

Example:

```typescript
interface CustomerRepository {
  findById(id: string): Promise<Customer | null>;

  save(customer: Customer): Promise<void>;
}
```

The interface describes the required persistence capability without specifying how data is stored.

# 🗁 Entity in TypeScript

A practical entity implementation may combine identity, state, behavior, and validation.

```typescript
class Customer {
  constructor(
    public readonly id: string,
    private name: string,
    private email: string,
    private active: boolean
  ) {
    if (!id.trim()) {
      throw new Error("Customer ID is required.");
    }

    if (!name.trim()) {
      throw new Error("Customer name is required.");
    }
  }

  changeName(name: string): void {
    if (!name.trim()) {
      throw new Error("Customer name is required.");
    }

    this.name = name;
  }

  deactivate(): void {
    if (!this.active) {
      throw new Error("Customer is already inactive.");
    }

    this.active = false;
  }

  getDetails() {
    return {
      id: this.id,
      name: this.name,
      email: this.email,
      active: this.active
    };
  }
}
```

This implementation illustrates:

* Stable identity.
* Encapsulated state.
* Controlled state changes.
* Domain-level validation.
* Business behavior.

A complete application may also require email value objects, domain events, and repository integration.

# 🗁 Common Entity Design Mistakes

* Using mutable attributes as the entity's identity.
* Comparing entities by every property.
* Exposing all internal state through public setters.
* Allowing invalid state transitions.
* Creating entities for concepts that should be value objects.
* Putting unrelated business responsibilities inside one entity.
* Making every entity an aggregate root.
* Generating business identifiers without considering business rules.
* Coupling entity behavior directly to database operations.
* Creating entities that contain only data when meaningful domain behavior belongs there.

# 🗁 Best Practices

* Give every entity a clearly defined identity.
* Keep identity stable throughout its lifecycle.
* Use business terminology in entity names.
* Encapsulate important state changes.
* Enforce domain invariants within the appropriate model.
* Design entity behavior around business responsibilities.
* Distinguish technical identifiers from business identifiers.
* Avoid unnecessary entity relationships.
* Use aggregates to control consistency boundaries.
* Keep persistence concerns separate from domain behavior.
* Write tests for entity behavior and state transitions.

# 🗁 Summary

An entity is a domain object defined by a distinct identity that remains stable throughout its lifecycle.

Its attributes may change, but its identity continues to represent the same business object.

Entities can contain state, behavior, validation rules, and relationships with other domain objects.

In DDD, well-designed entities protect business rules and provide meaningful representations of business concepts.

They form an essential foundation for building rich and maintainable domain models.

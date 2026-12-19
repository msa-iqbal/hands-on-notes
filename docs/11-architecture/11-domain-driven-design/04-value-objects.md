# Value Objects

A Value Object is a fundamental building block of Domain-Driven Design (DDD) that represents a concept defined entirely by its attributes rather than by a unique identity.

Value Objects encapsulate related data, validation rules, and domain-specific behavior.

They are typically immutable, meaning their values cannot be changed after creation. When a different value is needed, a new Value Object is created.

# 🗁 What Is a Value Object?

A Value Object represents a descriptive or quantitative concept within a business domain.

Unlike an entity, it does not have an independent identity.

Two Value Objects are considered equal when their constituent values are equal.

Common examples include:

* Money.
* Email Address.
* Physical Address.
* Phone Number.
* Date Range.
* Coordinates.
* Product Dimensions.
* Percentage.
* Currency.
* Measurement.

For example, two `Money` objects containing `100 USD` represent the same monetary value, even if they are separate object instances.

# 🗁 Value Object Characteristics

Value Objects have several important characteristics.

**No Independent Identity**

A Value Object is identified by its attributes rather than by a unique identifier.

**Value-Based Equality**

Two Value Objects are equal when their relevant values are equal.

**Immutability**

A Value Object should generally remain unchanged after creation.

**Self-Validation**

A Value Object can enforce rules that make its values valid.

**Encapsulated Behavior**

It can contain operations related to the concept it represents.

**Replaceability**

When a different value is required, the existing object is replaced with another Value Object.

# 🗁 Value Object vs Entity

Entities and Value Objects serve different purposes in a domain model.

| Aspect | Entity | Value Object |
|---|---|---|
| Identity | Has a unique identity | No independent identity |
| Equality | Based on identity | Based on attributes |
| Mutability | May change over time | Preferably immutable |
| Lifecycle | Has an independent lifecycle | Usually created and replaced |
| Responsibility | Represents an identifiable business object | Represents a descriptive or quantitative concept |
| Examples | Customer, Order, Product | Money, Address, Email |

Consider a customer with an address.

The customer is an entity because it has an identity.

The address is typically a Value Object because its meaning comes from its constituent values.

# 🗁 Example: Money Value Object

Money is one of the most common examples of a Value Object.

A monetary amount requires at least:

* Amount.
* Currency.

The amount alone is insufficient because `100 USD` and `100 EUR` represent different monetary values.

A TypeScript implementation:

```typescript
class Money {
  constructor(
    public readonly amount: number,
    public readonly currency: string
  ) {
    if (!Number.isFinite(amount)) {
      throw new Error("Amount must be a valid number.");
    }

    if (!currency.trim()) {
      throw new Error("Currency is required.");
    }
  }

  add(other: Money): Money {
    if (this.currency !== other.currency) {
      throw new Error("Currency mismatch.");
    }

    return new Money(
      this.amount + other.amount,
      this.currency
    );
  }

  equals(other: Money): boolean {
    return (
      this.amount === other.amount &&
      this.currency === other.currency
    );
  }
}

const price = new Money(100, "USD");
const shipping = new Money(20, "USD");

const total = price.add(shipping);

console.log(total.amount); // 120
console.log(total.currency); // USD
```

The `Money` object validates its values and prevents addition between incompatible currencies.

For production financial systems, use an appropriate decimal or integer-based monetary representation rather than JavaScript floating-point arithmetic.

# 🗁 Immutability

Immutability means an object's state cannot be modified after it has been created.

Value Objects are generally immutable because changing their internal values can affect equality and domain correctness.

Consider an immutable address:

```typescript
class Address {
  constructor(
    public readonly street: string,
    public readonly city: string,
    public readonly postalCode: string,
    public readonly country: string
  ) {
    if (!street.trim()) {
      throw new Error("Street is required.");
    }

    if (!city.trim()) {
      throw new Error("City is required.");
    }
  }
}

const address = new Address(
  "Main Road",
  "Dhaka",
  "1205",
  "Bangladesh"
);
```

The `readonly` properties prevent reassignment through normal TypeScript operations.

If the address changes, create another instance rather than modifying the existing one.

```typescript
const updatedAddress = new Address(
  "New Road",
  "Dhaka",
  "1212",
  "Bangladesh"
);
```

# 🗁 Value-Based Equality

Value Objects are compared using their meaningful attributes.

Two objects with the same values are considered equivalent.

Example:

```typescript
class Coordinates {
  constructor(
    public readonly latitude: number,
    public readonly longitude: number
  ) {}

  equals(other: Coordinates): boolean {
    return (
      this.latitude === other.latitude &&
      this.longitude === other.longitude
    );
  }
}

const location1 = new Coordinates(23.8103, 90.4125);
const location2 = new Coordinates(23.8103, 90.4125);

console.log(location1 === location2); // false
console.log(location1.equals(location2)); // true
```

JavaScript compares object references using `===`, so a domain-specific equality method is necessary for value-based comparison.

# 🗁 Encapsulation of Validation Rules

Value Objects can enforce validation rules when they are created.

This ensures that invalid values cannot easily enter the domain model.

For example, an email address can validate its basic format:

```typescript
class EmailAddress {
  constructor(
    public readonly value: string
  ) {
    const emailPattern = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;

    if (!emailPattern.test(value)) {
      throw new Error("Invalid email address.");
    }
  }

  equals(other: EmailAddress): boolean {
    return this.value === other.value;
  }
}

const email = new EmailAddress(
  "user@example.com"
);
```

This is a basic syntactic validation example. Real email verification may require additional business and verification processes.

# 🗁 Value Object Behavior

A Value Object can contain behavior that naturally belongs to the concept it represents.

For example, a temperature Value Object can convert between Celsius and Fahrenheit.

```typescript
class Temperature {
  constructor(
    public readonly celsius: number
  ) {
    if (!Number.isFinite(celsius)) {
      throw new Error("Temperature must be a valid number.");
    }
  }

  toFahrenheit(): number {
    return (this.celsius * 9) / 5 + 32;
  }

  equals(other: Temperature): boolean {
    return this.celsius === other.celsius;
  }
}

const temperature = new Temperature(25);

console.log(temperature.toFahrenheit()); // 77
```

The conversion behavior belongs naturally to the temperature concept.

# 🗁 Replacing Value Objects

Because Value Objects are immutable, updating one means replacing it with another.

For example, a customer may change their address.

```typescript
class Customer {
  constructor(
    public readonly id: string,
    private address: Address
  ) {}

  changeAddress(newAddress: Address): void {
    this.address = newAddress;
  }

  getAddress(): Address {
    return this.address;
  }
}
```

The customer entity retains its identity while its address Value Object is replaced.

This approach separates the identity of the customer from the values describing the customer's address.

# 🗁 Value Objects Inside Entities

Value Objects are commonly used as properties of entities.

For example, a customer entity may contain:

* Customer ID.
* Name.
* Email Address.
* Phone Number.
* Physical Address.

The customer ID identifies the entity.

The other concepts can be modeled as Value Objects when their business meaning and validation justify doing so.

```mermaid
classDiagram
    class Customer {
        +customerId
        +name
        +changeAddress()
    }

    class EmailAddress {
        +value
    }

    class Address {
        +street
        +city
        +postalCode
        +country
    }

    Customer *-- EmailAddress
    Customer *-- Address
```

This improves type safety and keeps validation close to the relevant concepts.

# 🗁 Value Objects and Type Safety

Using primitive types for every business value can lead to errors.

For example, both an order ID and customer ID may be represented as strings.

This makes it possible to accidentally pass one where the other is expected.

Value Objects can provide stronger domain-specific types.

```typescript
class CustomerId {
  constructor(
    public readonly value: string
  ) {
    if (!value.trim()) {
      throw new Error("Customer ID is required.");
    }
  }
}

class OrderId {
  constructor(
    public readonly value: string
  ) {
    if (!value.trim()) {
      throw new Error("Order ID is required.");
    }
  }
}

function findCustomer(id: CustomerId): void {
  console.log(id.value);
}

const customerId = new CustomerId("CUST-1001");

findCustomer(customerId);
```

A strongly typed implementation can prevent accidental substitution of unrelated business identifiers.

# 🗁 Value Objects and Domain Invariants

Value Objects help protect domain invariants by making invalid values difficult to represent.

Examples:

| Value Object | Possible Invariant |
|---|---|
| Money | Currency must be valid |
| Email Address | Address must satisfy accepted syntax |
| Percentage | Value must remain within the permitted range |
| Date Range | Start date must not be after end date |
| Quantity | Value must be positive |
| Coordinates | Latitude and longitude must be within valid ranges |

For example, a percentage Value Object:

```typescript
class Percentage {
  constructor(
    public readonly value: number
  ) {
    if (value < 0 || value > 100) {
      throw new Error(
        "Percentage must be between 0 and 100."
      );
    }
  }

  asDecimal(): number {
    return this.value / 100;
  }
}

const discount = new Percentage(15);

console.log(discount.asDecimal()); // 0.15
```

The object guarantees that its percentage value satisfies the defined constraint.

# 🗁 Value Objects and Collections

Value Objects can represent collections of related values when the collection itself has business meaning.

For example, a date range represents a start date and an end date.

```typescript
class DateRange {
  constructor(
    public readonly start: Date,
    public readonly end: Date
  ) {
    if (start.getTime() > end.getTime()) {
      throw new Error(
        "Start date cannot be after end date."
      );
    }
  }

  contains(date: Date): boolean {
    return (
      date.getTime() >= this.start.getTime() &&
      date.getTime() <= this.end.getTime()
    );
  }
}
```

This allows date-range validation and comparison to remain encapsulated within one domain concept.

For production use, date-only business rules should account for time zones and the distinction between calendar dates and timestamps.

# 🗁 Value Objects and Database Persistence

Value Objects can be persisted using different database strategies.

**Embedded Columns**

A relational database may store the properties of a Value Object as columns in the owning entity's table.

```sql
CREATE TABLE customers (
    id UUID PRIMARY KEY,
    name VARCHAR(150) NOT NULL,
    email VARCHAR(255) NOT NULL,
    street VARCHAR(255) NOT NULL,
    city VARCHAR(100) NOT NULL,
    postal_code VARCHAR(20),
    country VARCHAR(100) NOT NULL
);
```

**Separate Tables**

A Value Object may be represented through a separate table when the persistence requirements justify it.

**Embedded Documents**

A document database may store the Value Object inside its owning document.

Example:

```json
{
  "id": "CUST-1001",
  "name": "Muhammad",
  "address": {
    "street": "Main Road",
    "city": "Dhaka",
    "postalCode": "1205",
    "country": "Bangladesh"
  }
}
```

The persistence representation does not determine whether something is a Value Object. Its domain identity and behavior do.

# 🗁 When to Use Value Objects

Value Objects are useful when:

* A concept has no independent identity.
* Equality depends on attributes.
* Several related primitive values represent one business concept.
* Validation rules belong to a specific concept.
* Immutability improves consistency.
* Primitive types allow invalid combinations.
* Domain behavior naturally belongs to the value itself.

Examples include:

* Money.
* Address.
* Email Address.
* Phone Number.
* Coordinates.
* Product Dimensions.
* Date Range.
* Percentage.

# 🗁 When Not to Use Value Objects

A Value Object may be inappropriate when:

* The concept requires a distinct identity.
* It has an independent lifecycle.
* Its identity must remain stable while its attributes change.
* It represents a business object that must be tracked independently.

For example, a customer should generally be an entity rather than a Value Object because the business needs to distinguish one customer from another over time.

# 🗁 Common Value Object Mistakes

* Giving Value Objects unnecessary independent identities.
* Making Value Objects mutable without a clear reason.
* Comparing them using object references instead of their values.
* Using primitive types for important domain concepts.
* Placing unrelated business behavior inside a Value Object.
* Creating Value Objects for every primitive without meaningful domain benefit.
* Duplicating validation rules across multiple application layers.
* Allowing invalid values during construction.
* Assuming every database embedded object is automatically a Value Object.

# 🗁 Best Practices

* Design Value Objects around meaningful business concepts.
* Prefer immutability.
* Validate values during construction.
* Implement value-based equality.
* Encapsulate behavior related to the represented concept.
* Use explicit domain-specific types instead of ambiguous primitives.
* Keep Value Objects independent of infrastructure.
* Avoid unnecessary identity fields.
* Use precise types for money, dates, and measurements.
* Replace immutable objects rather than modifying their internal state.

# 🗁 Summary

A Value Object represents a domain concept defined by its attributes rather than by an independent identity.

It provides value-based equality, encapsulated validation, and domain-specific behavior.

Value Objects are generally immutable and are commonly used within entities and aggregates.

They help create expressive, reliable, and strongly modeled domain objects by replacing primitive values with meaningful business concepts.

# Extract Class

**Extract Class** is a refactoring technique that moves related fields, methods, and responsibilities from an existing class into a new class.

It is used when a class has accumulated too many responsibilities or contains a group of members that logically belong together.

The primary objective is to improve:

* Separation of concerns.
* Class cohesion.
* Maintainability.
* Reusability.
* Testability.
* Encapsulation.

Extract Class is closely related to the Single Responsibility Principle (SRP), which encourages each class to have one well-defined reason to change.

# 🗁 Understanding the Problem

Consider a `User` class responsible for managing user information, addresses, and contact details.

**Before refactoring**

```typescript
class User {
  constructor(
    public name: string,
    public email: string,
    public phone: string,
    public street: string,
    public city: string,
    public country: string,
    public postalCode: string
  ) {}

  updateContact(
    email: string,
    phone: string
  ): void {
    this.email = email;
    this.phone = phone;
  }

  updateAddress(
    street: string,
    city: string,
    country: string,
    postalCode: string
  ): void {
    this.street = street;
    this.city = city;
    this.country = country;
    this.postalCode = postalCode;
  }

  getFullAddress(): string {
    return `${this.street}, ${this.city}, ${this.country}, ${this.postalCode}`;
  }
}
```

The class manages several distinct concepts:

* User identity.
* Contact information.
* Physical address.

As the application grows, these responsibilities may evolve independently.

For example, address validation rules may change without requiring changes to user identity management.

# 🗁 Solution: Extract Class

Move address-related fields and methods into a dedicated `Address` class.

**After refactoring**

```typescript
class Address {
  constructor(
    public street: string,
    public city: string,
    public country: string,
    public postalCode: string
  ) {}

  update(
    street: string,
    city: string,
    country: string,
    postalCode: string
  ): void {
    this.street = street;
    this.city = city;
    this.country = country;
    this.postalCode = postalCode;
  }

  getFullAddress(): string {
    return `${this.street}, ${this.city}, ${this.country}, ${this.postalCode}`;
  }
}

class User {
  constructor(
    public name: string,
    public email: string,
    public phone: string,
    public address: Address
  ) {}

  updateContact(
    email: string,
    phone: string
  ): void {
    this.email = email;
    this.phone = phone;
  }
}
```

The `User` class now owns user identity and contact information, while `Address` owns address information and its associated behavior.

# 🗁 Class Relationship Diagram

```mermaid
classDiagram
    class User {
        +string name
        +string email
        +string phone
        +Address address
        +updateContact()
    }

    class Address {
        +string street
        +string city
        +string country
        +string postalCode
        +update()
        +getFullAddress()
    }

    User *-- Address : contains
```

The composition relationship indicates that a `User` contains an `Address` object in this particular design.

The exact relationship should reflect the domain lifecycle. An address may also be shared, independently persisted, or represented as a value object depending on application requirements.

# 🗁 Identifying Opportunities for Extract Class

Look for these warning signs:

**Too many responsibilities**

A class manages unrelated operations such as authentication, reporting, payments, and notifications.

**Groups of related fields**

Several fields repeatedly appear together and represent one domain concept.

**Methods that operate on the same fields**

A group of methods consistently uses a specific subset of a class's data.

**Independent reasons to change**

Different parts of the class change because of unrelated business requirements.

**Low cohesion**

The class contains members that do not contribute to one focused responsibility.

# 🗁 Extract Class Workflow

```mermaid
flowchart TD
    A["Inspect Existing Class"] --> B["Identify Responsibilities"]
    B --> C["Find Related Fields and Methods"]
    C --> D["Select a Cohesive Responsibility"]
    D --> E["Create a New Class"]
    E --> F["Move Related Fields and Methods"]
    F --> G["Update Original Class"]
    G --> H["Establish Object Relationship"]
    H --> I["Update Dependencies and Tests"]
    I --> J{"Validation Successful?"}
    J -->|No| K["Investigate and Correct"]
    K --> I
    J -->|Yes| L["Review Design and Commit"]
```

# 🗁 Step-by-Step Refactoring

**Understand the original class**

Identify:

* Its fields.
* Its methods.
* Its responsibilities.
* Dependencies between members.
* External components using it.

**Identify a cohesive responsibility**

Look for members that naturally belong together.

For example, an order may contain shipping-related data and behavior that can be separated from general order management.

**Create a new class**

Choose a name that represents the responsibility being extracted.

Examples:

* `Address`
* `PaymentDetails`
* `InvoiceCalculator`
* `EmailPreferences`
* `ShippingInformation`

**Move related fields and methods**

Transfer the selected state and behavior into the new class.

**Establish the relationship**

The original class may hold a reference to the extracted class through composition.

**Update callers**

Modify existing code to use the new object structure.

**Validate behavior**

Run tests and verify that existing application behavior remains correct.

# 🗁 Example: Refactoring an Order Class

Consider an order class that manages order details and shipping information.

**Before refactoring**

```typescript
interface OrderItem {
  name: string;
  price: number;
  quantity: number;
}

class Order {
  constructor(
    public id: string,
    public items: OrderItem[],
    public shippingStreet: string,
    public shippingCity: string,
    public shippingCountry: string,
    public shippingCost: number
  ) {}

  calculateSubtotal(): number {
    return this.items.reduce(
      (total, item) => total + item.price * item.quantity,
      0
    );
  }

  calculateTotal(): number {
    return this.calculateSubtotal() + this.shippingCost;
  }

  getShippingAddress(): string {
    return `${this.shippingStreet}, ${this.shippingCity}, ${this.shippingCountry}`;
  }
}
```

The class combines order calculation with shipping information.

**After refactoring**

```typescript
interface OrderItem {
  name: string;
  price: number;
  quantity: number;
}

class ShippingDetails {
  constructor(
    public street: string,
    public city: string,
    public country: string,
    public cost: number
  ) {}

  getAddress(): string {
    return `${this.street}, ${this.city}, ${this.country}`;
  }
}

class Order {
  constructor(
    public id: string,
    public items: OrderItem[],
    public shipping: ShippingDetails
  ) {}

  calculateSubtotal(): number {
    return this.items.reduce(
      (total, item) => total + item.price * item.quantity,
      0
    );
  }

  calculateTotal(): number {
    return this.calculateSubtotal() + this.shipping.cost;
  }
}
```

Usage:

```typescript
const shipping = new ShippingDetails(
  "Main Street",
  "Dhaka",
  "Bangladesh",
  100
);

const order = new Order(
  "ORD-1001",
  [
    {
      name: "Keyboard",
      price: 2500,
      quantity: 1
    },
    {
      name: "Mouse",
      price: 1200,
      quantity: 2
    }
  ],
  shipping
);

console.log(order.calculateTotal());

console.log(order.shipping.getAddress());
```

Shipping-related information is now grouped into a meaningful domain object.

# 🗁 Extract Class with TypeScript Interfaces

Interfaces can define contracts for extracted responsibilities.

```typescript
interface PaymentProcessor {
  process(amount: number): Promise<void>;
}

class CardPaymentProcessor implements PaymentProcessor {
  async process(amount: number): Promise<void> {
    console.log("Processing card payment:", amount);
  }
}

class OrderService {
  constructor(
    private readonly paymentProcessor: PaymentProcessor
  ) {}

  async completeOrder(total: number): Promise<void> {
    await this.paymentProcessor.process(total);

    console.log("Order completed");
  }
}
```

This example separates payment processing from order orchestration.

It also demonstrates dependency inversion, making the payment implementation easier to replace and test.

# 🗁 Extract Class vs Extract Method

| Extract Class | Extract Method |
|---|---|
| Creates a new class | Creates a new function or method |
| Separates responsibilities between objects | Separates logical operations within code |
| Addresses large or poorly cohesive classes | Addresses long or complicated functions |
| Establishes object relationships | Establishes function parameters and return values |
| Often introduces composition | Usually retains the existing class or module |

Use Extract Method when a method is too complicated.

Use Extract Class when a class contains responsibilities that deserve independent ownership.

# 🗁 Extract Class and Single Responsibility Principle

The Single Responsibility Principle states that a class should have one reason to change.

Consider a class with these responsibilities:

```mermaid
flowchart TD
    A["UserManager"] --> B["User Registration"]
    A --> C["Password Validation"]
    A --> D["Email Delivery"]
    A --> E["Report Generation"]
    B --> F["UserService"]
    C --> G["PasswordValidator"]
    D --> H["EmailService"]
    E --> I["ReportService"]
```

Extract Class helps reorganize the implementation into more cohesive components.

However, it is important not to create a separate class for every small operation. Each class should represent a meaningful responsibility.

# 🗁 Managing Dependencies After Extraction

Extracting a class changes the object structure and may affect existing dependencies.

Consider these design practices:

**Prefer composition**

Use object references to delegate responsibility rather than introducing unnecessary inheritance.

**Keep interfaces focused**

Expose only the operations that consumers need.

**Avoid circular dependencies**

The extracted class should not depend on the original class in a way that creates an unnecessary dependency cycle.

**Control object construction**

Use constructors or dependency injection to make required dependencies explicit.

**Preserve encapsulation**

Avoid exposing every field publicly merely to make extraction easier.

# 🗁 Common Mistakes

* Extracting a class without identifying a meaningful responsibility.
* Creating too many small classes.
* Moving fields without their associated behavior.
* Leaving duplicated logic in the original class.
* Creating circular dependencies.
* Exposing internal state unnecessarily.
* Breaking existing public interfaces without considering compatibility.
* Introducing unnecessary inheritance.
* Making the original class dependent on too many new abstractions.
* Changing business rules during structural refactoring.

# 🗁 Best Practices

* Identify cohesive groups of fields and methods.
* Choose domain-oriented class names.
* Move state and related behavior together.
* Prefer composition for object relationships.
* Keep each class focused.
* Use interfaces when they provide meaningful abstraction.
* Preserve existing behavior.
* Keep dependencies explicit.
* Avoid unnecessary abstractions.
* Update tests alongside the refactoring.
* Review whether the resulting design is genuinely simpler.

# 🗁 Testing Extracted Classes

After extracting a class, test both the new class and the original workflow.

**Unit tests for the extracted class**

Verify:

* Constructor behavior.
* State management.
* Business rules.
* Calculations.
* Validation.
* Error handling.

**Integration tests**

Verify:

* The original class interacts correctly with the extracted class.
* Data is passed correctly.
* Object relationships behave as expected.
* Existing workflows remain functional.

Example using Vitest:

```typescript
import { describe, expect, it } from "vitest";

describe("ShippingDetails", () => {
  it("returns the formatted shipping address", () => {
    const shipping = new ShippingDetails(
      "Main Street",
      "Dhaka",
      "Bangladesh",
      100
    );

    expect(shipping.getAddress()).toBe(
      "Main Street, Dhaka, Bangladesh"
    );
  });
});
```

# 🗁 Practical Exercise

Create a TypeScript application with an `Employee` class.

Initially, include these responsibilities:

* Employee identity.
* Contact information.
* Address management.
* Salary calculations.
* Attendance tracking.
* Report generation.

Refactor the class using Extract Class.

Suggested classes:

* `Employee`
* `EmployeeAddress`
* `SalaryCalculator`
* `AttendanceRecord`
* `EmployeeReport`

Requirements:

1. Identify groups of related fields and methods.
2. Extract at least three meaningful classes.
3. Use composition to connect related objects.
4. Apply appropriate TypeScript interfaces.
5. Keep responsibilities clearly separated.
6. Write unit tests for extracted classes.
7. Verify that existing employee workflows still work.
8. Avoid creating unnecessary classes.

# 🗁 Knowledge Check

**What is Extract Class?**

A refactoring technique that moves related fields and methods from an existing class into a new class.

**When should Extract Class be used?**

When a class contains multiple responsibilities or a cohesive group of members that deserves independent ownership.

**How does Extract Class support SRP?**

It separates responsibilities so that each class has a more focused reason to change.

**What is cohesion?**

Cohesion describes how closely related the responsibilities and members of a module or class are.

**Why is composition useful after Extract Class?**

It allows an object to delegate responsibilities to another object without creating unnecessary inheritance relationships.

**Does every group of related fields require a new class?**

No. A new class should represent a meaningful domain concept or responsibility.

**What is the difference between Extract Class and Extract Method?**

Extract Class separates responsibilities into a new class, while Extract Method separates a logical block into a function.

# 🗁 Key Takeaways

* Extract Class improves class-level organization.
* It separates unrelated responsibilities.
* It supports the Single Responsibility Principle.
* Related fields and behavior should generally move together.
* Composition is commonly used to connect the original and extracted classes.
* Interfaces can help establish clear dependency boundaries.
* Avoid creating unnecessary classes or abstractions.
* Automated tests help preserve existing behavior.
* A successful extraction improves cohesion and reduces maintenance complexity.

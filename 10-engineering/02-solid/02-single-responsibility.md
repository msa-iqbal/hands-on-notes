# Single Responsibility Principle (SRP)

The Single Responsibility Principle (SRP) is the first principle of SOLID. It states:

> A module should have one, and only one, reason to change.

The principle encourages developers to organize software so that each class, module, or component has a clearly defined responsibility.

A component should group functionality that belongs together and avoid combining unrelated concerns.

SRP is not about making every class perform exactly one operation. It is about ensuring that the responsibilities within a component are cohesive and respond to the same source of change.

# 🗁 Understanding Responsibility

A responsibility represents a concern or area of functionality for which a component is accountable.

Consider an invoice management system. It may need to:

* Calculate invoice totals.
* Format invoice information.
* Save invoices to a database.
* Generate PDF documents.
* Send invoices through email.

These operations belong to different areas of concern.

If one class handles all of them, changes to database storage, document formatting, or email delivery can independently force modifications to that class.

This creates multiple reasons for the class to change.

SRP encourages separating these responsibilities into components with focused purposes.

# 🗁 A Common Misunderstanding

SRP does not mean:

* Every method must belong to a separate class.
* Every class must contain only one method.
* A class cannot coordinate multiple operations.
* Every small piece of functionality requires an abstraction.
* A component must be split whenever it grows beyond a certain number of lines.

A class can contain several related methods and still follow SRP.

For example, an `InvoiceCalculator` may contain methods for subtotal calculation, tax calculation, discounts, and final totals. These operations belong to the same responsibility: calculating invoice amounts.

The important question is whether the functionality represents one cohesive responsibility.

# 🗁 Violating the Single Responsibility Principle

Consider an invoice class that calculates totals, saves data, generates PDFs, and sends emails.

```javascript
class Invoice {
  constructor(items) {
    this.items = items;
  }

  calculateTotal() {
    return this.items.reduce(
      (total, item) => total + item.price * item.quantity,
      0
    );
  }

  saveToDatabase() {
    console.log("Saving invoice to database");
  }

  generatePDF() {
    console.log("Generating invoice PDF");
  }

  sendEmail() {
    console.log("Sending invoice email");
  }
}
```

This class has several unrelated reasons to change:

| Responsibility | Possible reason for change |
|---|---|
| Calculation | Pricing or tax requirements change |
| Persistence | Database technology changes |
| PDF generation | Document layout changes |
| Email delivery | Email provider changes |

The class is responsible for multiple concerns, making it harder to maintain and test.

# 🗁 Refactoring Toward SRP

Separate the invoice-related responsibilities into focused components.

```javascript
class Invoice {
  constructor(items) {
    this.items = items;
  }
}

class InvoiceCalculator {
  calculateTotal(invoice) {
    return invoice.items.reduce(
      (total, item) => total + item.price * item.quantity,
      0
    );
  }
}

class InvoiceRepository {
  save(invoice) {
    console.log("Saving invoice to database");
  }
}

class InvoicePDFGenerator {
  generate(invoice) {
    console.log("Generating invoice PDF");
  }
}

class InvoiceEmailService {
  send(invoice) {
    console.log("Sending invoice email");
  }
}
```

Each class now has a focused responsibility.

The application can coordinate these components without forcing them to own unrelated operations.

```javascript
class InvoiceApplicationService {
  constructor(
    calculator,
    repository,
    pdfGenerator,
    emailService
  ) {
    this.calculator = calculator;
    this.repository = repository;
    this.pdfGenerator = pdfGenerator;
    this.emailService = emailService;
  }

  process(invoice) {
    const total = this.calculator.calculateTotal(invoice);

    this.repository.save(invoice);
    this.pdfGenerator.generate(invoice);
    this.emailService.send(invoice);

    return total;
  }
}
```

The application service coordinates a workflow. It does not need to implement the internal details of calculation, persistence, PDF generation, or email delivery.

# 🗁 Identifying Reasons to Change

A practical way to evaluate SRP is to identify the stakeholders or business concerns that may require a component to change.

For example:

| Component | Primary stakeholder or concern |
|---|---|
| InvoiceCalculator | Finance and pricing rules |
| InvoiceRepository | Data infrastructure |
| InvoicePDFGenerator | Document and presentation requirements |
| InvoiceEmailService | Communication requirements |
| InvoiceApplicationService | Application workflow requirements |

If unrelated stakeholders frequently request changes to the same component, its responsibilities may be too broad.

This is a useful design signal, not an absolute rule that every stakeholder must have a separate class.

# 🗁 SRP in TypeScript

TypeScript provides interfaces and classes that can make responsibilities explicit.

```typescript
interface InvoiceItem {
  name: string;
  price: number;
  quantity: number;
}

interface Invoice {
  id: string;
  items: InvoiceItem[];
}

class InvoiceCalculator {
  calculateTotal(invoice: Invoice): number {
    return invoice.items.reduce(
      (total, item) => total + item.price * item.quantity,
      0
    );
  }
}

class InvoiceRepository {
  save(invoice: Invoice): void {
    console.log(`Saving invoice ${invoice.id}`);
  }
}

class InvoicePDFGenerator {
  generate(invoice: Invoice): void {
    console.log(`Generating PDF for ${invoice.id}`);
  }
}
```

The interfaces describe the invoice data structure, while the classes handle distinct operations.

A larger application could introduce repository or generator interfaces when multiple implementations or testing requirements justify them.

# 🗁 SRP in Functional Programming

SRP is not restricted to object-oriented programming.

Functional programming can apply the same principle by organizing functions and modules around cohesive responsibilities.

```javascript
const calculateTotal = (items) =>
  items.reduce(
    (total, item) => total + item.price * item.quantity,
    0
  );

const formatInvoice = (invoice) => ({
  id: invoice.id,
  total: calculateTotal(invoice.items)
});

const saveInvoice = async (invoice, database) => {
  return database.insert(invoice);
};

const sendInvoiceEmail = async (invoice, mailer) => {
  return mailer.send({
    to: invoice.customerEmail,
    subject: "Your invoice",
    body: `Invoice ${invoice.id}`
  });
};
```

Each function performs a focused operation. Related functions can be grouped into modules according to their responsibilities.

# 🗁 SRP and Module Boundaries

SRP applies at different levels of software organization.

| Level | Example |
|---|---|
| Function | Calculate an order total |
| Class | Manage invoice calculations |
| Module | Handle invoice persistence |
| Service | Coordinate payment processing |
| Package | Provide authentication functionality |
| Application | Serve a distinct business capability |

The principle remains consistent: keep responsibilities cohesive and avoid unrelated reasons for change.

# 🗁 Relationship Between SRP and Cohesion

Cohesion measures how strongly the responsibilities inside a component relate to one another.

A component with high cohesion has a clear purpose.

For example, an `OrderCalculator` might contain:

* Calculate subtotal.
* Apply discounts.
* Calculate tax.
* Calculate final total.

These operations contribute to one cohesive responsibility.

A component with low cohesion might contain:

* Calculate order totals.
* Resize uploaded images.
* Send password reset emails.
* Generate employee attendance reports.

These operations belong to unrelated concerns.

SRP encourages high cohesion by grouping related functionality together.

# 🗁 Relationship Between SRP and Coupling

Separating responsibilities can reduce unnecessary dependencies between components.

For example, changing an email provider should not require modifying invoice calculation logic.

A well-structured system allows one responsibility to evolve without unnecessarily affecting others.

However, separating everything into independent classes can also introduce excessive dependencies. The goal is not the lowest possible number of dependencies, but clear and manageable dependency boundaries.

# 🗁 When to Apply SRP

SRP is particularly valuable when:

* A class contains unrelated business operations.
* A module changes for several independent reasons.
* Unit testing requires extensive setup for unrelated behavior.
* Changes to one feature repeatedly break another feature.
* A component depends on unrelated infrastructure services.
* Multiple teams or stakeholders frequently modify the same component for different concerns.

# 🗁 When Not to Over-Apply SRP

Not every small method needs its own class.

For example, separating three closely related formatting functions into three independent services may make the application harder to understand.

Avoid unnecessary decomposition when:

* The operations are tightly related.
* The component is small and stable.
* Additional abstractions provide no meaningful flexibility.
* Splitting the component creates more coordination than value.
* The design becomes harder to navigate than the original implementation.

A good responsibility boundary should make the system easier to understand and change.

# 🗁 Practical Refactoring Workflow

Use this workflow when evaluating a component:

```mermaid
flowchart TD
    A["Inspect the Component"] --> B["List Its Responsibilities"]
    B --> C["Identify Reasons to Change"]
    C --> D{"Are the Reasons Unrelated?"}
    D -->|No| E["Keep the Responsibilities Together"]
    D -->|Yes| F["Identify Cohesive Groups"]
    F --> G["Extract Focused Components"]
    G --> H["Define Clear Interfaces"]
    H --> I["Update Dependencies"]
    I --> J["Write or Update Tests"]
    J --> K["Verify Existing Behavior"]
    E --> K
```

# 🗁 Testing SRP-Oriented Components

Focused components are generally easier to test because they require fewer unrelated dependencies.

Example:

```javascript
import { describe, it, expect } from "vitest";

class InvoiceCalculator {
  calculateTotal(items) {
    return items.reduce(
      (total, item) => total + item.price * item.quantity,
      0
    );
  }
}

describe("InvoiceCalculator", () => {
  it("calculates the total invoice amount", () => {
    const calculator = new InvoiceCalculator();

    const items = [
      { price: 100, quantity: 2 },
      { price: 50, quantity: 1 }
    ];

    expect(calculator.calculateTotal(items)).toBe(250);
  });
});
```

The test focuses entirely on calculation behavior. It does not require a database, email provider, or PDF generator.

# 🗁 Practical Exercise

Refactor the following class to follow SRP.

```javascript
class UserManager {
  createUser(user) {
    console.log("Validating user");
    console.log("Saving user to database");
    console.log("Sending welcome email");
    console.log("Generating user report");
  }

  deleteUser(id) {
    console.log(`Deleting user ${id}`);
  }

  exportUsers() {
    console.log("Exporting users to CSV");
  }
}
```

Complete these tasks:

1. Identify every responsibility in the class.
2. Determine which operations belong together.
3. Create a focused component for user validation.
4. Create a focused component for user persistence.
5. Create a focused component for email delivery.
6. Create a separate component for report generation.
7. Decide whether user export belongs in the persistence component or a separate export component.
8. Create an application service to coordinate user creation.
9. Write unit tests for the individual components.
10. Verify that existing user-management behavior remains unchanged.

# 🗁 SRP Review Checklist

Use this checklist during code review:

* [ ] Does the component have a clearly defined purpose?
* [ ] Are its methods related to the same responsibility?
* [ ] Does it have multiple unrelated reasons to change?
* [ ] Are business rules separated from infrastructure concerns where appropriate?
* [ ] Can the component be tested without unrelated dependencies?
* [ ] Are its dependencies relevant to its responsibility?
* [ ] Are component boundaries understandable?
* [ ] Has unnecessary abstraction been avoided?
* [ ] Does the refactoring preserve existing behavior?

# 🗁 Knowledge Check

1. What is the central idea behind the Single Responsibility Principle?
2. Does SRP require every class to contain only one method?
3. What is meant by a reason to change?
4. How does SRP improve cohesion?
5. Why might database persistence and invoice calculation belong in separate components?
6. Can SRP be applied to functions and modules?
7. How can unrelated responsibilities make unit testing difficult?
8. What problems can excessive class decomposition introduce?
9. How does an application service coordinate multiple focused components?
10. What is the relationship between SRP and maintainability?

# 🗁 Key Takeaways

* SRP means a component should have one cohesive responsibility and one primary reason to change.
* It does not mean a class can contain only one method.
* Responsibility boundaries should reflect related behavior and sources of change.
* High cohesion is an important outcome of applying SRP.
* Separating business logic from infrastructure concerns can improve maintainability and testability.
* SRP applies to functions, classes, modules, services, and larger architectural components.
* Avoid unnecessary decomposition and abstraction.
* The best design is one that makes change easier without introducing needless complexity.

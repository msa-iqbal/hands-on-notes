# Template Method Pattern

The **Template Method Pattern** is a behavioral design pattern that defines the skeleton of an algorithm in a base class while allowing subclasses to implement or override specific steps without changing the overall algorithm structure.

The base class controls the execution sequence, while subclasses provide implementations for selected operations.

This pattern promotes code reuse by keeping common workflow logic in one place and delegating variable behavior to subclasses.

# 🗁 Intent

Define the skeleton of an algorithm in a base class, deferring certain steps to subclasses without changing the algorithm's overall structure.

# 🗁 The Problem

Consider an application that imports data from different file formats:

* CSV.
* JSON.
* XML.
* Excel.

Although each format requires different parsing logic, the overall import workflow is similar:

1. Read the file.
2. Validate the file.
3. Parse the content.
4. Transform the data.
5. Save the records.
6. Generate an import report.

A straightforward implementation might duplicate the entire workflow in separate classes.

```typescript id="xk0z3j"
class CsvImporter {
  import(): void {
    console.log("Reading CSV");
    console.log("Validating CSV");
    console.log("Parsing CSV");
    console.log("Transforming CSV");
    console.log("Saving records");
    console.log("Generating report");
  }
}

class JsonImporter {
  import(): void {
    console.log("Reading JSON");
    console.log("Validating JSON");
    console.log("Parsing JSON");
    console.log("Transforming JSON");
    console.log("Saving records");
    console.log("Generating report");
  }
}
```

This creates several problems:

* Duplicated workflow logic.
* Inconsistent execution sequences.
* Difficult maintenance.
* Repeated bug fixes.
* Changes must be applied to multiple implementations.

# 🗁 Solution

Create an abstract base class that defines the complete algorithm.

The base class provides a template method that calls individual steps in a fixed sequence.

Subclasses implement the steps that differ between file formats.

The common workflow remains centralized, while specialized behavior stays in individual subclasses.

# 🗁 Structure

The Template Method Pattern contains three primary participants:

* **Abstract Class:** Defines the template method and common algorithm steps.
* **Concrete Class:** Implements specific algorithm steps.
* **Client:** Uses a concrete implementation through the abstract class interface.

The template method usually controls the execution sequence and may be marked as non-overridable where the programming language supports that restriction.

# 🗁 Class Diagram

```mermaid id="3yn9rw"
classDiagram
    class DataImporter {
        <<abstract>>
        +import()
        #readFile()
        #validate()
        #parse()*
        #transform()
        #save()
        #generateReport()
    }

    class CsvImporter {
        #parse()
    }

    class JsonImporter {
        #parse()
    }

    class XmlImporter {
        #parse()
    }

    DataImporter <|-- CsvImporter
    DataImporter <|-- JsonImporter
    DataImporter <|-- XmlImporter
```

# 🗁 Execution Flow

```mermaid id="x9x8op"
sequenceDiagram
    participant Client
    participant Importer as DataImporter
    participant Parser as ConcreteParser

    Client->>Importer: import()
    Importer->>Importer: readFile()
    Importer->>Importer: validate()
    Importer->>Parser: parse()
    Parser-->>Importer: Parsed data
    Importer->>Importer: transform()
    Importer->>Importer: save()
    Importer->>Importer: generateReport()
    Importer-->>Client: Import completed
```

# 🗁 TypeScript Implementation

Consider an application that imports customer records from different file formats.

**Abstract base class**

```typescript id="i0f7bk"
abstract class DataImporter {
  import(): void {
    this.readFile();

    this.validate();

    const data = this.parse();

    const transformed = this.transform(data);

    this.save(transformed);

    this.generateReport();
  }

  protected readFile(): void {
    console.log("Reading file");
  }

  protected validate(): void {
    console.log("Validating file");
  }

  protected abstract parse(): unknown[];

  protected transform(data: unknown[]): unknown[] {
    console.log("Transforming data");

    return data;
  }

  protected save(data: unknown[]): void {
    console.log("Saving records:", data.length);
  }

  protected generateReport(): void {
    console.log("Generating import report");
  }
}
```

**CSV implementation**

```typescript id="ib0gpc"
class CsvImporter extends DataImporter {
  protected parse(): unknown[] {
    console.log("Parsing CSV file");

    return [
      { name: "Alice", email: "alice@example.com" },
      { name: "Bob", email: "bob@example.com" }
    ];
  }
}
```

**JSON implementation**

```typescript id="r2vwle"
class JsonImporter extends DataImporter {
  protected parse(): unknown[] {
    console.log("Parsing JSON file");

    return [
      { name: "Charlie", email: "charlie@example.com" },
      { name: "David", email: "david@example.com" }
    ];
  }
}
```

**Client code**

```typescript id="o9t8va"
function runImport(importer: DataImporter): void {
  importer.import();
}

runImport(new CsvImporter());

runImport(new JsonImporter());
```

Both implementations follow the same workflow, but each provides its own parsing behavior.

# 🗁 Template Method and Hook Methods

A **hook** is an optional method defined in the base class that subclasses can override.

Hooks allow customization without requiring every subclass to implement additional abstract methods.

For example:

```typescript id="g44qzd"
abstract class ReportGenerator {
  generate(): void {
    this.collectData();

    if (this.shouldIncludeHeader()) {
      this.addHeader();
    }

    this.addContent();

    this.export();
  }

  protected collectData(): void {
    console.log("Collecting data");
  }

  protected shouldIncludeHeader(): boolean {
    return true;
  }

  protected addHeader(): void {
    console.log("Adding header");
  }

  protected abstract addContent(): void;

  protected export(): void {
    console.log("Exporting report");
  }
}

class SimpleReport extends ReportGenerator {
  protected shouldIncludeHeader(): boolean {
    return false;
  }

  protected addContent(): void {
    console.log("Adding simple report content");
  }
}
```

Here, `shouldIncludeHeader()` is a hook that allows subclasses to customize whether a header is included.

# 🗁 Controlling Algorithm Execution

The main purpose of a template method is to preserve the algorithm's structure.

In TypeScript, an abstract class can expose the template method while keeping implementation steps protected.

However, TypeScript does not provide a dedicated `final` keyword for methods. A subclass can still override a public or protected method if the language permits it.

To make the intended design clearer:

* Keep the template method public.
* Keep individual steps protected.
* Avoid overriding the template method in subclasses.
* Use composition when stronger enforcement of workflow boundaries is required.

# 🗁 Real-World Applications

**Data import systems**

Different file formats can share one import workflow while providing specialized parsing logic.

**Authentication workflows**

Different authentication mechanisms can share common steps:

* Validate request.
* Verify credentials.
* Create authentication context.
* Record activity.

**Report generation**

Different report types can share collection, formatting, and export steps.

**Build systems**

Different project types can share a build workflow while customizing compilation and packaging.

**Testing frameworks**

Test frameworks often use lifecycle methods around test execution:

* Setup.
* Execute test.
* Teardown.

**Application frameworks**

Frameworks may define lifecycle workflows and allow developers to customize selected steps.

# 🗁 Template Method vs Strategy

Both patterns allow behavior to vary, but they use different mechanisms.

| Template Method | Strategy |
|---|---|
| Uses inheritance | Uses composition |
| Base class defines algorithm structure | Context delegates to a strategy |
| Subclasses override selected steps | Strategies implement interchangeable algorithms |
| Workflow sequence is controlled by the base class | Behavior can be replaced through strategy selection |
| Suitable for closely related algorithm variants | Suitable for independently interchangeable algorithms |

Use Template Method when the workflow remains mostly fixed and only certain steps vary.

Use Strategy when the entire algorithm needs to be interchangeable.

# 🗁 Template Method vs Other Patterns

| Pattern | Primary purpose |
|---|---|
| Template Method | Defines an algorithm skeleton and customizable steps |
| Strategy | Encapsulates interchangeable algorithms |
| Factory Method | Delegates object creation to subclasses |
| Command | Encapsulates a request as an object |
| Decorator | Adds responsibilities through object composition |

# 🗁 Advantages

* Reuses common algorithm logic.
* Reduces duplicated code.
* Maintains a consistent execution sequence.
* Allows subclasses to customize selected steps.
* Centralizes workflow changes.
* Supports the Hollywood Principle: the base class controls the workflow and calls subclass methods when needed.

# 🗁 Disadvantages

* Relies on inheritance.
* Can create rigid class hierarchies.
* Subclasses may become coupled to base-class implementation details.
* Overriding the wrong method can break the algorithm.
* Excessive hooks can make the workflow difficult to understand.
* Changes to the base class can affect every subclass.

# 🗁 When to Use

Use the Template Method Pattern when:

* Multiple classes share the same algorithm structure.
* Some algorithm steps differ between implementations.
* You want to eliminate duplicated workflow logic.
* The execution order must remain consistent.
* Subclasses should customize selected steps rather than replace the entire algorithm.

Avoid it when implementations differ significantly or when composition provides a simpler and more flexible solution.

# 🗁 Best Practices

* Keep the template method focused on orchestration.
* Use abstract methods for mandatory implementation steps.
* Use hooks for optional customization.
* Restrict access to internal workflow steps where appropriate.
* Avoid unnecessary inheritance layers.
* Document the expected behavior of overridable methods.
* Keep subclass implementations small.
* Validate inputs before executing the workflow.
* Ensure failures do not leave partially completed operations without a defined recovery strategy.
* Consider Strategy when runtime algorithm replacement is required.

# 🗁 Testing Template Methods

Important test cases include:

**Workflow execution**

* All required steps execute.
* Steps execute in the correct order.
* Optional hooks behave correctly.
* The expected result is produced.

**Subclass behavior**

* Each concrete subclass implements required steps.
* Customization does not violate the workflow.
* Invalid implementations are detected through tests.

**Failure handling**

* Exceptions from individual steps are handled appropriately.
* Later steps do not execute after a required step fails.
* Partial changes are rolled back or recoverable when necessary.

# 🗁 Practical Exercise

Build a notification delivery workflow using the Template Method Pattern.

Create an abstract class named `NotificationProcessor`.

The workflow should contain:

1. Validate the notification.
2. Prepare the message.
3. Send the notification.
4. Record delivery status.
5. Generate a delivery report.

Implement these subclasses:

* `EmailNotificationProcessor`
* `SmsNotificationProcessor`
* `PushNotificationProcessor`

Requirements:

* Keep the workflow sequence in the base class.
* Implement channel-specific sending behavior in subclasses.
* Add a hook to determine whether delivery reporting is required.
* Handle failed delivery attempts.
* Write tests to verify execution order and failure handling.

# 🗁 Knowledge Check

**What is the primary purpose of the Template Method Pattern?**

To define an algorithm's structure in a base class while allowing subclasses to customize selected steps.

**What is a template method?**

A method that defines the overall sequence of an algorithm.

**What is a hook method?**

An optional method that subclasses can override to customize behavior.

**How does Template Method differ from Strategy?**

Template Method uses inheritance to customize selected algorithm steps, while Strategy uses composition to replace an entire algorithm.

**What is the Hollywood Principle?**

The principle that a framework controls the workflow and calls application-specific code when necessary: "Don't call us, we'll call you."

**Can a template method be implemented in TypeScript?**

Yes. Abstract classes and protected methods provide the necessary building blocks, although TypeScript does not have a dedicated `final` method modifier.

# 🗁 Key Takeaways

* Template Method is a behavioral design pattern.
* It defines an algorithm skeleton in a base class.
* Subclasses implement or customize selected steps.
* It promotes reuse of common workflow logic.
* Abstract methods represent mandatory steps.
* Hook methods provide optional customization.
* It uses inheritance rather than composition.
* It is useful for imports, reports, authentication workflows, and lifecycle management.
* Strategy is generally preferable when complete algorithms need to be interchangeable at runtime.

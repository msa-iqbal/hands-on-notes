# Interface Segregation Principle (ISP)

The Interface Segregation Principle (ISP) is the fourth principle of SOLID. It states:

> Clients should not be forced to depend on interfaces they do not use.

The principle encourages developers to create small, focused interfaces rather than large interfaces containing unrelated operations.

An interface should represent a meaningful capability that its clients actually need.

ISP reduces unnecessary dependencies, simplifies implementations, and makes software components easier to maintain and test.

# 🗁 Understanding Interface Segregation

An interface defines a contract that describes the operations available to its consumers.

When an interface contains too many unrelated operations, implementing classes may be forced to provide methods they do not need.

This creates unnecessary dependencies and can lead to:

* Empty method implementations.
* Unsupported-operation exceptions.
* Unnecessary code.
* Difficult testing.
* Tight coupling between unrelated features.
* Changes affecting components that do not use the modified functionality.

ISP addresses these problems by separating large interfaces into smaller, cohesive contracts.

# 🗁 Violating the Interface Segregation Principle

Consider a machine interface that combines printing, scanning, and faxing.

```typescript id="9v0v3g"
interface Machine {
  print(document: string): void;
  scan(document: string): void;
  fax(document: string): void;
}
```

A basic printer only supports printing.

However, it must implement all three operations.

```typescript id="j6mb2a"
class BasicPrinter implements Machine {
  print(document: string): void {
    console.log("Printing document");
  }

  scan(document: string): void {
    throw new Error("Scanning not supported");
  }

  fax(document: string): void {
    throw new Error("Faxing not supported");
  }
}
```

This implementation is unnecessarily dependent on capabilities it does not provide.

It also creates a potential Liskov Substitution Principle problem: callers may expect every `Machine` to support all three operations.

# 🗁 Refactoring Toward ISP

Separate the interface into focused capabilities.

```typescript id="d3bt9r"
interface Printer {
  print(document: string): void;
}

interface Scanner {
  scan(document: string): void;
}

interface FaxMachine {
  fax(document: string): void;
}
```

Now each implementation can depend only on the capabilities it supports.

```typescript id="q4bzv5"
class BasicPrinter implements Printer {
  print(document: string): void {
    console.log("Printing document");
  }
}

class OfficeMachine implements Printer, Scanner, FaxMachine {
  print(document: string): void {
    console.log("Printing document");
  }

  scan(document: string): void {
    console.log("Scanning document");
  }

  fax(document: string): void {
    console.log("Faxing document");
  }
}
```

The basic printer implements only `Printer`, while the office machine implements all three capabilities.

This design provides clearer contracts and avoids unnecessary operations.

# 🗁 Fat Interfaces and Role Interfaces

A fat interface contains many operations that may not be relevant to every consumer.

For example:

```typescript id="r1a4ws"
interface UserService {
  createUser(): void;
  updateUser(): void;
  deleteUser(): void;
  authenticateUser(): void;
  resetPassword(): void;
  generateUserReport(): void;
  exportUsers(): void;
}
```

Different consumers may require only a subset of these operations.

A reporting component does not necessarily need permission to delete users. An authentication component does not need reporting functionality.

ISP encourages defining role-specific interfaces.

```typescript id="6f3v6z"
interface UserCreator {
  createUser(): void;
}

interface UserUpdater {
  updateUser(): void;
}

interface UserAuthenticator {
  authenticateUser(): void;
}

interface PasswordResetter {
  resetPassword(): void;
}

interface UserReporter {
  generateUserReport(): void;
}

interface UserExporter {
  exportUsers(): void;
}
```

A class can implement several interfaces if it genuinely provides those capabilities.

The important distinction is that each client can depend on the smallest suitable contract.

# 🗁 ISP and Client-Specific Interfaces

Consider an application with three clients:

* An administration dashboard.
* An authentication service.
* A reporting service.

Each client requires different user operations.

```mermaid id="x4b9pw"
flowchart TD
    A["User Management Capabilities"]
    A --> B["User Administration Interface"]
    A --> C["Authentication Interface"]
    A --> D["Reporting Interface"]
    B --> E["Administration Dashboard"]
    C --> F["Authentication Service"]
    D --> G["Reporting Service"]
```

The clients depend on the capabilities they actually need.

This reduces coupling and prevents unrelated interface changes from affecting every consumer.

# 🗁 ISP in JavaScript

JavaScript does not provide native interfaces in the same way as TypeScript.

However, the principle can be implemented through composition and capability-oriented objects.

```javascript id="u5kq1n"
class Printer {
  print(document) {
    console.log(`Printing: ${document}`);
  }
}

class Scanner {
  scan(document) {
    console.log(`Scanning: ${document}`);
  }
}

class BasicPrinter {
  constructor() {
    this.printer = new Printer();
  }

  print(document) {
    this.printer.print(document);
  }
}

class OfficeMachine {
  constructor() {
    this.printer = new Printer();
    this.scanner = new Scanner();
  }

  print(document) {
    this.printer.print(document);
  }

  scan(document) {
    this.scanner.scan(document);
  }
}
```

Each object exposes the operations it supports.

JavaScript developers can also use documentation, runtime validation, and tests to verify capability contracts.

# 🗁 ISP and Dependency Injection

ISP improves dependency injection by allowing components to receive narrowly scoped dependencies.

Consider a reporting service that only needs to retrieve users.

A broad dependency might expose many unnecessary operations:

```typescript id="e0gmcb"
interface UserManager {
  createUser(user: User): void;
  deleteUser(id: string): void;
  updateUser(user: User): void;
  getUsers(): User[];
}
```

A focused interface is better:

```typescript id="x1m0rp"
interface UserReader {
  getUsers(): User[];
}

interface User {
  id: string;
  name: string;
}

class UserReportService {
  constructor(
    private readonly userReader: UserReader
  ) {}

  generate(): string[] {
    return this.userReader.getUsers().map(
      user => user.name
    );
  }
}
```

The reporting service cannot accidentally depend on user deletion or modification operations through this contract.

This improves dependency clarity and reduces the service's required permissions at the interface level.

# 🗁 ISP and the Principle of Least Privilege

ISP has a useful relationship with the security principle of least privilege.

The principle of least privilege recommends granting a component only the permissions necessary to perform its task.

Similarly, ISP recommends exposing only the operations a client needs.

For example:

| Client | Required capability |
|---|---|
| User report service | Read users |
| Account administration | Create, update, and delete users |
| Authentication service | Verify credentials |
| Password recovery | Reset passwords |

Separating interfaces can make permission boundaries clearer.

However, interface segregation alone does not enforce runtime authorization. Access control must still be implemented separately.

# 🗁 ISP and Microservices

ISP is useful when designing service contracts and API boundaries.

A service should expose cohesive capabilities rather than forcing every consumer to depend on a large, unrelated API surface.

For example:

* An identity service handles authentication and identity.
* A reporting service handles report generation.
* A notification service handles message delivery.
* An order service handles order operations.

This does not mean every interface should become a separate microservice.

The principle concerns dependency boundaries, not deployment boundaries.

# 🗁 ISP and the Other SOLID Principles

| Principle | Relationship with ISP |
|---|---|
| SRP | Focused interfaces support cohesive responsibilities |
| OCP | Small contracts make it easier to introduce compatible implementations |
| LSP | Implementations should honor the capabilities promised by each interface |
| ISP | Clients depend only on the operations they need |
| DIP | High-level components depend on appropriate abstractions |

ISP and SRP are closely related but address different concerns.

SRP focuses on reasons a component changes. ISP focuses on the dependencies exposed to clients.

# 🗁 Common ISP Mistakes

**Creating too many tiny interfaces**

An interface with one method is not automatically good design. Split interfaces when doing so creates meaningful capability boundaries.

**Duplicating contracts unnecessarily**

Several interfaces with identical operations may create confusion if they represent the same responsibility.

**Using interfaces only to satisfy a rule**

An abstraction should solve a real design problem rather than exist merely to increase the number of interfaces.

**Combining unrelated interfaces into a large interface**

A class may implement several focused interfaces, but clients should not be forced to depend on an unnecessarily broad combined contract.

**Confusing interface segregation with microservices**

Small interfaces do not require independent services, deployments, or databases.

**Assuming ISP provides security automatically**

A narrow interface reduces exposed capabilities at the design level, but runtime authorization is still required.

# 🗁 Practical Refactoring Workflow

Use this workflow when evaluating a large interface.

```mermaid id="f4a6qx"
flowchart TD
    A["Inspect an Existing Interface"] --> B["List All Operations"]
    B --> C["Identify Its Clients"]
    C --> D["Determine Each Client's Required Operations"]
    D --> E{"Are Unused Operations Exposed?"}
    E -->|No| F["Keep the Interface"]
    E -->|Yes| G["Group Related Capabilities"]
    G --> H["Create Focused Interfaces"]
    H --> I["Update Implementations"]
    I --> J["Update Client Dependencies"]
    J --> K["Run Contract and Unit Tests"]
    F --> K
```

# 🗁 Testing Segregated Interfaces

Focused interfaces make it easier to create small test doubles.

Example:

```typescript id="m1m5cg"
import { describe, it, expect, vi } from "vitest";

interface UserReader {
  getUsers(): string[];
}

class UserReportService {
  constructor(
    private readonly userReader: UserReader
  ) {}

  generate(): string[] {
    return this.userReader.getUsers();
  }
}

describe("UserReportService", () => {
  it("retrieves users through the reader interface", () => {
    const userReader: UserReader = {
      getUsers: vi.fn().mockReturnValue([
        "Alice",
        "Bob"
      ])
    };

    const service = new UserReportService(userReader);

    expect(service.generate()).toEqual([
      "Alice",
      "Bob"
    ]);

    expect(userReader.getUsers).toHaveBeenCalled();
  });
});
```

The test double only implements the operation required by the reporting service.

There is no need to provide unrelated user-management methods.

# 🗁 Practical Exercise

Design a document management system with these requirements:

* Some users can read documents.
* Some users can create documents.
* Some users can edit documents.
* Some users can delete documents.
* Administrators can perform all operations.
* A reporting service can only read documents.

Complete these tasks:

1. Create one large `DocumentManager` interface.
2. Implement a read-only document client.
3. Identify unsupported operations and unnecessary dependencies.
4. Split the interface into focused capabilities.
5. Create `DocumentReader`, `DocumentCreator`, `DocumentEditor`, and `DocumentDeleter` interfaces.
6. Implement a read-only client using only `DocumentReader`.
7. Implement an administrator that supports all required capabilities.
8. Inject the read-only interface into the reporting service.
9. Write unit tests for the individual clients.
10. Verify that each client depends only on the operations it needs.

# 🗁 ISP Review Checklist

* [ ] Are interfaces focused on cohesive capabilities?
* [ ] Do clients depend only on required operations?
* [ ] Are unsupported-operation implementations avoided?
* [ ] Are unrelated methods separated?
* [ ] Can implementations support multiple capabilities where appropriate?
* [ ] Are dependency boundaries clear?
* [ ] Are interfaces small enough to understand but not unnecessarily fragmented?
* [ ] Are client dependencies covered by tests?
* [ ] Are runtime permissions enforced independently where necessary?
* [ ] Does the design reduce coupling without introducing needless complexity?

# 🗁 Knowledge Check

1. What does the Interface Segregation Principle state?
2. What is a fat interface?
3. Why should clients avoid depending on unused methods?
4. How does ISP improve testability?
5. What is a role-specific interface?
6. How does ISP relate to the Single Responsibility Principle?
7. Can one class implement multiple focused interfaces?
8. How does ISP support dependency injection?
9. Why does interface segregation not automatically enforce security?
10. Why should developers avoid creating excessive tiny interfaces?

# 🗁 Key Takeaways

* ISP prevents clients from depending on operations they do not need.
* Large interfaces can create unnecessary coupling and unsupported implementations.
* Focused interfaces represent meaningful capabilities.
* A class can implement multiple interfaces when it provides those capabilities.
* ISP improves dependency injection, testing, and maintainability.
* Interface segregation applies to application contracts and API design.
* Small interfaces should remain cohesive and meaningful.
* The goal is simpler dependencies, not the maximum possible number of interfaces.

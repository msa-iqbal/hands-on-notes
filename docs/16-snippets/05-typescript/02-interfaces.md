# TypeScript Interfaces

An interface in TypeScript defines the structure and contract that an object should follow. It describes the expected properties, their types, and optionally the methods an object must provide.

Interfaces help create reusable object definitions, improve type safety, and establish consistent contracts across an application.

# 🗁 Creating an Interface

Use the `interface` keyword to define an interface.

```typescript
interface User {
    id: number;
    name: string;
    email: string;
    isActive: boolean;
}
```

Create an object that follows the interface:

```typescript
const user: User = {
    id: 101,
    name: "Muhammad",
    email: "user@example.com",
    isActive: true
};
```

TypeScript checks that the object contains the required properties with compatible types.

```typescript
interface Product {
    id: number;
    name: string;
    price: number;
}

// Valid
const product: Product = {
    id: 1,
    name: "Laptop",
    price: 75000
};

// Type error: required properties are missing
// const invalidProduct: Product = {
//     id: 2,
//     name: "Keyboard"
// };
```

# 🗁 Interface Properties

Interfaces can define properties with different types.

```typescript
interface Employee {
    id: number;
    name: string;
    department: string;
    salary: number;
    isActive: boolean;
}
```

Use the interface to type an object:

```typescript
const employee: Employee = {
    id: 1001,
    name: "Muhammad",
    department: "IT",
    salary: 50000,
    isActive: true
};
```

# 🗁 Optional Properties

Use the `?` modifier to make a property optional.

```typescript
interface User {
    id: number;
    name: string;
    email?: string;
    phone?: string;
}
```

Objects can omit optional properties:

```typescript
const user: User = {
    id: 101,
    name: "Muhammad"
};
```

They can also include them:

```typescript
const anotherUser: User = {
    id: 102,
    name: "Ali",
    email: "ali@example.com",
    phone: "01700000000"
};
```

When accessing an optional property, account for the possibility of `undefined`.

```typescript
if (user.email !== undefined) {
    console.log(user.email.toLowerCase());
}
```

# 🗁 Readonly Properties

The `readonly` modifier prevents a property from being reassigned after object initialization through that typed reference.

```typescript
interface User {
    readonly id: number;
    name: string;
}

const user: User = {
    id: 101,
    name: "Muhammad"
};

user.name = "Iqbal";

// Type error
// user.id = 102;
```

Readonly properties are useful for identifiers, configuration values, and other data that should not be reassigned.

`readonly` is a compile-time restriction. It does not automatically freeze an object at runtime.

# 🗁 Interface Methods

Interfaces can describe methods that an implementing object must provide.

```typescript
interface User {
    id: number;
    name: string;

    greet(): string;
}
```

Implement the method:

```typescript
const user: User = {
    id: 101,
    name: "Muhammad",

    greet() {
        return `Hello, ${this.name}`;
    }
};

console.log(user.greet());
```

Method signatures can also accept parameters:

```typescript
interface Calculator {
    add(a: number, b: number): number;
    subtract(a: number, b: number): number;
}

const calculator: Calculator = {
    add(a, b) {
        return a + b;
    },

    subtract(a, b) {
        return a - b;
    }
};
```

# 🗁 Function Type Interfaces

An interface can describe the signature of a function.

```typescript
interface AddFunction {
    (a: number, b: number): number;
}

const add: AddFunction = (a, b) => {
    return a + b;
};

console.log(add(10, 20));
```

Another example:

```typescript
interface Logger {
    (message: string, level: string): void;
}

const log: Logger = (message, level) => {
    console.log(`[${level}] ${message}`);
};

log("Application started", "INFO");
```

Function type interfaces are useful when multiple functions must follow the same signature.

# 🗁 Extending Interfaces

An interface can extend another interface using the `extends` keyword.

```typescript
interface Person {
    name: string;
    age: number;
}

interface Employee extends Person {
    employeeId: number;
    department: string;
}
```

The child interface inherits the properties of the parent interface.

```typescript
const employee: Employee = {
    name: "Muhammad",
    age: 28,
    employeeId: 1001,
    department: "IT"
};
```

Multiple interfaces can be extended:

```typescript
interface Person {
    name: string;
}

interface EmployeeDetails {
    employeeId: number;
}

interface Manager extends Person, EmployeeDetails {
    teamSize: number;
}

const manager: Manager = {
    name: "Muhammad",
    employeeId: 1001,
    teamSize: 8
};
```

Interface inheritance helps avoid repeating common property definitions.

# 🗁 Interface Inheritance Diagram

```mermaid
classDiagram
    class Person {
        +string name
        +number age
    }

    class Employee {
        +number employeeId
        +string department
    }

    class Manager {
        +number teamSize
    }

    Person <|-- Employee
    Employee <|-- Manager
```

# 🗁 Multiple Interface Extension

An interface can extend several interfaces simultaneously.

```typescript
interface Identifiable {
    id: number;
}

interface Timestamped {
    createdAt: Date;
}

interface User extends Identifiable, Timestamped {
    name: string;
}
```

An object implementing `User` must satisfy all three interfaces.

```typescript
const user: User = {
    id: 101,
    name: "Muhammad",
    createdAt: new Date()
};
```

# 🗁 Interface Implementation in Classes

Classes can implement interfaces using the `implements` keyword.

```typescript
interface User {
    id: number;
    name: string;

    greet(): string;
}

class Admin implements User {
    constructor(
        public id: number,
        public name: string
    ) {}

    greet(): string {
        return `Welcome, ${this.name}`;
    }
}

const admin = new Admin(101, "Muhammad");

console.log(admin.greet());
```

A class implementing an interface must provide the required public instance members.

Interfaces do not create runtime objects or implementation code. They describe contracts checked by TypeScript.

# 🗁 Implementing Multiple Interfaces

A class can implement multiple interfaces.

```typescript
interface Identifiable {
    id: number;
}

interface Printable {
    print(): void;
}

class Invoice implements Identifiable, Printable {
    constructor(public id: number) {}

    print(): void {
        console.log(`Invoice #${this.id}`);
    }
}

const invoice = new Invoice(5001);

invoice.print();
```

The class must satisfy the requirements of every implemented interface.

# 🗁 Extending Interfaces Versus Implementing Interfaces

These two concepts serve different purposes.

| Feature | `extends` | `implements` |
|---|---|---|
| Used with | Interfaces and classes | Classes |
| Purpose | Inherit or combine type members | Enforce a structural contract |
| Adds implementation | No | No |
| Supports multiple interfaces | Yes | Yes |
| Runtime behavior | None | None |

Interface extension:

```typescript
interface Person {
    name: string;
}

interface Employee extends Person {
    employeeId: number;
}
```

Class implementation:

```typescript
interface Printable {
    print(): void;
}

class Report implements Printable {
    print(): void {
        console.log("Printing report");
    }
}
```

# 🗁 Index Signatures

An index signature describes the types of properties accessed through a dynamic key.

```typescript
interface UserScores {
    [username: string]: number;
}
```

Create an object with dynamic property names:

```typescript
const scores: UserScores = {
    Muhammad: 95,
    Ali: 88,
    Hasan: 92
};
```

Access values:

```typescript
console.log(scores["Muhammad"]);
```

A number index signature:

```typescript
interface NumberCollection {
    [index: number]: string;
}

const names: NumberCollection = [
    "Muhammad",
    "Ali",
    "Hasan"
];
```

String and number index signatures can coexist, but the number index value type must be compatible with the string index value type because JavaScript converts numeric property keys to strings.

Example:

```typescript
interface Collection {
    [key: string]: string | number;
    [index: number]: string;
}
```

# 🗁 Combining Index Signatures with Known Properties

An interface can contain explicitly declared properties and an index signature.

```typescript
interface Configuration {
    name: string;
    version: number;
    [key: string]: string | number;
}

const config: Configuration = {
    name: "Application",
    version: 1,
    environment: "production",
    port: 3000
};
```

Every explicitly declared property must be compatible with the index signature's value type.

# 🗁 Optional Method Properties

Methods can also be optional.

```typescript
interface User {
    name: string;
    login?(): void;
}
```

An object may implement the optional method:

```typescript
const user: User = {
    name: "Muhammad",

    login() {
        console.log("User logged in");
    }
};
```

Or omit it:

```typescript
const guest: User = {
    name: "Guest"
};
```

Check whether an optional method exists before calling it:

```typescript
user.login?.();
```

# 🗁 Optional Parameters in Interface Methods

Method parameters can be optional.

```typescript
interface SearchService {
    search(query: string, limit?: number): string[];
}
```

Implementation:

```typescript
const searchService: SearchService = {
    search(query, limit = 10) {
        return [`Searching for ${query}, limit ${limit}`];
    }
};

searchService.search("TypeScript");
searchService.search("TypeScript", 20);
```

# 🗁 Readonly Arrays in Interfaces

Interfaces can define readonly arrays.

```typescript
interface Team {
    name: string;
    members: readonly string[];
}
```

Example:

```typescript
const team: Team = {
    name: "Development",
    members: ["Muhammad", "Ali", "Hasan"]
};

// Reading is allowed
console.log(team.members[0]);

// Modification is not allowed
// team.members.push("Rahim");
```

The readonly restriction applies to the array through that reference.

# 🗁 Generic Interfaces

Interfaces can use generics to define reusable structures that work with different data types.

```typescript
interface ApiResponse<T> {
    success: boolean;
    data: T;
    message: string;
}
```

Use the interface with different types:

```typescript
const userResponse: ApiResponse<string> = {
    success: true,
    data: "Muhammad",
    message: "User loaded"
};

const numberResponse: ApiResponse<number[]> = {
    success: true,
    data: [10, 20, 30],
    message: "Numbers loaded"
};
```

Generic interfaces are particularly useful for API responses, repositories, data containers, and reusable application components.

# 🗁 Generic Interfaces with Multiple Parameters

An interface can accept multiple generic parameters.

```typescript
interface KeyValuePair<K, V> {
    key: K;
    value: V;
}
```

Example:

```typescript
const user: KeyValuePair<number, string> = {
    key: 101,
    value: "Muhammad"
};

const settings: KeyValuePair<string, boolean> = {
    key: "darkMode",
    value: true
};
```

# 🗁 Generic Interface Constraints

Generic parameters can be constrained using `extends`.

```typescript
interface Repository<T extends { id: number }> {
    getById(id: number): T | undefined;
    save(item: T): void;
}
```

An example implementation:

```typescript
interface User {
    id: number;
    name: string;
}

class UserRepository implements Repository<User> {
    private users: User[] = [];

    getById(id: number): User | undefined {
        return this.users.find(user => user.id === id);
    }

    save(item: User): void {
        this.users.push(item);
    }
}
```

The constraint ensures that the generic type includes an `id` property of type `number`.

# 🗁 Interface for API Data

Interfaces are commonly used to describe data returned by APIs.

```typescript
interface Address {
    street: string;
    city: string;
    country: string;
}

interface User {
    id: number;
    name: string;
    email: string;
    address: Address;
}
```

Example API response:

```typescript
const user: User = {
    id: 101,
    name: "Muhammad",
    email: "user@example.com",
    address: {
        street: "Main Road",
        city: "Gazipur",
        country: "Bangladesh"
    }
};
```

An interface helps describe the expected response structure, but it does not validate JSON received at runtime.

Use a runtime validation library or explicit validation logic when API data must be verified.

# 🗁 Nested Interfaces

Interfaces can reference other interfaces.

```typescript
interface Department {
    id: number;
    name: string;
}

interface Employee {
    id: number;
    name: string;
    department: Department;
}
```

Example:

```typescript
const employee: Employee = {
    id: 1001,
    name: "Muhammad",
    department: {
        id: 10,
        name: "Information Technology"
    }
};
```

Nested interfaces help organize complex data structures into smaller reusable definitions.

# 🗁 Declaration Merging

TypeScript supports declaration merging for interfaces.

When multiple interfaces with the same name are declared in the same scope, their members are combined.

```typescript
interface User {
    id: number;
}

interface User {
    name: string;
    email: string;
}
```

The resulting `User` interface contains all three properties.

```typescript
const user: User = {
    id: 101,
    name: "Muhammad",
    email: "user@example.com"
};
```

Declaration merging is useful when extending existing type declarations, especially in library and framework integrations.

However, avoid unnecessary repeated declarations in ordinary application code because they can make type definitions harder to locate and maintain.

# 🗁 Extending Third-Party Types

Declaration merging can extend an existing interface from a library when its declaration is designed to support augmentation.

For example, augmenting a module declaration:

```typescript
export {};

declare module "some-library" {
    interface UserOptions {
        applicationName?: string;
    }
}
```

The module name and interface must match the actual library declarations. Module augmentation should be used only when the library's type structure supports it.

# 🗁 Interface Versus Type Alias

Interfaces and type aliases both describe types, but they have different capabilities.

| Feature | Interface | Type Alias |
|---|---|---|
| Object structure | Yes | Yes |
| Optional properties | Yes | Yes |
| Readonly properties | Yes | Yes |
| Method signatures | Yes | Yes |
| Extending object structures | `extends` | Intersections with `&` |
| Implemented by classes | Yes | Yes, when compatible |
| Union types | No direct declaration | Yes |
| Primitive aliases | No | Yes |
| Tuple aliases | No direct declaration | Yes |
| Declaration merging | Yes | No |
| Generic types | Yes | Yes |

Interface example:

```typescript
interface User {
    id: number;
    name: string;
}
```

Equivalent object type alias:

```typescript
type User = {
    id: number;
    name: string;
};
```

Use interfaces when defining object contracts that may be extended or declaration-merged. Use type aliases when describing unions, intersections, tuples, primitives, or more complex type expressions.

Both are valid for many object shapes. Consistency within a project is important.

# 🗁 Interfaces and Structural Typing

TypeScript uses structural typing rather than requiring objects to explicitly declare that they implement an interface.

```typescript
interface Person {
    name: string;
    age: number;
}

const employee = {
    name: "Muhammad",
    age: 28,
    department: "IT"
};

const person: Person = employee;
```

This assignment is valid because `employee` contains the required properties.

An object literal assigned directly to an interface can receive an excess property check:

```typescript
interface Person {
    name: string;
    age: number;
}

// Excess property error
// const person: Person = {
//     name: "Muhammad",
//     age: 28,
//     department: "IT"
// };
```

Assigning through a variable with a compatible structure is valid. Excess property checks are an additional check on fresh object literals, not a general exact-object guarantee.

# 🗁 Common Interface Design Patterns

**User and administrator contracts:**

```typescript
interface User {
    id: number;
    name: string;
    email: string;
}

interface Admin extends User {
    permissions: string[];
    role: "admin";
}
```

**Service contracts:**

```typescript
interface UserService {
    getUser(id: number): Promise<User | undefined>;
    createUser(user: User): Promise<User>;
    deleteUser(id: number): Promise<boolean>;
}
```

**Repository contracts:**

```typescript
interface Repository<T> {
    findAll(): Promise<T[]>;
    findById(id: number): Promise<T | undefined>;
    create(item: T): Promise<T>;
    delete(id: number): Promise<void>;
}
```

**Event handler contracts:**

```typescript
interface EventHandler<T> {
    handle(event: T): void;
}
```

These patterns help separate contracts from implementation details.

# 🗁 Common Interface Mistakes

**Missing required properties:**

```typescript
interface User {
    id: number;
    name: string;
}

// Type error
// const user: User = { id: 101 };
```

Provide every required property.

**Incorrect property types:**

```typescript
interface Product {
    price: number;
}

// Type error
// const product: Product = { price: "100" };
```

Use the declared type or an appropriate conversion.

**Confusing optional properties with nullable properties:**

```typescript
interface User {
    email?: string;
    phone: string | null;
}
```

* `email?` means the property may be absent or `undefined`.
* `phone: string | null` means the property is required, but its value may be `null`.

**Assuming readonly means deeply immutable:**

```typescript
interface User {
    readonly address: {
        city: string;
    };
}

const user: User = {
    address: {
        city: "Gazipur"
    }
};

// Property reassignment is prohibited
// user.address = { city: "Dhaka" };

// Nested property mutation is allowed
user.address.city = "Dhaka";
```

Readonly is shallow unless nested types are also made readonly.

**Assuming interfaces validate API responses:**

```typescript
interface User {
    id: number;
    name: string;
}

// This assertion does not validate the response.
const user = JSON.parse('{"id":"wrong","name":123}') as User;
```

Use runtime validation to verify external data.

# 🗁 Interface Best Practices

* Give interfaces descriptive and meaningful names.
* Keep interfaces focused on a clear responsibility.
* Reuse common property structures through interface extension.
* Use optional properties only when a property can genuinely be absent.
* Use `readonly` for values that should not be reassigned.
* Prefer specific property types over `any`.
* Use generics for reusable data structures and service contracts.
* Keep nested interfaces organized and reusable.
* Use declaration merging intentionally.
* Avoid unnecessarily large interfaces.
* Separate API data contracts from internal domain models when their requirements differ.
* Remember that interfaces provide compile-time checking, not runtime validation.
* Document complex contracts when their intended behavior is not obvious.

# 🗁 Quick Reference

| Syntax | Purpose |
|---|---|
| `interface User {}` | Declare an interface |
| `name: string` | Required property |
| `name?: string` | Optional property |
| `readonly id: number` | Readonly property |
| `greet(): void` | Method signature |
| `(value: string): void` | Function signature |
| `interface Admin extends User {}` | Extend an interface |
| `class User implements Person {}` | Implement an interface |
| `[key: string]: number` | String index signature |
| `interface Box<T> {}` | Generic interface |
| `interface A extends B, C {}` | Extend multiple interfaces |
| `interface User {}` declared again | Declaration merging |

# 🗁 Official Documentation

* [TypeScript Interfaces](https://www.typescriptlang.org/docs/handbook/2/objects.html)
* [TypeScript Object Types](https://www.typescriptlang.org/docs/handbook/2/objects.html)
* [TypeScript Generics](https://www.typescriptlang.org/docs/handbook/2/generics.html)
* [TypeScript Classes](https://www.typescriptlang.org/docs/handbook/2/classes.html)
* [TypeScript Declaration Merging](https://www.typescriptlang.org/docs/handbook/declaration-merging.html)
* [TypeScript Module Augmentation](https://www.typescriptlang.org/docs/handbook/declaration-merging.html#module-augmentation)

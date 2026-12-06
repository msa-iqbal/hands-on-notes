# TypeScript Objects

Objects are fundamental data structures in TypeScript. They store related data as key-value pairs and can represent entities such as users, products, configurations, API responses, and application state.

TypeScript extends JavaScript objects with a static type system. It allows developers to describe object properties, property types, optional fields, readonly properties, index signatures, methods, and nested structures.

This makes object-oriented data modeling more predictable and helps detect invalid property access and assignments during development.

# 🗁 Object Type Basics

An object contains properties that associate keys with values.

JavaScript example:

```javascript
const user = {
    id: 101,
    name: "Muhammad",
    email: "user@example.com",
    active: true
};
```

TypeScript can infer the object structure automatically:

```typescript
const user = {
    id: 101,
    name: "Muhammad",
    email: "user@example.com",
    active: true
};
```

TypeScript infers the following property types:

* `id`: number
* `name`: string
* `email`: string
* `active`: boolean

The inferred object type prevents assigning incompatible values.

```typescript
const user = {
    id: 101,
    name: "Muhammad"
};

// Valid
user.name = "Iqbal";

// Type error
// user.id = "102";

// Type error because the property does not exist
// user.email = "user@example.com";
```

# 🗁 Explicit Object Type Annotations

An object type can be declared directly.

```typescript
let user: {
    id: number;
    name: string;
    email: string;
    active: boolean;
};

user = {
    id: 101,
    name: "Muhammad",
    email: "user@example.com",
    active: true
};
```

Every required property must be present, and each property must have a compatible value.

```typescript
// Type error: missing required properties
// user = {
//     id: 102,
//     name: "Ali"
// };
```

Explicit object annotations are useful when a variable receives values from different parts of an application.

# 🗁 Object Type Aliases

A type alias gives a reusable name to an object type.

```typescript
type User = {
    id: number;
    name: string;
    email: string;
    active: boolean;
};
```

Use the alias to declare variables:

```typescript
const user: User = {
    id: 101,
    name: "Muhammad",
    email: "user@example.com",
    active: true
};
```

The same type can be reused across functions and other declarations.

```typescript
function getUser(): User {
    return {
        id: 101,
        name: "Muhammad",
        email: "user@example.com",
        active: true
    };
}

function displayUser(user: User): void {
    console.log(user.name);
}
```

Type aliases are useful for reusable object models, especially when multiple parts of an application share the same data structure.

# 🗁 Object Interfaces

Interfaces describe the expected structure of an object.

```typescript
interface Product {
    id: number;
    name: string;
    price: number;
    available: boolean;
}
```

Usage:

```typescript
const product: Product = {
    id: 1,
    name: "Keyboard",
    price: 1200,
    available: true
};
```

Interfaces are particularly useful for defining object contracts, class implementations, and reusable application models.

Type aliases and interfaces both support object type modeling. Their differences are covered in the interfaces documentation.

# 🗁 Optional Properties

Optional properties may be omitted when creating an object.

Use `?` after a property name.

```typescript
interface User {
    id: number;
    name: string;
    email?: string;
}
```

Both objects are valid:

```typescript
const user1: User = {
    id: 101,
    name: "Muhammad"
};

const user2: User = {
    id: 102,
    name: "Ali",
    email: "ali@example.com"
};
```

Accessing an optional property produces a type that includes `undefined`.

```typescript
const email = user1.email;

// string | undefined
```

Use optional chaining or conditional checks when accessing optional values.

```typescript
if (user1.email !== undefined) {
    console.log(user1.email.toLowerCase());
}
```

Optional properties are useful for incomplete profiles, optional configuration values, and partially populated API responses.

# 🗁 Readonly Properties

The `readonly` modifier prevents a property from being reassigned after object initialization.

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

Readonly properties are useful for identifiers and values that should not be modified through a particular object reference.

Readonly is a compile-time restriction. It does not automatically make nested objects immutable or freeze an object at runtime.

# 🗁 Optional and Readonly Properties Together

A property can be both optional and readonly.

```typescript
interface Configuration {
    readonly id: number;
    readonly createdAt: Date;
    description?: string;
}
```

Usage:

```typescript
const config: Configuration = {
    id: 1,
    createdAt: new Date(),
    description: "Production configuration"
};
```

The `description` property may be omitted or changed, while the readonly properties cannot be reassigned.

# 🗁 Nested Objects

Objects can contain other objects as property values.

```typescript
interface Address {
    street: string;
    city: string;
    country: string;
}

interface User {
    id: number;
    name: string;
    address: Address;
}
```

Usage:

```typescript
const user: User = {
    id: 101,
    name: "Muhammad",
    address: {
        street: "Main Road",
        city: "Gazipur",
        country: "Bangladesh"
    }
};
```

Access nested properties using dot notation:

```typescript
console.log(user.address.city);
console.log(user.address.country);
```

Nested objects help organize related information into meaningful structures.

# 🗁 Optional Nested Objects

A nested object can be optional.

```typescript
interface User {
    id: number;
    name: string;
    address?: {
        city: string;
        country: string;
    };
}
```

A user can be created without an address:

```typescript
const user: User = {
    id: 101,
    name: "Muhammad"
};
```

Use optional chaining to access nested properties safely:

```typescript
const city = user.address?.city;
```

The result has the type `string | undefined`.

# 🗁 Arrays Inside Objects

Object properties can contain arrays.

```typescript
interface User {
    id: number;
    name: string;
    skills: string[];
}
```

Usage:

```typescript
const user: User = {
    id: 101,
    name: "Muhammad",
    skills: [
        "JavaScript",
        "TypeScript",
        "Node.js"
    ]
};
```

Arrays can also contain objects.

```typescript
interface Product {
    id: number;
    name: string;
    price: number;
}

interface Order {
    id: number;
    products: Product[];
}
```

Usage:

```typescript
const order: Order = {
    id: 5001,
    products: [
        {
            id: 1,
            name: "Keyboard",
            price: 1200
        },
        {
            id: 2,
            name: "Mouse",
            price: 600
        }
    ]
};
```

# 🗁 Object Methods

An object can contain methods as properties.

```typescript
interface User {
    name: string;

    greet(): string;
}
```

Usage:

```typescript
const user: User = {
    name: "Muhammad",

    greet() {
        return `Hello, ${this.name}`;
    }
};

console.log(user.greet());
```

A method can also accept parameters.

```typescript
interface Calculator {
    add(a: number, b: number): number;
    subtract(a: number, b: number): number;
}
```

Implementation:

```typescript
const calculator: Calculator = {
    add(a, b) {
        return a + b;
    },

    subtract(a, b) {
        return a - b;
    }
};
```

# 🗁 Function Properties in Objects

A property can contain a function value.

```typescript
interface User {
    name: string;
    greet: () => string;
}
```

Usage:

```typescript
const user: User = {
    name: "Muhammad",

    greet: () => "Hello!"
};
```

Method syntax and function-property syntax are both valid, but their `this` behavior can differ.

An arrow function captures `this` lexically, while a regular method has its own call-dependent `this` behavior.

# 🗁 Object Type with Function Parameters

Objects can be used as function parameters.

```typescript
interface User {
    id: number;
    name: string;
    email: string;
}

function displayUser(user: User): void {
    console.log(`ID: ${user.id}`);
    console.log(`Name: ${user.name}`);
    console.log(`Email: ${user.email}`);
}

displayUser({
    id: 101,
    name: "Muhammad",
    email: "user@example.com"
});
```

This approach provides clear contracts between functions and their callers.

# 🗁 Returning Objects from Functions

A function can explicitly declare an object return type.

```typescript
interface User {
    id: number;
    name: string;
    active: boolean;
}

function createUser(): User {
    return {
        id: 101,
        name: "Muhammad",
        active: true
    };
}
```

TypeScript also infers object return types when no explicit annotation is provided.

```typescript
function createProduct() {
    return {
        id: 1,
        name: "Keyboard",
        price: 1200
    };
}

const product = createProduct();
```

Use explicit return types when they improve API clarity or enforce a specific contract.

# 🗁 Object Type with Union Properties

An object property can accept multiple types through a union.

```typescript
interface User {
    id: number;
    name: string;
    phone: string | number;
}
```

Usage:

```typescript
const user1: User = {
    id: 101,
    name: "Muhammad",
    phone: "01700000000"
};

const user2: User = {
    id: 102,
    name: "Ali",
    phone: 1700000000
};
```

Use narrowing when operating on union properties.

```typescript
function formatPhone(phone: string | number): string {
    if (typeof phone === "number") {
        return phone.toString();
    }

    return phone.trim();
}
```

# 🗁 Object Type with Literal Properties

Literal types restrict a property to a specific set of values.

```typescript
interface User {
    id: number;
    name: string;
    role: "admin" | "editor" | "user";
    status: "active" | "inactive";
}
```

Usage:

```typescript
const user: User = {
    id: 101,
    name: "Muhammad",
    role: "admin",
    status: "active"
};
```

Invalid literal values produce type errors.

```typescript
// Type error: "manager" is not an allowed role
// const role: User["role"] = "manager";
```

Literal properties are useful for roles, statuses, application modes, and configuration options.

# 🗁 Object Index Signatures

An index signature describes the type of properties when their names are not known in advance.

```typescript
interface StringDictionary {
    [key: string]: string;
}
```

Usage:

```typescript
const translations: StringDictionary = {
    hello: "Hello",
    goodbye: "Goodbye",
    welcome: "Welcome"
};
```

Every property value must be a string.

A numeric index signature can describe objects with numeric keys.

```typescript
interface ScoreDictionary {
    [key: number]: number;
}

const scores: ScoreDictionary = {
    101: 90,
    102: 85,
    103: 95
};
```

JavaScript object keys are strings or symbols at runtime. Numeric property names are converted to strings, while TypeScript supports numeric index signatures to describe numeric access patterns.

# 🗁 Index Signatures with Known Properties

An index signature can coexist with explicitly declared properties.

```typescript
interface User {
    id: number;
    name: string;
    [key: string]: string | number;
}
```

Usage:

```typescript
const user: User = {
    id: 101,
    name: "Muhammad",
    age: 28,
    department: "IT"
};
```

The index signature must be compatible with the declared properties.

This is invalid:

```typescript
interface InvalidUser {
    id: number;

    // Type error:
    // The string index signature must also allow number.
    // [key: string]: string;
}
```

Index signatures are useful for dictionaries and dynamic metadata, but overly broad index signatures can weaken type safety.

# 🗁 The keyof Operator with Objects

The `keyof` operator creates a union of an object's property names.

```typescript
interface User {
    id: number;
    name: string;
    email: string;
}

type UserKeys = keyof User;
```

Result:

```typescript
type UserKeys = "id" | "name" | "email";
```

Use it to restrict function parameters to valid object keys.

```typescript
function getProperty<T, K extends keyof T>(
    object: T,
    key: K
): T[K] {
    return object[key];
}

const user = {
    id: 101,
    name: "Muhammad",
    active: true
};

const name = getProperty(user, "name");
const active = getProperty(user, "active");
```

Invalid property names are rejected:

```typescript
// Type error
// getProperty(user, "email");
```

# 🗁 Indexed Access Types

Indexed access types extract the type of a property.

```typescript
interface User {
    id: number;
    name: string;
    email: string;
}

type UserName = User["name"];
type UserId = User["id"];
```

Result:

```typescript
type UserName = string;
type UserId = number;
```

Extract multiple property types:

```typescript
type UserIdentity = User["id" | "name"];
```

Result:

```typescript
type UserIdentity = number | string;
```

Extract all property value types:

```typescript
type UserValues = User[keyof User];
```

Result:

```typescript
type UserValues = number | string;
```

Indexed access types are useful for deriving types from existing object definitions.

# 🗁 Generic Object Types

Generic object types allow the same structure to work with different data types.

```typescript
interface ApiResponse<T> {
    data: T;
    success: boolean;
    message: string;
}
```

Use the generic type with a user object:

```typescript
interface User {
    id: number;
    name: string;
}

type UserResponse = ApiResponse<User>;
```

Use it with an array:

```typescript
type UserListResponse = ApiResponse<User[]>;
```

Use it with another data model:

```typescript
interface Product {
    id: number;
    name: string;
    price: number;
}

type ProductResponse = ApiResponse<Product>;
```

Generic object types are useful for reusable API responses, pagination, data containers, and application state.

# 🗁 Object Type Composition

Object types can be combined using intersections.

```typescript
type Identity = {
    id: number;
};

type Profile = {
    name: string;
    email: string;
};

type User = Identity & Profile;
```

The resulting type contains all properties:

```typescript
const user: User = {
    id: 101,
    name: "Muhammad",
    email: "user@example.com"
};
```

Multiple object types can be combined:

```typescript
type Timestamped = {
    createdAt: Date;
    updatedAt: Date;
};

type Entity = Identity & Profile & Timestamped;
```

Intersections are useful for composing reusable object structures.

Be aware that conflicting property types can produce an impossible or unexpected resulting type.

```typescript
type First = {
    id: number;
};

type Second = {
    id: string;
};

type Combined = First & Second;

// Combined["id"] is never because
// number and string cannot both be satisfied.
```

# 🗁 Extending Object Types

Interfaces can extend other interfaces to reuse object structures.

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

Usage:

```typescript
const employee: Employee = {
    name: "Muhammad",
    age: 28,
    employeeId: 1001,
    department: "IT"
};
```

An interface can extend multiple interfaces:

```typescript
interface Identity {
    id: number;
}

interface Contact {
    email: string;
}

interface User extends Identity, Contact {
    name: string;
}
```

Interface extension is useful for building related object models.

# 🗁 Object Destructuring

Destructuring extracts properties from objects into variables.

```typescript
interface User {
    id: number;
    name: string;
    email: string;
}

const user: User = {
    id: 101,
    name: "Muhammad",
    email: "user@example.com"
};

const { id, name, email } = user;
```

Destructured variables retain their inferred types.

Rename a property:

```typescript
const { name: userName } = user;
```

Provide a default value for an optional property:

```typescript
interface Profile {
    name: string;
    nickname?: string;
}

const profile: Profile = {
    name: "Muhammad"
};

const {
    nickname = "Guest"
} = profile;
```

# 🗁 Object Spread Syntax

The spread operator copies enumerable own properties from an object into another object.

```typescript
const user = {
    id: 101,
    name: "Muhammad"
};

const updatedUser = {
    ...user,
    active: true
};
```

The resulting object contains all three properties.

**Override existing properties**

```typescript
const updated = {
    ...user,
    name: "Iqbal"
};
```

Properties appearing later in the object literal take precedence.

**Combine multiple objects**

```typescript
const identity = {
    id: 101
};

const profile = {
    name: "Muhammad",
    email: "user@example.com"
};

const user = {
    ...identity,
    ...profile
};
```

Spread syntax creates a shallow copy. Nested objects remain shared references unless they are copied separately.

# 🗁 Object Destructuring in Function Parameters

Object destructuring can be used directly in function parameters.

```typescript
interface User {
    id: number;
    name: string;
    email: string;
}

function displayUser({ id, name }: User): void {
    console.log(id);
    console.log(name);
}
```

Optional properties can have default values.

```typescript
interface Options {
    host: string;
    port?: number;
}

function connect({
    host,
    port = 3000
}: Options): void {
    console.log(`Connecting to ${host}:${port}`);
}

connect({
    host: "localhost"
});
```

This pattern is common in functions that accept configuration objects.

# 🗁 Object Equality and References

JavaScript objects are reference values.

Two objects with identical properties are not necessarily equal.

```typescript
const first = {
    id: 101
};

const second = {
    id: 101
};

console.log(first === second); // false
```

Each object has a different reference.

Assigning one object to another variable copies the reference:

```typescript
const original = {
    name: "Muhammad"
};

const reference = original;

reference.name = "Iqbal";

console.log(original.name); // Iqbal
```

TypeScript does not change JavaScript's object reference behavior.

# 🗁 Excess Property Checks

TypeScript checks object literals for unexpected properties when they are assigned to a type or passed directly to a function.

```typescript
interface User {
    id: number;
    name: string;
}

const user: User = {
    id: 101,
    name: "Muhammad"
};
```

An extra property in a fresh object literal produces an error:

```typescript
// Type error: "email" is not declared in User
// const user: User = {
//     id: 101,
//     name: "Muhammad",
//     email: "user@example.com"
// };
```

However, assigning an existing variable can behave differently because TypeScript uses structural typing.

```typescript
const source = {
    id: 101,
    name: "Muhammad",
    email: "user@example.com"
};

const user: User = source;
```

This assignment is valid because `source` contains all required properties of `User`.

Excess property checks are an additional check for fresh object literals, not a general exact-object-type system.

# 🗁 Object Type Narrowing

Object properties can be narrowed through runtime checks.

```typescript
interface User {
    id: number;
    name: string;
    email?: string;
}

function displayEmail(user: User): void {
    if (user.email !== undefined) {
        console.log(user.email.toLowerCase());
    }
}
```

The `in` operator can check whether an object contains a property.

```typescript
function displayContact(
    contact: { email: string } | { phone: string }
): void {
    if ("email" in contact) {
        console.log(contact.email);
    } else {
        console.log(contact.phone);
    }
}
```

TypeScript narrows the object type based on the check.

# 🗁 Object Types with Discriminated Unions

A discriminated union uses a shared literal property to distinguish between object variants.

```typescript
type Payment =
    | {
        method: "card";
        cardNumber: string;
    }
    | {
        method: "bank";
        accountNumber: string;
    }
    | {
        method: "cash";
        receivedAmount: number;
    };
```

Process each variant:

```typescript
function processPayment(payment: Payment): void {
    switch (payment.method) {
        case "card":
            console.log(payment.cardNumber);
            break;

        case "bank":
            console.log(payment.accountNumber);
            break;

        case "cash":
            console.log(payment.receivedAmount);
            break;
    }
}
```

The `method` property identifies the correct object structure.

This pattern is useful for payment methods, application states, API responses, and event models.

# 🗁 Object Types and the object Type

TypeScript has an `object` type that represents non-primitive values.

```typescript
let value: object;

value = {};
value = [];
value = new Date();
value = () => {};
```

Primitive values are not assignable to `object`.

```typescript
// Type errors
// value = "hello";
// value = 100;
// value = true;
```

The `object` type does not describe specific properties.

```typescript
const user: object = {
    id: 101,
    name: "Muhammad"
};

// Property access is not allowed because
// the declared type does not describe "name".
// user.name;
```

Use a specific object type, interface, or type alias when property access and validation are required.

# 🗁 Object Types and Record

`Record<K, T>` creates an object type with specified keys and value types.

```typescript
type UserRoles = Record<string, string>;

const roles: UserRoles = {
    muhammad: "admin",
    ali: "editor"
};
```

For fixed keys:

```typescript
type Environment = "development" | "production";

type EnvironmentConfig = Record<
    Environment,
    {
        host: string;
        port: number;
    }
>;
```

Usage:

```typescript
const config: EnvironmentConfig = {
    development: {
        host: "localhost",
        port: 3000
    },

    production: {
        host: "example.com",
        port: 443
    }
};
```

`Record` is useful for dynamic dictionaries and strongly typed lookup objects.

# 🗁 Object.freeze and Runtime Immutability

TypeScript's `readonly` modifier provides compile-time protection. JavaScript provides `Object.freeze()` for runtime protection of an object's own properties.

```typescript
const config = Object.freeze({
    host: "localhost",
    port: 3000
});

// TypeScript rejects this reassignment:
// config.port = 8080;
```

`Object.freeze()` is shallow. Nested objects are not automatically frozen.

```typescript
const settings = Object.freeze({
    database: {
        host: "localhost"
    }
});

// The nested object is not frozen by the outer freeze.
settings.database.host = "database.example.com";
```

Runtime immutability requirements may need additional handling for nested structures.

# 🗁 Common Object Modeling Patterns

**User model**

```typescript
interface User {
    readonly id: number;
    name: string;
    email: string;
    active: boolean;
    createdAt: Date;
}
```

**Product model**

```typescript
interface Product {
    readonly id: number;
    name: string;
    price: number;
    stock: number;
    category: string;
}
```

**Application configuration**

```typescript
interface AppConfig {
    readonly appName: string;
    readonly version: string;
    debug: boolean;
    port: number;
}
```

**API response**

```typescript
interface ApiResponse<T> {
    success: boolean;
    data: T;
    message: string;
}
```

**Pagination metadata**

```typescript
interface Pagination {
    page: number;
    limit: number;
    total: number;
    totalPages: number;
}
```

**Paginated response**

```typescript
interface PaginatedResponse<T> {
    data: T[];
    pagination: Pagination;
}
```

These patterns provide reusable structures for common application requirements.

# 🗁 Common Object Type Mistakes

**Using `object` instead of a specific type**

```typescript
const user: object = {
    id: 101,
    name: "Muhammad"
};
```

The `object` type does not expose the properties. Prefer a dedicated interface or type alias.

**Forgetting optional property handling**

```typescript
interface User {
    email?: string;
}
```

An optional property may be `undefined`. Check it before using string methods.

**Confusing readonly with runtime immutability**

Readonly prevents reassignment through a particular TypeScript type. It does not freeze the object at runtime.

**Assuming spread creates a deep copy**

Object spread creates a shallow copy. Nested objects may still reference the same values.

**Using overly broad index signatures**

```typescript
interface Settings {
    [key: string]: any;
}
```

Using `any` removes important type checking. Prefer specific value types or `unknown` when the value structure is not known.

**Ignoring conflicting intersection properties**

Combining two object types with incompatible property types can produce `never` for the conflicting property.

**Assuming TypeScript object types are exact**

TypeScript generally uses structural typing. An object can contain additional properties and still be assignable to a compatible object type through an existing variable.

# 🗁 Object Type Best Practices

* Use interfaces or type aliases for reusable object structures.
* Prefer specific object types over the broad `object` type.
* Use optional properties only when omission is valid.
* Use `readonly` for properties that should not be reassigned.
* Model nested data with separate reusable types.
* Use index signatures only when dynamic keys are genuinely required.
* Avoid unnecessary use of `any`.
* Use `unknown` for values that require validation.
* Use `keyof` and indexed access types to derive property types.
* Use generic object types for reusable data structures.
* Use discriminated unions for objects with multiple variants.
* Use `Pick` and `Omit` to derive related object models.
* Remember that object spread is shallow.
* Distinguish compile-time readonly restrictions from runtime immutability.
* Validate external data before trusting its structure.
* Keep object models aligned with actual application requirements.

# 🗁 Quick Reference

| Feature | Syntax | Purpose |
|---|---|---|
| Object type | `{ id: number }` | Defines object properties |
| Type alias | `type User = { ... }` | Creates a reusable object type |
| Interface | `interface User { ... }` | Defines an object contract |
| Optional property | `email?: string` | Allows property omission |
| Readonly property | `readonly id: number` | Prevents property reassignment |
| Nested object | `address: Address` | Represents nested data |
| Array property | `skills: string[]` | Stores an array in an object |
| Method | `greet(): string` | Defines an object method |
| Index signature | `[key: string]: string` | Supports dynamic property names |
| Key extraction | `keyof User` | Creates a union of property keys |
| Indexed access | `User["name"]` | Extracts a property type |
| Intersection | `A & B` | Combines object types |
| Generic object | `ApiResponse<T>` | Creates reusable generic structures |
| Object spread | `{ ...user }` | Copies enumerable own properties |
| Object freeze | `Object.freeze(value)` | Freezes own properties at runtime |

# 🗁 Official Documentation

* [TypeScript Object Types](https://www.typescriptlang.org/docs/handbook/2/objects.html)
* [TypeScript Everyday Types](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html)
* [TypeScript Interfaces](https://www.typescriptlang.org/docs/handbook/2/objects.html#interfaces)
* [TypeScript Type Manipulation](https://www.typescriptlang.org/docs/handbook/2/types-from-types.html)
* [TypeScript Generics](https://www.typescriptlang.org/docs/handbook/2/generics.html)
* [TypeScript Utility Types](https://www.typescriptlang.org/docs/handbook/utility-types.html)
* [MDN: Working with Objects](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Working_with_objects)
* [MDN: Object.freeze()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/freeze)

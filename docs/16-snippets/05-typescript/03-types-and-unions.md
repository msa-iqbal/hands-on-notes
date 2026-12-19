# TypeScript Types and Unions

TypeScript provides several ways to create, combine, transform, and narrow types. Type aliases, union types, intersection types, discriminated unions, and conditional types help model complex application data while maintaining static type safety.

This document covers practical techniques for designing and working with reusable TypeScript types.

# 🗁 Type Aliases

A type alias creates a reusable name for an existing type or type expression.

Use the `type` keyword:

```typescript
type Username = string;
type UserId = number;

let username: Username = "Muhammad";
let userId: UserId = 101;
```

Type aliases can represent primitive types, objects, arrays, tuples, functions, unions, and intersections.

Object type:

```typescript
type User = {
    id: number;
    name: string;
    email: string;
};

const user: User = {
    id: 101,
    name: "Muhammad",
    email: "user@example.com"
};
```

Array type:

```typescript
type Scores = number[];

const scores: Scores = [80, 90, 95];
```

Tuple type:

```typescript
type Coordinate = [number, number];

const point: Coordinate = [10, 20];
```

Function type:

```typescript
type Calculator = (a: number, b: number) => number;

const add: Calculator = (a, b) => a + b;
```

# 🗁 Union Types

A union type allows a value to belong to one of several possible types.

Use the pipe (`|`) operator.

```typescript
type UserId = string | number;

let id: UserId = 101;

id = "USER-101";
```

A union can contain multiple types:

```typescript
type Value = string | number | boolean;

let value: Value = "Hello";

value = 100;
value = true;
```

Union types are useful when a variable, function parameter, or API field can legitimately contain different types.

# 🗁 Union Types with Objects

A union can represent different object structures.

```typescript
type Admin = {
    id: number;
    name: string;
    permissions: string[];
};

type Customer = {
    id: number;
    name: string;
    purchaseCount: number;
};

type User = Admin | Customer;
```

Both object types share `id` and `name`, but their additional properties differ.

```typescript
const user: User = {
    id: 101,
    name: "Muhammad",
    permissions: ["read", "write"]
};
```

Only properties safely available on every union member can be accessed without narrowing.

```typescript
console.log(user.name);

// Type error without narrowing:
// console.log(user.permissions);
```

# 🗁 Union Type Narrowing

Type narrowing helps TypeScript determine which member of a union is currently being used.

**Using `typeof`:**

```typescript
function printValue(value: string | number): void {
    if (typeof value === "string") {
        console.log(value.toUpperCase());
    } else {
        console.log(value.toFixed(2));
    }
}

printValue("typescript");
printValue(25.5);
```

**Using `instanceof`:**

```typescript
function formatDate(value: Date | string): string {
    if (value instanceof Date) {
        return value.toISOString();
    }

    return value.toUpperCase();
}
```

**Using the `in` operator:**

```typescript
type Admin = {
    name: string;
    permissions: string[];
};

type Customer = {
    name: string;
    purchaseCount: number;
};

function describeUser(user: Admin | Customer): void {
    if ("permissions" in user) {
        console.log(user.permissions.join(", "));
    } else {
        console.log(user.purchaseCount);
    }
}
```

**Using equality checks:**

```typescript
function greet(name: string | null): void {
    if (name === null) {
        console.log("Guest");
    } else {
        console.log(`Hello ${name}`);
    }
}
```

# 🗁 Intersection Types

An intersection type combines multiple types into a single type.

Use the ampersand (`&`) operator.

```typescript
type Person = {
    name: string;
    age: number;
};

type Employee = {
    employeeId: number;
    department: string;
};

type Staff = Person & Employee;
```

An object using `Staff` must satisfy every property requirement.

```typescript
const staff: Staff = {
    name: "Muhammad",
    age: 28,
    employeeId: 1001,
    department: "IT"
};
```

Intersection types are useful for combining reusable object structures.

# 🗁 Multiple Intersections

Multiple types can be combined into one type.

```typescript
type Identifiable = {
    id: number;
};

type Timestamped = {
    createdAt: Date;
};

type Auditable = {
    createdBy: string;
};

type Record = Identifiable & Timestamped & Auditable;
```

Example:

```typescript
const record: Record = {
    id: 101,
    createdAt: new Date(),
    createdBy: "Muhammad"
};
```

# 🗁 Union Versus Intersection

Union and intersection types solve different problems.

| Feature | Union (`|`) | Intersection (`&`) |
|---|---|---|
| Meaning | One of the specified types | All combined type requirements |
| Object behavior | Matches a union member | Combines required properties |
| Typical use | Alternative structures | Composing structures |
| Narrowing | Often required | Usually unnecessary for combined members |
| Example | `string \| number` | `Person & Employee` |

Union example:

```typescript
type Value = string | number;

let value: Value = "Hello";
value = 100;
```

Intersection example:

```typescript
type User = {
    name: string;
};

type Admin = {
    permissions: string[];
};

type AdminUser = User & Admin;
```

# 🗁 Literal Union Types

Literal union types restrict a value to a specific set of allowed values.

```typescript
type Status = "pending" | "approved" | "rejected";

let orderStatus: Status = "pending";

orderStatus = "approved";

// Type error:
// orderStatus = "completed";
```

Numeric literal union:

```typescript
type HttpStatus = 200 | 201 | 400 | 404 | 500;

let statusCode: HttpStatus = 200;
```

Boolean literal union:

```typescript
type EnabledState = true | false;

let enabled: EnabledState = true;
```

Literal unions are useful for status values, roles, directions, configuration options, and application states.

# 🗁 Discriminated Unions

A discriminated union combines object types that share a common property with different literal values.

The shared property is called the discriminant or tag.

```typescript
type LoadingState = {
    status: "loading";
};

type SuccessState = {
    status: "success";
    data: string[];
};

type ErrorState = {
    status: "error";
    message: string;
};

type RequestState =
    | LoadingState
    | SuccessState
    | ErrorState;
```

Handle each state using a switch statement:

```typescript
function handleRequest(state: RequestState): void {
    switch (state.status) {
        case "loading":
            console.log("Loading...");
            break;

        case "success":
            console.log(state.data);
            break;

        case "error":
            console.error(state.message);
            break;
    }
}
```

TypeScript narrows the object type based on the `status` property.

Discriminated unions are especially useful for:

* API request states.
* Authentication states.
* Payment workflows.
* Form submission states.
* Application events.
* Complex business processes.

# 🗁 Exhaustive Checking

Exhaustive checking ensures that every possible union member is handled.

Use the `never` type to detect missing cases.

```typescript
type PaymentStatus =
    | "pending"
    | "processing"
    | "completed"
    | "failed";

function processPayment(status: PaymentStatus): string {
    switch (status) {
        case "pending":
            return "Payment is pending";

        case "processing":
            return "Payment is processing";

        case "completed":
            return "Payment completed";

        case "failed":
            return "Payment failed";

        default: {
            const exhaustiveCheck: never = status;
            return exhaustiveCheck;
        }
    }
}
```

If another status is added without updating the switch statement, TypeScript reports an error at the `never` assignment.

This technique is valuable when handling business-critical states.

# 🗁 Optional and Nullable Types

Optional and nullable properties represent different situations.

Optional property:

```typescript
type User = {
    name: string;
    email?: string;
};
```

The property may be absent or have the value `undefined`.

Nullable property:

```typescript
type User = {
    name: string;
    email: string | null;
};
```

The property is required, but its value may be `null`.

Both conditions:

```typescript
type User = {
    name: string;
    email?: string | null;
};
```

This property may be absent, `undefined`, or `null`.

Handle these values safely:

```typescript
function displayEmail(email?: string | null): void {
    if (email == null) {
        console.log("Email is unavailable");
        return;
    }

    console.log(email.toLowerCase());
}
```

The loose equality check `email == null` matches both `null` and `undefined`.

# 🗁 Type Aliases with Generics

Type aliases can accept generic parameters.

```typescript
type Response<T> = {
    success: boolean;
    data: T;
};
```

Use different data types:

```typescript
type User = {
    id: number;
    name: string;
};

const userResponse: Response<User> = {
    success: true,
    data: {
        id: 101,
        name: "Muhammad"
    }
};

const numberResponse: Response<number[]> = {
    success: true,
    data: [10, 20, 30]
};
```

Generic type aliases help create reusable structures without duplicating definitions.

# 🗁 Generic Type Constraints

Generic parameters can be restricted using `extends`.

```typescript
type Entity = {
    id: number;
};

type Repository<T extends Entity> = {
    findById(id: number): T | undefined;
    save(item: T): void;
};
```

Example:

```typescript
type User = {
    id: number;
    name: string;
};

const userRepository: Repository<User> = {
    findById(id) {
        if (id === 101) {
            return {
                id: 101,
                name: "Muhammad"
            };
        }

        return undefined;
    },

    save(user) {
        console.log("Saved:", user.name);
    }
};
```

The constraint ensures that every supplied type contains an `id` property of type `number`.

# 🗁 Type Predicates

A type predicate defines a function that tells TypeScript when a value belongs to a particular type.

The syntax is:

```typescript
function functionName(value: unknown): value is SomeType {
    // Validation logic
}
```

Example:

```typescript
function isString(value: unknown): value is string {
    return typeof value === "string";
}

function printValue(value: string | number): void {
    if (isString(value)) {
        console.log(value.toUpperCase());
    } else {
        console.log(value.toFixed(2));
    }
}
```

Type predicates are useful for reusable validation and narrowing logic.

# 🗁 Custom Object Type Guards

Create a type guard for a particular object structure.

```typescript
type User = {
    id: number;
    name: string;
};

function isUser(value: unknown): value is User {
    if (typeof value !== "object" || value === null) {
        return false;
    }

    if (!("id" in value) || !("name" in value)) {
        return false;
    }

    return (
        typeof value.id === "number" &&
        typeof value.name === "string"
    );
}
```

Use the type guard:

```typescript
const data: unknown = {
    id: 101,
    name: "Muhammad"
};

if (isUser(data)) {
    console.log(data.name.toUpperCase());
}
```

Type predicates communicate the result of validation to TypeScript. Their implementation must genuinely verify the claimed structure.

# 🗁 `keyof` Operator

The `keyof` operator creates a union of the property names of a type.

```typescript
type User = {
    id: number;
    name: string;
    email: string;
};

type UserKeys = keyof User;
```

The resulting type is:

```typescript
type UserKeys = "id" | "name" | "email";
```

Use it to restrict property names:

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
    email: "user@example.com"
};

const username = getProperty(user, "name");
const userId = getProperty(user, "id");
```

Invalid property names are rejected:

```typescript
// Type error:
// getProperty(user, "address");
```

# 🗁 Indexed Access Types

Indexed access types retrieve the type of a property from another type.

```typescript
type User = {
    id: number;
    name: string;
    email: string;
};

type UserName = User["name"];
type UserId = User["id"];
```

The resulting types are:

```typescript
type UserName = string;
type UserId = number;
```

Retrieve multiple property types:

```typescript
type UserIdentity = User["id" | "name"];
```

The resulting type is:

```typescript
type UserIdentity = number | string;
```

Access array element types:

```typescript
type Scores = number[];

type Score = Scores[number];
```

The resulting `Score` type is `number`.

# 🗁 `typeof` in Type Positions

The `typeof` operator can derive a type from an existing variable or value.

```typescript
const user = {
    id: 101,
    name: "Muhammad",
    active: true
};

type User = typeof user;
```

The `User` type is derived from the structure of the variable.

This helps avoid duplicating object definitions.

Example with configuration:

```typescript
const configuration = {
    environment: "production",
    port: 3000,
    debug: false
};

type Configuration = typeof configuration;
```

The inferred properties of this `const` object are not automatically literal types. Use `as const` when literal preservation and readonly properties are required.

```typescript
const configuration = {
    environment: "production",
    port: 3000,
    debug: false
} as const;

type Configuration = typeof configuration;
```

# 🗁 `as const` Assertions

A const assertion preserves literal values and adds readonly behavior to object properties and array elements.

```typescript
const roles = ["admin", "editor", "viewer"] as const;

type Role = typeof roles[number];
```

The resulting type is:

```typescript
type Role = "admin" | "editor" | "viewer";
```

Object example:

```typescript
const settings = {
    theme: "dark",
    language: "en",
    notifications: true
} as const;

type Settings = typeof settings;
```

This technique is useful for creating types from configuration objects and fixed collections of values.

# 🗁 Template Literal Types

Template literal types generate string types from other literal types.

```typescript
type Color = "red" | "green" | "blue";

type ColorClass = `bg-${Color}`;
```

The resulting type accepts:

```typescript
let colorClass: ColorClass = "bg-red";

colorClass = "bg-green";
colorClass = "bg-blue";
```

Combining multiple unions:

```typescript
type Size = "small" | "large";
type Variant = "primary" | "secondary";

type ButtonClass = `${Size}-${Variant}`;
```

Possible values include:

```typescript
type ButtonClass =
    | "small-primary"
    | "small-secondary"
    | "large-primary"
    | "large-secondary";
```

Template literal types are useful for event names, CSS classes, route patterns, and naming conventions.

# 🗁 Template Literal Type Utilities

TypeScript provides built-in string manipulation types.

| Utility | Purpose |
|---|---|
| `Uppercase<T>` | Converts string literals to uppercase |
| `Lowercase<T>` | Converts string literals to lowercase |
| `Capitalize<T>` | Capitalizes the first character |
| `Uncapitalize<T>` | Lowercases the first character |

Example:

```typescript
type Role = "admin";

type UpperRole = Uppercase<Role>;
type LowerRole = Lowercase<"ADMIN">;
type CapitalRole = Capitalize<"developer">;
type UncapitalRole = Uncapitalize<"Developer">;
```

Resulting types:

```typescript
type UpperRole = "ADMIN";
type LowerRole = "admin";
type CapitalRole = "Developer";
type UncapitalRole = "developer";
```

# 🗁 Conditional Types

Conditional types select a type based on a type relationship.

Syntax:

```typescript
type Result<T> = T extends SomeType
    ? TrueType
    : FalseType;
```

Example:

```typescript
type IsString<T> = T extends string ? true : false;

type A = IsString<string>;
type B = IsString<number>;
```

Result:

```typescript
type A = true;
type B = false;
```

Conditional types are useful for building reusable type transformations.

# 🗁 Conditional Types with Unions

Conditional types distribute over union types when the checked type is a naked type parameter.

```typescript
type ToArray<T> = T extends unknown ? T[] : never;

type Result = ToArray<string | number>;
```

The resulting type is:

```typescript
type Result = string[] | number[];
```

To prevent distribution, wrap the checked type in a tuple.

```typescript
type ToArray<T> = [T] extends [unknown] ? T[] : never;

type Result = ToArray<string | number>;
```

The resulting type is:

```typescript
type Result = (string | number)[];
```

# 🗁 The `infer` Keyword

The `infer` keyword declares a type variable inside a conditional type.

It allows TypeScript to extract a type from another type.

Extract a function's return type:

```typescript
type ReturnTypeOf<T> =
    T extends (...args: never[]) => infer R
        ? R
        : never;

type AddFunction = (a: number, b: number) => number;

type Result = ReturnTypeOf<AddFunction>;
```

The resulting type is `number`.

Extract an array element type:

```typescript
type ElementType<T> =
    T extends (infer U)[]
        ? U
        : never;

type Names = string[];

type Name = ElementType<Names>;
```

The resulting type is `string`.

Extract a promise value:

```typescript
type AwaitedValue<T> =
    T extends Promise<infer U>
        ? U
        : T;

type Result = AwaitedValue<Promise<string>>;
```

The resulting type is `string`.

# 🗁 Mapped Types

Mapped types create new types by transforming the properties of an existing type.

```typescript
type User = {
    id: number;
    name: string;
    email: string;
};

type OptionalUser = {
    [K in keyof User]?: User[K];
};
```

The resulting type is equivalent to:

```typescript
type OptionalUser = {
    id?: number;
    name?: string;
    email?: string;
};
```

Make all properties readonly:

```typescript
type ReadonlyUser = {
    readonly [K in keyof User]: User[K];
};
```

Remove readonly:

```typescript
type MutableUser = {
    -readonly [K in keyof ReadonlyUser]: ReadonlyUser[K];
};
```

Mapped types are useful for creating reusable transformations.

# 🗁 Key Remapping in Mapped Types

The `as` clause can rename or filter properties in mapped types.

Create properties with a `get` prefix:

```typescript
type User = {
    id: number;
    name: string;
};

type Getters<T> = {
    [K in keyof T as `get${Capitalize<string & K>}`]:
        () => T[K];
};
```

The resulting type is:

```typescript
type UserGetters = Getters<User>;

// Equivalent structure:
// {
//     getId: () => number;
//     getName: () => string;
// }
```

Filter properties using `never`:

```typescript
type RemoveEmail<T> = {
    [K in keyof T as K extends "email" ? never : K]: T[K];
};

type User = {
    id: number;
    name: string;
    email: string;
};

type PublicUser = RemoveEmail<User>;
```

The resulting type contains only `id` and `name`.

# 🗁 Type Composition

Type composition combines existing types to create new structures.

Using intersections:

```typescript
type BaseEntity = {
    id: number;
};

type User = BaseEntity & {
    name: string;
    email: string;
};

type Product = BaseEntity & {
    title: string;
    price: number;
};
```

Using interfaces:

```typescript
interface BaseEntity {
    id: number;
}

interface User extends BaseEntity {
    name: string;
    email: string;
}
```

Both approaches encourage reusable type definitions.

# 🗁 Type Composition with Unions and Intersections

Unions and intersections can be combined.

```typescript
type EmailContact = {
    email: string;
};

type PhoneContact = {
    phone: string;
};

type Contact = EmailContact | PhoneContact;

type VerifiedContact = Contact & {
    verified: boolean;
};
```

A valid object must satisfy the verification requirement and at least one contact structure.

```typescript
const contact: VerifiedContact = {
    email: "user@example.com",
    verified: true
};
```

# 🗁 Utility Types

TypeScript includes built-in utility types for common transformations.

Consider this type:

```typescript
interface User {
    id: number;
    name: string;
    email: string;
    age?: number;
}
```

Common utility types:

| Utility Type | Purpose |
|---|---|
| `Partial<T>` | Makes all properties optional |
| `Required<T>` | Makes all properties required |
| `Readonly<T>` | Makes all properties readonly |
| `Pick<T, K>` | Selects specified properties |
| `Omit<T, K>` | Removes specified properties |
| `Record<K, T>` | Creates an object type with specified keys and values |
| `Exclude<T, U>` | Removes assignable members from a union |
| `Extract<T, U>` | Keeps assignable members from a union |
| `NonNullable<T>` | Removes `null` and `undefined` |
| `ReturnType<T>` | Extracts a function return type |
| `Parameters<T>` | Extracts function parameter types |
| `Awaited<T>` | Recursively unwraps promise-like types |

Examples:

```typescript
type PartialUser = Partial<User>;

type RequiredUser = Required<User>;

type ReadonlyUser = Readonly<User>;

type UserPreview = Pick<User, "id" | "name">;

type PublicUser = Omit<User, "email">;
```

These utilities are particularly useful for creating API request types, update payloads, and reusable application models.

# 🗁 Combining Types for API Responses

A reusable API response can combine generic types and intersections.

```typescript
type ApiMetadata = {
    success: boolean;
    message: string;
};

type ApiResponse<T> = ApiMetadata & {
    data: T;
};
```

Define a user:

```typescript
type User = {
    id: number;
    name: string;
    email: string;
};
```

Create a response:

```typescript
const response: ApiResponse<User> = {
    success: true,
    message: "User retrieved successfully",
    data: {
        id: 101,
        name: "Muhammad",
        email: "user@example.com"
    }
};
```

This pattern keeps shared response properties consistent across API endpoints.

# 🗁 Modeling Application States

Discriminated unions are particularly effective for representing application state.

```typescript
type AsyncState<T> =
    | {
        status: "idle";
    }
    | {
        status: "loading";
    }
    | {
        status: "success";
        data: T;
    }
    | {
        status: "error";
        error: string;
    };
```

Use it with different data types:

```typescript
type User = {
    id: number;
    name: string;
};

type UserState = AsyncState<User[]>;
```

Handle each state:

```typescript
function renderUsers(state: UserState): void {
    switch (state.status) {
        case "idle":
            console.log("Waiting to load users");
            break;

        case "loading":
            console.log("Loading users");
            break;

        case "success":
            console.log(state.data);
            break;

        case "error":
            console.error(state.error);
            break;
    }
}
```

This approach prevents unrelated or contradictory state combinations, such as a successful state without data.

# 🗁 Practical Example: Form Data Types

Use separate types for form input and validated application data.

```typescript
type RegistrationInput = {
    name: string;
    email: string;
    password: string;
};

type RegistrationResult = {
    userId: number;
    name: string;
    email: string;
    createdAt: Date;
};
```

A registration function:

```typescript
function registerUser(
    input: RegistrationInput
): RegistrationResult {
    return {
        userId: 101,
        name: input.name,
        email: input.email,
        createdAt: new Date()
    };
}
```

The input and result types describe different stages of the workflow.

Actual validation of email addresses, passwords, and other user input must still happen at runtime.

# 🗁 Common Mistakes

* Using an intersection when a union is intended.
* Accessing a property that is not shared by every union member.
* Forgetting to narrow `unknown` before using it.
* Using `any` instead of a safer type.
* Confusing optional properties with nullable properties.
* Assuming a type assertion converts a runtime value.
* Assuming TypeScript types validate external JSON.
* Creating overly complex conditional and mapped types.
* Using broad string types when literal unions would be more precise.
* Forgetting exhaustive checking when handling discriminated unions.
* Defining the same object structure repeatedly instead of reusing a type.

# 🗁 Best Practices

* Prefer descriptive names for type aliases.
* Use unions to represent alternatives.
* Use intersections to combine compatible structures.
* Use discriminated unions for state-based application logic.
* Narrow union types before accessing member-specific properties.
* Use `never` for exhaustive checking.
* Prefer `unknown` for untrusted values.
* Use `keyof` and indexed access types to avoid duplicated property definitions.
* Use generic constraints when a type must provide specific properties.
* Use mapped types for reusable transformations.
* Keep advanced type expressions readable.
* Prefer built-in utility types when they already solve the problem.
* Validate external data at runtime.
* Avoid unnecessary type-level complexity.

# 🗁 Quick Reference

| Syntax | Description |
|---|---|
| `type Name = string` | Primitive alias |
| `type User = {}` | Object alias |
| `A \| B` | Union |
| `A & B` | Intersection |
| `"active" \| "inactive"` | Literal union |
| `T extends U ? X : Y` | Conditional type |
| `keyof T` | Property key union |
| `T[K]` | Indexed access type |
| `typeof value` | Derive a type from a value |
| `infer U` | Infer a type within a conditional type |
| `T[number]` | Array element type |
| `as const` | Preserve literal values and readonly properties |
| `[K in keyof T]` | Mapped type |
| `[K in keyof T as X]` | Remapped mapped type |
| `value is T` | Type predicate |
| `never` | Impossible type or exhaustive check |

# 🗁 Official Documentation

* [TypeScript Everyday Types](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html)
* [TypeScript Unions and Intersections](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#union-types)
* [TypeScript Narrowing](https://www.typescriptlang.org/docs/handbook/2/narrowing.html)
* [TypeScript Creating Types from Types](https://www.typescriptlang.org/docs/handbook/2/types-from-types.html)
* [TypeScript Conditional Types](https://www.typescriptlang.org/docs/handbook/2/conditional-types.html)
* [TypeScript Mapped Types](https://www.typescriptlang.org/docs/handbook/2/mapped-types.html)
* [TypeScript Utility Types](https://www.typescriptlang.org/docs/handbook/utility-types.html)

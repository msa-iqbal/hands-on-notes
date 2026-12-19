# TypeScript Types

TypeScript uses a static type system to describe the values that variables, parameters, function returns, objects, and other expressions can contain.

Types help detect incorrect operations during development and make code easier to understand, maintain, and refactor.

# 🗁 What Is a Type?

A type describes the expected kind of value that an expression can hold.

```typescript
let username: string = "Muhammad";
let age: number = 28;
let isActive: boolean = true;
```

The type annotation appears after a variable name, separated by a colon.

```typescript
let variableName: type = value;
```

TypeScript checks whether the assigned value is compatible with the declared type.

```typescript
let age: number = 28;

// Type error
age = "Twenty-eight";
```

Type annotations are removed during compilation. They do not create runtime type enforcement.

# 🗁 Type Inference

TypeScript can automatically determine a variable's type from its initial value.

```typescript
let username = "Muhammad";
let age = 28;
let isActive = true;
```

TypeScript infers:

* `username` as `string`.
* `age` as `number`.
* `isActive` as `boolean`.

You do not need to explicitly annotate every variable.

```typescript
const message = "Hello";

// TypeScript knows message is a string.
console.log(message.toUpperCase());
```

Type inference improves readability and reduces unnecessary annotations.

# 🗁 String Type

The `string` type represents textual data.

```typescript
let firstName: string = "Muhammad";
let lastName: string = "Iqbal";

let fullName: string = `${firstName} ${lastName}`;

console.log(fullName);
```

String methods:

```typescript
let message: string = "Hello TypeScript";

message.length;
message.toUpperCase();
message.toLowerCase();
message.trim();
message.includes("TypeScript");
message.startsWith("Hello");
message.endsWith("Script");
message.replace("TypeScript", "JavaScript");
message.split(" ");
```

# 🗁 Number Type

The `number` type represents integer and floating-point values.

```typescript
let age: number = 28;
let price: number = 199.99;
let temperature: number = -5;
let hexadecimal: number = 0xff;
let binary: number = 0b1010;
let octal: number = 0o744;
```

JavaScript's `number` type supports standard numeric values, including:

```typescript
let positive: number = 100;
let negative: number = -50;
let decimal: number = 10.5;

let infinity: number = Infinity;
let notANumber: number = NaN;
```

Useful numeric methods:

```typescript
let value: number = 123.456;

value.toFixed(2);
value.toString();
Number.isInteger(value);
Number.isNaN(value);
Number.isFinite(value);
```

TypeScript does not have separate built-in `int` and `float` types.

# 🗁 Boolean Type

The `boolean` type represents `true` or `false`.

```typescript
let isLoggedIn: boolean = true;
let isAdmin: boolean = false;

let hasPermission: boolean = isLoggedIn && isAdmin;
```

Boolean values are commonly used in conditions:

```typescript
if (isLoggedIn) {
    console.log("Welcome back!");
} else {
    console.log("Please log in.");
}
```

# 🗁 BigInt Type

The `bigint` type represents integers larger than the safe integer range of JavaScript's `number` type.

```typescript
let largeNumber: bigint = 9007199254740993n;

let anotherNumber: bigint = BigInt("9007199254740993");

console.log(largeNumber + anotherNumber);
```

BigInt values must use the `n` suffix or the `BigInt()` constructor.

BigInt and number values cannot be mixed directly in arithmetic operations.

```typescript
let first: bigint = 100n;
let second: number = 50;

// Type error
// console.log(first + second);

// Explicit conversion
console.log(first + BigInt(second));
```

# 🗁 Symbol Type

The `symbol` type represents unique identifiers.

```typescript
const firstId: symbol = Symbol("id");
const secondId: symbol = Symbol("id");

console.log(firstId === secondId); // false
```

Even when symbols have the same description, they are unique.

Symbols are useful as object property keys:

```typescript
const userId = Symbol("userId");

const user = {
    name: "Muhammad",
    [userId]: 101
};

console.log(user[userId]);
```

# 🗁 Null and Undefined Types

TypeScript has two distinct types for representing the absence of a value.

* `null`: An intentional absence of a value.
* `undefined`: A value that has not been assigned or is unavailable.

```typescript
let selectedUser: null = null;
let result: undefined = undefined;
```

With `strictNullChecks` enabled, `null` and `undefined` are not assignable to ordinary types unless explicitly allowed.

```typescript
let username: string = "Muhammad";

// Type error
// username = null;
```

Use union types when a variable may contain a value or be absent.

```typescript
let username: string | null = "Muhammad";

username = null;
username = "Iqbal";
```

# 🗁 Array Types

An array type describes the type of elements stored in an array.

Two common syntaxes are available.

```typescript
let names: string[] = ["Muhammad", "Ali", "Hasan"];

let ages: Array<number> = [20, 25, 30];
```

Both syntaxes describe arrays containing elements of the specified type.

TypeScript checks inserted values:

```typescript
let scores: number[] = [80, 90, 95];

scores.push(100);

// Type error
// scores.push("Excellent");
```

Arrays can also contain union types:

```typescript
let values: (string | number)[] = [
    "Muhammad",
    28,
    "Developer",
    100
];
```

# 🗁 Tuple Types

A tuple represents an array with a fixed structure and known types at specific positions.

```typescript
let user: [number, string, boolean] = [
    101,
    "Muhammad",
    true
];
```

Access tuple elements:

```typescript
console.log(user[0]); // 101
console.log(user[1]); // Muhammad
console.log(user[2]); // true
```

Tuple element types are determined by their positions.

Named tuple elements improve readability:

```typescript
type User = [
    id: number,
    name: string,
    active: boolean
];

const user: User = [101, "Muhammad", true];
```

Optional tuple elements:

```typescript
type Coordinate = [number, number, number?];

const point2D: Coordinate = [10, 20];
const point3D: Coordinate = [10, 20, 30];
```

Rest elements in tuples:

```typescript
type StringAndNumbers = [string, ...number[]];

const values: StringAndNumbers = [
    "Scores",
    80,
    90,
    100
];
```

Tuples provide compile-time structural checking, but ordinary mutable tuples are still JavaScript arrays at runtime.

# 🗁 Object Type

The `object` type represents non-primitive values.

```typescript
let user: object = {
    name: "Muhammad",
    age: 28
};
```

The broad `object` type does not describe individual properties. Use an object type when you need property-level checking.

```typescript
let user: {
    name: string;
    age: number;
    active: boolean;
} = {
    name: "Muhammad",
    age: 28,
    active: true
};
```

Property types are checked:

```typescript
user.name = "Iqbal";
user.age = 29;

// Type error
// user.age = "Twenty-nine";
```

# 🗁 Literal Types

Literal types restrict a value to specific literal values.

```typescript
let direction: "left" | "right" | "up" | "down";

direction = "left";
direction = "right";

// Type error
// direction = "center";
```

String literal types:

```typescript
type Status = "pending" | "approved" | "rejected";

let orderStatus: Status = "pending";

orderStatus = "approved";
```

Numeric literal types:

```typescript
type HttpSuccessCode = 200 | 201 | 204;

let responseCode: HttpSuccessCode = 200;
```

Boolean literal types:

```typescript
type Enabled = true;

let featureEnabled: Enabled = true;
```

Literal types are useful for defining valid states, commands, configuration values, and API response codes.

# 🗁 Union Types

A union type allows a value to belong to one of several types.

Use the pipe (`|`) operator.

```typescript
let id: string | number;

id = 101;
id = "USER-101";
```

Union types can combine multiple types:

```typescript
type UserId = string | number | bigint;

let userId: UserId = 101;
```

Union types also support nullable values:

```typescript
let username: string | null = null;
```

When working with a union, use type narrowing before accessing type-specific operations.

```typescript
function printId(id: string | number): void {
    if (typeof id === "string") {
        console.log(id.toUpperCase());
    } else {
        console.log(id.toFixed(0));
    }
}
```

# 🗁 Intersection Types

An intersection type combines multiple types into one type.

Use the ampersand (`&`) operator.

```typescript
type Person = {
    name: string;
};

type Employee = {
    employeeId: number;
};

type Staff = Person & Employee;

const staff: Staff = {
    name: "Muhammad",
    employeeId: 101
};
```

An intersection type requires the resulting value to satisfy all combined type requirements.

# 🗁 Any Type

The `any` type disables most TypeScript type checking for a value.

```typescript
let value: any = "Hello";

value = 100;
value = true;
value = {
    name: "Muhammad"
};
```

Operations on `any` are not meaningfully checked:

```typescript
let data: any = "Hello";

// TypeScript allows this,
// although it fails at runtime.
data.toFixed(2);
```

Use `any` sparingly. It removes many benefits of TypeScript's static type system.

# 🗁 Unknown Type

The `unknown` type can hold any value, but operations require type checking or narrowing.

```typescript
let value: unknown;

value = "Hello";
value = 100;
value = true;
```

Direct operations are not allowed without narrowing:

```typescript
let data: unknown = "Hello";

// Type error
// console.log(data.toUpperCase());
```

Check the type first:

```typescript
function printValue(value: unknown): void {
    if (typeof value === "string") {
        console.log(value.toUpperCase());
    } else if (typeof value === "number") {
        console.log(value.toFixed(2));
    } else {
        console.log(value);
    }
}
```

Use `unknown` instead of `any` when accepting values whose types are not yet known.

# 🗁 Void Type

The `void` type represents the absence of a useful return value from a function.

```typescript
function logMessage(message: string): void {
    console.log(message);
}
```

A `void` function does not return a meaningful value.

```typescript
function saveUser(): void {
    console.log("User saved");
}
```

A function returning `void` can still finish without an explicit return statement.

# 🗁 Never Type

The `never` type represents values that never occur.

It is commonly used for functions that never finish normally or always throw an exception.

```typescript
function throwError(message: string): never {
    throw new Error(message);
}
```

An infinite loop also has a `never` return type:

```typescript
function runForever(): never {
    while (true) {
        // Continuous execution
    }
}
```

The `never` type is useful for exhaustive checking.

```typescript
type Status = "pending" | "approved" | "rejected";

function processStatus(status: Status): string {
    switch (status) {
        case "pending":
            return "Waiting";

        case "approved":
            return "Accepted";

        case "rejected":
            return "Declined";

        default: {
            const exhaustiveCheck: never = status;
            return exhaustiveCheck;
        }
    }
}
```

If another status is added to the union without updating the switch statement, TypeScript reports an error at the exhaustive check.

# 🗁 Type Assertions

A type assertion tells TypeScript to treat a value as a particular type.

It does not convert or validate the value at runtime.

```typescript
let value: unknown = "Hello TypeScript";

let message = value as string;

console.log(message.toUpperCase());
```

The alternative angle-bracket syntax is:

```typescript
let value: unknown = "Hello";

let message = <string>value;
```

The `as` syntax is preferred in most projects because angle-bracket assertions conflict with JSX syntax.

Type assertions should only be used when you have reliable knowledge about the value.

```typescript
const input = document.querySelector("#username") as HTMLInputElement;

console.log(input.value);
```

A safer alternative is to check the actual element:

```typescript
const input = document.querySelector("#username");

if (input instanceof HTMLInputElement) {
    console.log(input.value);
}
```

# 🗁 Non-Null Assertion Operator

The non-null assertion operator (`!`) tells TypeScript that a value is not `null` or `undefined`.

```typescript
let username: string | null = "Muhammad";

console.log(username!.toUpperCase());
```

This operator does not perform a runtime check.

If the value is actually `null` or `undefined`, the code may fail.

Prefer explicit checks:

```typescript
let username: string | null = "Muhammad";

if (username !== null) {
    console.log(username.toUpperCase());
}
```

# 🗁 Type Narrowing

Type narrowing reduces a broad type to a more specific type based on runtime checks.

TypeScript supports several narrowing techniques.

**Using `typeof`:**

```typescript
function display(value: string | number): void {
    if (typeof value === "string") {
        console.log(value.toUpperCase());
    } else {
        console.log(value.toFixed(2));
    }
}
```

**Using `instanceof`:**

```typescript
function displayDate(value: Date | string): void {
    if (value instanceof Date) {
        console.log(value.toISOString());
    } else {
        console.log(value.toUpperCase());
    }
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
        console.log(user.permissions);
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

# 🗁 Type Guards

A type guard is a condition or function that helps TypeScript determine a more specific type.

Custom type guards can use a type predicate.

```typescript
function isString(value: unknown): value is string {
    return typeof value === "string";
}

function printValue(value: unknown): void {
    if (isString(value)) {
        console.log(value.toUpperCase());
    }
}
```

The `value is string` return annotation tells TypeScript that the function identifies string values when it returns `true`.

# 🗁 Array Type Guards

Use `Array.isArray()` to identify arrays.

```typescript
function processValue(value: string | string[]): void {
    if (Array.isArray(value)) {
        value.forEach((item) => console.log(item));
    } else {
        console.log(value.toUpperCase());
    }
}
```

# 🗁 Type Aliases

A type alias creates a reusable name for a type.

```typescript
type Username = string;

let username: Username = "Muhammad";
```

Aliases can represent complex structures:

```typescript
type User = {
    id: number;
    name: string;
    email: string;
    active: boolean;
};

const user: User = {
    id: 101,
    name: "Muhammad",
    email: "user@example.com",
    active: true
};
```

Type aliases can also represent unions:

```typescript
type Identifier = string | number;

let id: Identifier = 101;
```

# 🗁 Const Assertions

A const assertion uses `as const` to preserve literal types and apply readonly behavior to object properties and array elements.

```typescript
const direction = "left" as const;

// direction has the literal type "left"
```

Object example:

```typescript
const user = {
    name: "Muhammad",
    role: "admin"
} as const;

// Properties are readonly.
// user.name = "Ali"; // Type error
```

Array example:

```typescript
const colors = ["red", "green", "blue"] as const;

// Readonly tuple:
// readonly ["red", "green", "blue"]
```

Const assertions are useful for configuration objects, fixed values, and discriminated unions.

# 🗁 Readonly Types

The `readonly` modifier prevents reassignment of a property through a particular typed reference.

```typescript
type User = {
    readonly id: number;
    name: string;
};

const user: User = {
    id: 101,
    name: "Muhammad"
};

user.name = "Iqbal";

// Type error
// user.id = 102;
```

Readonly arrays prevent modifications through that reference:

```typescript
const numbers: readonly number[] = [10, 20, 30];

// Type errors
// numbers.push(40);
// numbers[0] = 100;
```

The `ReadonlyArray` generic syntax is equivalent:

```typescript
const names: ReadonlyArray<string> = [
    "Muhammad",
    "Ali"
];
```

Readonly modifiers provide compile-time restrictions. They do not automatically freeze JavaScript objects at runtime.

# 🗁 Optional Properties

An optional property uses the `?` modifier.

```typescript
type User = {
    id: number;
    name: string;
    email?: string;
};

const user: User = {
    id: 101,
    name: "Muhammad"
};
```

The optional property may be omitted.

When accessed, its value may be `undefined`:

```typescript
if (user.email !== undefined) {
    console.log(user.email.toLowerCase());
}
```

# 🗁 Type Modifiers

TypeScript supports modifiers that control how properties can be accessed and modified.

| Modifier | Purpose |
|---|---|
| `readonly` | Prevents property reassignment through a typed reference |
| `?` | Makes a property optional |
| `-?` | Removes optionality in mapped types |
| `+?` | Adds optionality in mapped types |
| `-readonly` | Removes readonly in mapped types |
| `+readonly` | Adds readonly in mapped types |

Example:

```typescript
type User = {
    readonly id: number;
    name?: string;
};
```

# 🗁 Function Types

A function type describes the expected parameter and return types of a function.

```typescript
type AddFunction = (a: number, b: number) => number;

const add: AddFunction = (a, b) => {
    return a + b;
};

console.log(add(10, 20));
```

Function type with no return value:

```typescript
type Logger = (message: string) => void;

const log: Logger = (message) => {
    console.log(message);
};
```

# 🗁 Enum Types

An enum defines a set of named constants.

```typescript
enum Direction {
    Up,
    Down,
    Left,
    Right
}

let direction: Direction = Direction.Up;
```

By default, numeric enum values start at zero.

Numeric enum with explicit values:

```typescript
enum HttpStatus {
    OK = 200,
    Created = 201,
    BadRequest = 400,
    NotFound = 404
}

let status: HttpStatus = HttpStatus.OK;
```

String enum:

```typescript
enum Role {
    Admin = "ADMIN",
    Editor = "EDITOR",
    Viewer = "VIEWER"
}

let role: Role = Role.Admin;
```

For many application use cases, string literal unions provide a lightweight alternative:

```typescript
type Role = "ADMIN" | "EDITOR" | "VIEWER";

let role: Role = "ADMIN";
```

Enums generate JavaScript runtime constructs in typical compilation modes. Union types are generally erased during compilation.

# 🗁 Template Literal Types

Template literal types combine string literal types into new string patterns.

```typescript
type EventName = "click" | "focus" | "blur";

type HandlerName = `on${Capitalize<EventName>}`;
```

The resulting type accepts:

```typescript
let handler: HandlerName = "onClick";

handler = "onFocus";
handler = "onBlur";
```

Template literal types are useful for event names, naming conventions, and strongly typed string patterns.

# 🗁 Type Compatibility

TypeScript primarily uses structural typing.

Two types are compatible when their required structures are compatible, even if they have different names.

```typescript
type User = {
    name: string;
};

type Person = {
    name: string;
};

const user: User = {
    name: "Muhammad"
};

const person: Person = user;
```

The assignment is valid because both structures contain a compatible `name` property.

# 🗁 Common TypeScript Errors

**Assigning an incompatible type:**

```typescript
let age: number = 28;

// Type error
// age = "28";
```

**Accessing a property on `unknown`:**

```typescript
let value: unknown = "Hello";

// Type error
// value.toUpperCase();
```

Narrow the type before accessing its members.

**Using a possibly undefined value:**

```typescript
const users: string[] = ["Muhammad"];

const user = users[10];

// With noUncheckedIndexedAccess enabled,
// user may be undefined.
```

Check the value before using it:

```typescript
if (user !== undefined) {
    console.log(user.toUpperCase());
}
```

**Using a value that may be null:**

```typescript
let name: string | null = null;

// Type error
// console.log(name.toUpperCase());
```

Check for `null` before accessing string methods.

**Confusing type assertions with conversion:**

```typescript
let value: unknown = "123";

let numberValue = value as number;

// TypeScript accepts the assertion,
// but the runtime value is still a string.
```

Use actual conversion:

```typescript
let numberValue = Number(value);
```

Validate external values before relying on their types.

# 🗁 Quick Type Reference

| Type | Example |
|---|---|
| `string` | `"Hello"` |
| `number` | `100`, `10.5` |
| `boolean` | `true`, `false` |
| `bigint` | `100n` |
| `symbol` | `Symbol("id")` |
| `null` | `null` |
| `undefined` | `undefined` |
| `string[]` | `["A", "B"]` |
| `number[]` | `[10, 20]` |
| Tuple | `[number, string]` |
| Union | `string \| number` |
| Intersection | `Person & Employee` |
| Literal | `"active" \| "inactive"` |
| `any` | Any value without meaningful checking |
| `unknown` | Any value requiring narrowing |
| `void` | No useful function return value |
| `never` | A value that cannot occur |
| `object` | Non-primitive value |

# 🗁 TypeScript Type Best Practices

* Prefer type inference when the type is obvious.
* Use explicit annotations for public APIs and complex function signatures.
* Enable `strict` mode in `tsconfig.json`.
* Avoid `any` unless there is a specific reason.
* Prefer `unknown` for values from untrusted sources.
* Use union types to model a limited set of valid alternatives.
* Use literal types for fixed states and configuration values.
* Use `readonly` when values should not be reassigned.
* Check nullable and optional values before accessing them.
* Prefer type narrowing over unsafe type assertions.
* Use runtime validation for data received from APIs, files, and user input.
* Avoid unnecessary type assertions and non-null assertions.
* Keep types simple, reusable, and descriptive.

# 🗁 Official Documentation

* [TypeScript Basic Types](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html)
* [TypeScript Type Inference](https://www.typescriptlang.org/docs/handbook/type-inference.html)
* [TypeScript Narrowing](https://www.typescriptlang.org/docs/handbook/2/narrowing.html)
* [TypeScript Object Types](https://www.typescriptlang.org/docs/handbook/2/objects.html)
* [TypeScript Everyday Types](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html)
* [TypeScript Advanced Types](https://www.typescriptlang.org/docs/handbook/2/types-from-types.html)

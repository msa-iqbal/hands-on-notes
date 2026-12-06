# TypeScript Functions

Functions are reusable blocks of code that perform specific operations. TypeScript extends JavaScript functions with a powerful static type system that allows developers to define parameter types, return types, function signatures, overloads, callbacks, and asynchronous behavior.

Type annotations help detect incorrect arguments, incompatible return values, and invalid function assignments during development.

# 🗁 Function Declaration

A function declaration defines a named function using the `function` keyword.

```typescript
function greet(): void {
    console.log("Hello, TypeScript!");
}

greet();
```

A function can accept parameters and return a value.

```typescript
function add(a: number, b: number): number {
    return a + b;
}

const result = add(10, 20);

console.log(result); // 30
```

In this example:

* `a` and `b` are function parameters.
* Both parameters have the `number` type.
* The function returns a `number`.
* `result` receives the returned value.

# 🗁 Function Parameters

Function parameters define the values a function accepts.

Each parameter can have an explicit type annotation.

```typescript
function createUser(
    name: string,
    age: number,
    active: boolean
): void {
    console.log({
        name,
        age,
        active
    });
}

createUser("Muhammad", 28, true);
```

TypeScript checks argument types when the function is called.

```typescript
// Type error: age must be a number.
// createUser("Muhammad", "28", true);
```

Parameter types can be primitive types, object types, interfaces, type aliases, unions, tuples, or generic types.

# 🗁 Function Return Types

A return type specifies the type of value a function produces.

```typescript
function getUsername(): string {
    return "Muhammad";
}

function getAge(): number {
    return 28;
}

function isActive(): boolean {
    return true;
}
```

TypeScript checks that the returned value matches the declared return type.

```typescript
function getScore(): number {
    // Type error: string is not assignable to number.
    // return "95";

    return 95;
}
```

A function can return an object, array, tuple, union, or any other valid TypeScript type.

```typescript
interface User {
    id: number;
    name: string;
}

function getUser(): User {
    return {
        id: 101,
        name: "Muhammad"
    };
}
```

# 🗁 Return Type Inference

TypeScript can infer a function's return type from its implementation.

```typescript
function multiply(a: number, b: number) {
    return a * b;
}

const result = multiply(5, 10);
```

TypeScript infers the return type as `number`.

For multiple return paths, TypeScript infers a compatible type from the returned expressions.

```typescript
function getValue(active: boolean) {
    if (active) {
        return "Enabled";
    }

    return 0;
}

const result = getValue(true);
// Inferred return type: string | number
```

Explicit return types are particularly useful for exported functions, public APIs, and complex implementations. Inferred return types are convenient for straightforward internal functions.

# 🗁 The `void` Return Type

The `void` type represents a function that does not provide a meaningful return value to its caller.

```typescript
function logMessage(message: string): void {
    console.log(message);
}

logMessage("Application started");
```

A `void` function can explicitly return without a value.

```typescript
function stopProcess(): void {
    return;
}
```

A function assigned to a callback type returning `void` may still return a value internally. The caller simply promises not to use that returned value.

```typescript
type Logger = (message: string) => void;

const logger: Logger = message => {
    return console.log(message);
};
```

The important distinction is that `void` describes the function's usable return contract, not an absolute prohibition on returning an expression in every contextual assignment.

# 🗁 The `never` Return Type

The `never` type represents a function that cannot complete normally.

This commonly occurs when a function always throws an exception or executes indefinitely.

```typescript
function throwError(message: string): never {
    throw new Error(message);
}
```

An infinite loop is another example:

```typescript
function runForever(): never {
    while (true) {
        // Continuous execution
    }
}
```

Use `never` when a function cannot produce a normal return value.

# 🗁 Function Expressions

A function expression assigns a function to a variable.

```typescript
const greet = function (name: string): string {
    return `Hello, ${name}!`;
};

console.log(greet("Muhammad"));
```

The variable can also have an explicit function type.

```typescript
type MathOperation = (a: number, b: number) => number;

const add: MathOperation = function (a, b) {
    return a + b;
};
```

The parameter and return types are checked against the declared function type.

# 🗁 Arrow Functions

Arrow functions provide a concise syntax for defining functions.

```typescript
const greet = (name: string): string => {
    return `Hello, ${name}!`;
};

console.log(greet("Muhammad"));
```

For a single expression, the return can be implicit.

```typescript
const square = (value: number): number => value * value;

console.log(square(5)); // 25
```

Arrow functions are commonly used for callbacks, array methods, event handlers, and functional programming patterns.

An arrow function with no parameters uses empty parentheses.

```typescript
const getTimestamp = (): number => Date.now();
```

# 🗁 Function Type Annotations

A function type describes the parameters and return type of a function.

```typescript
type MathOperation = (a: number, b: number) => number;

const add: MathOperation = (a, b) => a + b;

const subtract: MathOperation = (a, b) => a - b;

const multiply: MathOperation = (a, b) => a * b;
```

Function type syntax:

```typescript
type FunctionType = (parameter: ParameterType) => ReturnType;
```

The arrow in a function type represents the return type. It is not a function implementation.

Function types can also be used directly in variable declarations.

```typescript
let formatter: (value: number) => string;

formatter = value => value.toFixed(2);

console.log(formatter(125.5));
```

# 🗁 Optional Parameters

A parameter can be made optional using `?`.

```typescript
function greet(name: string, title?: string): string {
    if (title) {
        return `Hello, ${title} ${name}!`;
    }

    return `Hello, ${name}!`;
}

console.log(greet("Muhammad"));
console.log(greet("Muhammad", "Mr."));
```

Optional parameters must appear after required parameters.

```typescript
function createAccount(
    username: string,
    email?: string
): void {
    console.log(username, email);
}
```

An optional parameter has a type that includes `undefined` when read.

```typescript
function printValue(value?: string): void {
    if (value !== undefined) {
        console.log(value.toUpperCase());
    }
}
```

# 🗁 Default Parameters

A default parameter provides a value when an argument is omitted or explicitly passed as `undefined`.

```typescript
function greet(
    name: string,
    greeting: string = "Hello"
): string {
    return `${greeting}, ${name}!`;
}

console.log(greet("Muhammad"));
console.log(greet("Muhammad", "Welcome"));
```

A parameter with a default value is optional when calling the function.

```typescript
function createUser(
    name: string,
    role: string = "user"
): void {
    console.log(name, role);
}

createUser("Muhammad");
createUser("Ali", "admin");
```

Default parameters are useful when a function has common fallback values.

# 🗁 Rest Parameters

Rest parameters allow a function to accept any number of arguments.

Use the spread syntax `...` in the parameter list.

```typescript
function sum(...numbers: number[]): number {
    return numbers.reduce(
        (total, number) => total + number,
        0
    );
}

console.log(sum(10, 20, 30)); // 60
```

Rest parameters are represented as arrays inside the function.

A function can combine regular parameters with a rest parameter.

```typescript
function logMessages(
    prefix: string,
    ...messages: string[]
): void {
    messages.forEach(message => {
        console.log(`${prefix}: ${message}`);
    });
}

logMessages(
    "INFO",
    "Server started",
    "Database connected"
);
```

The rest parameter must be the final parameter.

# 🗁 Readonly Rest Parameters

Rest parameters can use readonly array types when the function should not modify the collected arguments.

```typescript
function printValues(
    ...values: readonly number[]
): void {
    values.forEach(value => {
        console.log(value);
    });

    // Type error: readonly array cannot be modified.
    // values.push(100);
}
```

Readonly types help communicate that a function only reads its input collection.

# 🗁 Destructured Parameters

Functions can receive objects and destructure their properties directly in the parameter list.

```typescript
function displayUser({
    name,
    age
}: {
    name: string;
    age: number;
}): void {
    console.log(name, age);
}

displayUser({
    name: "Muhammad",
    age: 28
});
```

For reusable structures, define an interface.

```typescript
interface User {
    name: string;
    age: number;
    email?: string;
}

function displayUser({ name, age, email }: User): void {
    console.log(name, age, email);
}
```

Destructured parameters improve readability when a function works with structured data.

# 🗁 Object Parameters and Options Objects

An options object is useful when a function accepts several optional or configurable values.

```typescript
interface CreateUserOptions {
    name: string;
    email: string;
    role?: "user" | "admin";
    active?: boolean;
}

function createUser(options: CreateUserOptions): void {
    const user = {
        name: options.name,
        email: options.email,
        role: options.role ?? "user",
        active: options.active ?? true
    };

    console.log(user);
}

createUser({
    name: "Muhammad",
    email: "user@example.com",
    role: "admin"
});
```

Options objects make function calls easier to read and extend without adding many positional parameters.

# 🗁 Function Parameters with Union Types

A function parameter can accept more than one type through a union.

```typescript
function formatValue(value: string | number): string {
    if (typeof value === "string") {
        return value.toUpperCase();
    }

    return value.toFixed(2);
}

console.log(formatValue("typescript"));
console.log(formatValue(125.5));
```

Type narrowing allows TypeScript to determine which operations are valid for each branch.

# 🗁 Function Overloads

Function overloads allow a function to support multiple call signatures.

The overload signatures describe supported inputs and outputs. A single implementation handles execution.

```typescript
function format(value: string): string;
function format(value: number): string;

function format(value: string | number): string {
    return String(value);
}

format("Hello");
format(100);
```

The overload signatures are visible to callers. The implementation signature is not directly available as a separate call signature.

# 🗁 Function Overloads with Different Return Types

Overloads can express relationships between argument types and return types.

```typescript
function getValue(value: string): string[];
function getValue(value: number): number[];

function getValue(
    value: string | number
): string[] | number[] {
    if (typeof value === "string") {
        return value.split("");
    }

    return [value];
}
```

Usage:

```typescript
const letters = getValue("Hello");
const numbers = getValue(100);
```

TypeScript infers:

* `letters` as `string[]`.
* `numbers` as `number[]`.

The implementation must be compatible with all overload signatures.

# 🗁 Generic Functions vs Function Overloads

Generics are useful when the relationship between input and output types follows a reusable pattern.

```typescript
function identity<T>(value: T): T {
    return value;
}

const username = identity("Muhammad");
const score = identity(95);
```

Overloads are useful when different input types require different return types or behavior.

```typescript
function parse(value: string): string[];
function parse(value: number): number[];

function parse(
    value: string | number
): string[] | number[] {
    if (typeof value === "string") {
        return value.split("");
    }

    return [value];
}
```

Prefer generics when they express the relationship more clearly. Use overloads when they provide more precise and readable public call signatures.

# 🗁 Callback Functions

A callback is a function passed as an argument to another function.

```typescript
function processUser(
    name: string,
    callback: (username: string) => void
): void {
    callback(name);
}

processUser("Muhammad", username => {
    console.log(`Processing ${username}`);
});
```

The callback parameter type ensures that the supplied function receives a string.

Callbacks are common in asynchronous operations, event handling, array methods, and application workflows.

# 🗁 Callback Return Types

Callback functions can return values that the receiving function uses.

```typescript
function transformValue(
    value: number,
    callback: (value: number) => string
): string {
    return callback(value);
}

const result = transformValue(
    100,
    value => `Score: ${value}`
);

console.log(result);
```

The callback must return a string because that is the declared callback return type.

# 🗁 Function Type Compatibility

TypeScript checks whether one function can safely be assigned to another function type.

```typescript
type StringHandler = (value: string) => void;

const printMessage: StringHandler = value => {
    console.log(value);
};
```

An incompatible parameter type produces an error.

```typescript
type NumberHandler = (value: number) => void;

// Type error:
// const handler: NumberHandler = printMessage;
```

Function compatibility is influenced by parameter types, return types, optional parameters, rest parameters, and compiler settings.

# 🗁 Function Parameter Variance

Function parameter compatibility follows variance rules.

Under `strictFunctionTypes`, function parameters are checked contravariantly for ordinary function types, with a deliberate exception for method declarations.

Consider:

```typescript
interface Animal {
    name: string;
}

interface Dog extends Animal {
    breed: string;
}

type AnimalHandler = (animal: Animal) => void;

const handleDog = (dog: Dog): void => {
    console.log(dog.breed);
};

// Under strictFunctionTypes, this assignment is rejected.
// const handler: AnimalHandler = handleDog;
```

An `AnimalHandler` must be able to handle every valid `Animal`, not only dogs.

A handler accepting a broader type can safely handle a narrower type.

```typescript
const handleAnimal = (animal: Animal): void => {
    console.log(animal.name);
};

const dogHandler: (dog: Dog) => void = handleAnimal;
```

Understanding variance helps prevent unsafe callback assignments.

# 🗁 Function Parameters with Optional and Rest Parameters

Function signatures can describe optional and rest parameters.

```typescript
type Logger = (
    message: string,
    level?: string,
    ...metadata: unknown[]
) => void;

const logger: Logger = (
    message,
    level,
    ...metadata
) => {
    console.log(message, level, metadata);
};

logger("Application started");

logger("Database connected", "INFO");

logger("Request failed", "ERROR", {
    requestId: 101
});
```

The implementation must remain compatible with the declared signature.

# 🗁 Function Properties in Interfaces

Interfaces can describe object properties that contain functions.

```typescript
interface UserService {
    getUser(id: number): string | undefined;

    createUser: (name: string) => void;

    deleteUser(id: number): boolean;
}
```

Implementation:

```typescript
const userService: UserService = {
    getUser(id) {
        return id === 101 ? "Muhammad" : undefined;
    },

    createUser(name) {
        console.log(`Created ${name}`);
    },

    deleteUser(id) {
        return id === 101;
    }
};
```

Method signatures and function-valued properties are both useful ways to describe callable object members.

# 🗁 Function Types with Type Aliases

Type aliases make reusable function signatures easier to maintain.

```typescript
type Validator = (value: string) => boolean;

type Formatter = (value: number) => string;

type EventHandler = (event: Event) => void;
```

Example:

```typescript
const isEmail: Validator = value => {
    return /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(value);
};

const formatCurrency: Formatter = value => {
    return `$${value.toFixed(2)}`;
};
```

# 🗁 Function Types with Interfaces

An interface can describe a callable object using a call signature.

```typescript
interface Calculator {
    (a: number, b: number): number;
}

const add: Calculator = (a, b) => a + b;

const subtract: Calculator = (a, b) => a - b;
```

A callable interface can also contain additional properties and methods.

```typescript
interface Counter {
    (initialValue: number): number;

    description: string;
}

const counter = ((initialValue: number) => {
    return initialValue + 1;
}) as Counter;

counter.description = "Increment counter";

console.log(counter(10));
console.log(counter.description);
```

# 🗁 Constructor Function Types

Constructor signatures describe functions that can be called with `new`.

```typescript
interface User {
    name: string;
}

interface UserConstructor {
    new (name: string): User;
}
```

A class can satisfy the constructor signature.

```typescript
class Person {
    constructor(public name: string) {}
}

const UserFactory: UserConstructor = Person;

const user = new UserFactory("Muhammad");
```

Constructor signatures are useful when building factories and dependency injection systems.

# 🗁 The `this` Parameter in Functions

TypeScript supports an explicit `this` parameter for functions.

The `this` parameter is a type-only parameter. It does not appear in the generated JavaScript function arguments.

```typescript
interface User {
    name: string;
}

function printName(this: User): void {
    console.log(this.name);
}

const user: User = {
    name: "Muhammad"
};

printName.call(user);
```

A `this` parameter can also describe methods in an interface.

```typescript
interface UserWithGreeting {
    name: string;
    greet(this: UserWithGreeting): string;
}

const userWithGreeting: UserWithGreeting = {
    name: "Muhammad",

    greet() {
        return `Hello, ${this.name}`;
    }
};

console.log(userWithGreeting.greet());
```

With `noImplicitThis`, TypeScript helps identify cases where the `this` type cannot be inferred safely.

# 🗁 Arrow Functions and `this`

Arrow functions do not create their own `this` binding. They capture `this` from their surrounding lexical scope.

```typescript
class Counter {
    private count = 0;

    increment = (): void => {
        this.count++;
    };

    getCount(): number {
        return this.count;
    }
}

const counter = new Counter();

const increment = counter.increment;

increment();

console.log(counter.getCount()); // 1
```

This makes arrow functions useful for class event handlers that need to retain the instance context.

Regular methods have different `this` behavior.

```typescript
class User {
    name = "Muhammad";

    greet(): string {
        return `Hello, ${this.name}`;
    }
}

const user = new User();

const greet = user.greet.bind(user);

console.log(greet());
```

When extracting a regular method, its `this` context may need to be preserved through binding or another appropriate approach.

# 🗁 Async Functions

An `async` function always returns a `Promise`.

```typescript
async function getMessage(): Promise<string> {
    return "Hello, TypeScript!";
}

getMessage().then(message => {
    console.log(message);
});
```

Even when a function returns a plain value, the runtime wraps it in a fulfilled promise.

```typescript
async function getNumber(): Promise<number> {
    return 100;
}
```

# 🗁 Async Functions with `await`

The `await` keyword pauses the execution of an async function until a promise settles.

```typescript
async function fetchUser(): Promise<void> {
    const response = await fetch(
        "https://api.example.com/users/101"
    );

    if (!response.ok) {
        throw new Error("Failed to fetch user");
    }

    const user = await response.json();

    console.log(user);
}
```

For better type safety, define the expected response shape.

```typescript
interface User {
    id: number;
    name: string;
    email: string;
}
```

A type assertion can describe the expected shape to the compiler, but it does not perform runtime validation.

```typescript
async function fetchTypedUser(): Promise<User> {
    const response = await fetch(
        "https://api.example.com/users/101"
    );

    if (!response.ok) {
        throw new Error(`HTTP error: ${response.status}`);
    }

    return response.json() as Promise<User>;
}
```

For untrusted external data, validate the response at runtime before treating it as a `User`.

# 🗁 Async Error Handling

Use `try...catch` to handle errors in asynchronous functions.

```typescript
async function loadData(): Promise<void> {
    try {
        const response = await fetch(
            "https://api.example.com/data"
        );

        if (!response.ok) {
            throw new Error(`HTTP error: ${response.status}`);
        }

        const data: unknown = await response.json();

        console.log(data);
    } catch (error: unknown) {
        if (error instanceof Error) {
            console.error(error.message);
        } else {
            console.error("An unknown error occurred");
        }
    }
}
```

Using `unknown` for caught errors encourages explicit error narrowing.

# 🗁 Async Functions with Overloads

Async overloads must describe promise-based return types.

```typescript
function loadResource(id: number): Promise<string>;
function loadResource(name: string): Promise<string>;

async function loadResource(
    value: number | string
): Promise<string> {
    return `Loaded: ${value}`;
}
```

Usage:

```typescript
const first = loadResource(101);
const second = loadResource("dashboard");
```

Both calls return `Promise<string>`.

# 🗁 Higher-Order Functions

A higher-order function accepts another function as an argument, returns a function, or both.

```typescript
function createMultiplier(multiplier: number) {
    return (value: number): number => {
        return value * multiplier;
    };
}

const double = createMultiplier(2);
const triple = createMultiplier(3);

console.log(double(10)); // 20
console.log(triple(10)); // 30
```

Higher-order functions are useful for reusable behavior, functional composition, middleware, and event processing.

# 🗁 Function Composition

Function composition combines multiple functions so that the output of one function becomes the input of another.

```typescript
const addOne = (value: number): number => value + 1;

const double = (value: number): number => value * 2;

function compose<A, B, C>(
    first: (value: A) => B,
    second: (value: B) => C
): (value: A) => C {
    return value => second(first(value));
}

const processNumber = compose(addOne, double);

console.log(processNumber(5)); // 12
```

The composed function executes `addOne` first and then passes its result to `double`.

# 🗁 Currying

Currying transforms a function that accepts multiple arguments into a sequence of functions, each accepting one argument.

```typescript
function add(a: number) {
    return (b: number): number => {
        return a + b;
    };
}

const addTen = add(10);

console.log(addTen(5)); // 15
```

Currying can help create reusable specialized functions.

# 🗁 Type Guards in Functions

Type guards help functions safely operate on union types.

```typescript
function formatValue(value: string | number): string {
    if (typeof value === "string") {
        return value.toUpperCase();
    }

    return value.toFixed(2);
}
```

TypeScript narrows the type based on the condition.

Custom type predicates can also be used.

```typescript
interface User {
    id: number;
    name: string;
}

function isUser(value: unknown): value is User {
    return (
        typeof value === "object" &&
        value !== null &&
        "id" in value &&
        typeof value.id === "number" &&
        "name" in value &&
        typeof value.name === "string"
    );
}
```

Usage:

```typescript
function processData(value: unknown): void {
    if (isUser(value)) {
        console.log(value.name);
    }
}
```

A type predicate communicates a narrowing rule to TypeScript. Its implementation must correctly verify the claimed structure.

# 🗁 Assertion Functions

Assertion functions use the `asserts` keyword to tell TypeScript that a condition holds when the function completes normally.

```typescript
function assertIsString(
    value: unknown
): asserts value is string {
    if (typeof value !== "string") {
        throw new Error("Value must be a string");
    }
}
```

Usage:

```typescript
function processValue(value: unknown): string {
    assertIsString(value);

    return value.toUpperCase();
}
```

Assertion functions are useful for validating inputs and enforcing application invariants.

# 🗁 Functions with `unknown`

Use `unknown` when a function accepts data whose type is not known in advance.

```typescript
function processInput(value: unknown): void {
    if (typeof value === "string") {
        console.log(value.toUpperCase());
    } else if (typeof value === "number") {
        console.log(value.toFixed(2));
    } else {
        console.log("Unsupported value");
    }
}
```

Unlike `any`, `unknown` requires type checking before operations are performed.

# 🗁 Function Types with `keyof`

The `keyof` operator can be used to create type-safe functions that access object properties.

```typescript
function getProperty<T, K extends keyof T>(
    object: T,
    key: K
): T[K] {
    return object[key];
}
```

Usage:

```typescript
const user = {
    id: 101,
    name: "Muhammad",
    active: true
};

const username = getProperty(user, "name");
const userId = getProperty(user, "id");
```

TypeScript infers the exact property types.

* `username` is `string`.
* `userId` is `number`.

Invalid property names are rejected during compilation.

# 🗁 Generic Function Parameters

Generic functions preserve relationships between input and output types.

```typescript
function identity<T>(value: T): T {
    return value;
}

const username = identity("Muhammad");
const score = identity(95);
const active = identity(true);
```

Multiple generic parameters can represent different input and output types.

```typescript
function transform<T, U>(
    value: T,
    callback: (input: T) => U
): U {
    return callback(value);
}

const result = transform(
    100,
    value => value.toString()
);
```

TypeScript infers the input as `number` and the result as `string`.

# 🗁 Function Types with Conditional Types

Conditional types can describe function return types based on other types.

```typescript
type ReturnTypeOf<T extends (...args: any[]) => any> =
    T extends (...args: any[]) => infer R
        ? R
        : never;
```

Example:

```typescript
function getUsername() {
    return "Muhammad";
}

type Username = ReturnTypeOf<typeof getUsername>;
// string
```

TypeScript also provides the built-in `ReturnType<T>` utility type.

```typescript
type Username = ReturnType<typeof getUsername>;
```

The built-in utility is generally preferable to creating a custom equivalent.

# 🗁 Function Utilities with `Parameters`

TypeScript provides `Parameters<T>` to extract a function's parameter types as a tuple.

```typescript
function createUser(
    name: string,
    age: number,
    active: boolean
): void {
    console.log(name, age, active);
}

type CreateUserParameters = Parameters<typeof createUser>;
```

The resulting type is:

```typescript
type CreateUserParameters = [
    name: string,
    age: number,
    active: boolean
];
```

It can be reused in another function.

```typescript
function logUserCreation(
    ...args: Parameters<typeof createUser>
): void {
    createUser(...args);
}
```

# 🗁 Function Utilities with `ReturnType`

`ReturnType<T>` extracts the return type of a function.

```typescript
function getUser() {
    return {
        id: 101,
        name: "Muhammad"
    };
}

type User = ReturnType<typeof getUser>;
```

The resulting type is equivalent to:

```typescript
type User = {
    id: number;
    name: string;
};
```

This is useful when deriving types from existing implementations.

# 🗁 Function Utilities with `ThisParameterType`

`ThisParameterType<T>` extracts the declared `this` parameter type from a function.

```typescript
function greet(this: { name: string }): string {
    return `Hello, ${this.name}`;
}

type GreetingContext = ThisParameterType<typeof greet>;
```

The resulting type is:

```typescript
type GreetingContext = {
    name: string;
};
```

# 🗁 Function Utilities with `OmitThisParameter`

`OmitThisParameter<T>` creates a function type without its explicit `this` parameter.

```typescript
function greet(this: { name: string }): string {
    return `Hello, ${this.name}`;
}

type BoundGreeting = OmitThisParameter<typeof greet>;
```

This utility is useful when working with bound functions and APIs that manage `this` separately.

# 🗁 Function Types with `bind`, `call`, and `apply`

JavaScript functions provide methods for controlling their execution context and arguments.

TypeScript can check these operations when `strictBindCallApply` is enabled.

```typescript
function introduce(
    this: { name: string },
    greeting: string
): string {
    return `${greeting}, ${this.name}`;
}

const user = {
    name: "Muhammad"
};

const message = introduce.call(user, "Hello");

console.log(message);
```

Using `bind` creates a new function with a fixed `this` value.

```typescript
const boundIntroduce = introduce.bind(user);

console.log(boundIntroduce("Welcome"));
```

Using `apply` passes arguments as an array.

```typescript
const message = introduce.apply(user, ["Hello"]);

console.log(message);
```

# 🗁 Function Types in React

Generics and function types are commonly used in React components and hooks.

A callback prop can be typed explicitly.

```tsx
interface User {
    id: number;
    name: string;
}

interface UserCardProps {
    user: User;
    onSelect: (user: User) => void;
}

function UserCard({ user, onSelect }: UserCardProps) {
    return (
        <button onClick={() => onSelect(user)}>
            {user.name}
        </button>
    );
}
```

A generic component can accept different data types while preserving type safety.

```tsx
interface ListProps<T> {
    items: T[];
    renderItem: (item: T) => React.ReactNode;
}

function List<T>({ items, renderItem }: ListProps<T>) {
    return (
        <ul>
            {items.map((item, index) => (
                <li key={index}>
                    {renderItem(item)}
                </li>
            ))}
        </ul>
    );
}
```

Use it with strings:

```tsx
<List
    items={["Muhammad", "Ali", "Hasan"]}
    renderItem={name => <span>{name}</span>}
/>
```

Use it with objects:

```tsx
interface User {
    id: number;
    name: string;
}

<List
    items={[
        { id: 101, name: "Muhammad" },
        { id: 102, name: "Ali" }
    ]}
    renderItem={user => (
        <span>{user.name}</span>
    )}
/>
```

Generic React components are useful for reusable lists, tables, selectors, and data-driven UI components.

# 🗁 Common Function Mistakes

**Omitting parameter types**

```typescript
// Can produce an implicit any error under strict settings.
function greet(name) {
    return `Hello, ${name}`;
}
```

Prefer:

```typescript
function greet(name: string): string {
    return `Hello, ${name}`;
}
```

**Declaring an incorrect return type**

```typescript
function getAge(): number {
    // Type error:
    // return "28";

    return 28;
}
```

**Using optional parameters before required parameters**

```typescript
// Invalid function declaration:
// function createUser(name?: string, age: number): void {}
```

Place required parameters first or use an options object.

**Confusing `void` with `never`**

* `void` means the caller should not rely on a meaningful return value.
* `never` means the function cannot complete normally.

**Ignoring promise rejections**

```typescript
async function saveData(): Promise<void> {
    throw new Error("Save failed");
}

saveData().catch(error => {
    console.error(error);
});
```

Callers should handle rejected promises appropriately.

**Using `any` unnecessarily**

```typescript
function process(value: any): any {
    return value;
}
```

Prefer generics or `unknown`, depending on the intended behavior.

**Using unsafe type assertions**

```typescript
const user = {} as User;
```

This assertion does not create or validate the required properties. Prefer constructing a valid object or validating external data.

# 🗁 Function Best Practices

* Explicitly type public function parameters.
* Use meaningful function and parameter names.
* Prefer small functions with a single responsibility.
* Use return type annotations for public APIs and complex implementations.
* Let TypeScript infer simple local return types when appropriate.
* Use optional parameters only when omission is meaningful.
* Prefer options objects for functions with many optional settings.
* Use rest parameters for variable-length argument lists.
* Use generics when input and output types are related.
* Use overloads when they improve public call signatures.
* Prefer `unknown` over `any` for untrusted values.
* Handle asynchronous errors explicitly.
* Avoid unnecessary type assertions.
* Enable strict compiler settings.
* Keep callback signatures precise.
* Document side effects and exceptional behavior when relevant.
* Validate external data at runtime rather than relying only on type assertions.

# 🗁 Quick Reference

| Syntax | Purpose |
|---|---|
| `function greet(): void {}` | Function declaration |
| `function add(a: number, b: number): number {}` | Typed parameters and return |
| `const greet = (name: string) => name` | Arrow function |
| `type Handler = (value: string) => void` | Function type alias |
| `name?: string` | Optional parameter |
| `name = "Guest"` | Default parameter |
| `...values: number[]` | Rest parameter |
| `function run(): void {}` | No meaningful return value |
| `function fail(): never {}` | Never completes normally |
| `function identity<T>(value: T): T` | Generic function |
| `function format(value: string): string` | Function overload signature |
| `this: User` | Explicit `this` parameter |
| `async function load(): Promise<User>` | Async function |
| `value is User` | Type predicate |
| `asserts value is User` | Assertion function |
| `new (name: string): User` | Constructor signature |
| `Parameters<typeof fn>` | Extract parameter types |
| `ReturnType<typeof fn>` | Extract return type |
| `ThisParameterType<typeof fn>` | Extract explicit `this` type |
| `OmitThisParameter<typeof fn>` | Remove explicit `this` parameter |

# 🗁 Official Documentation

* [TypeScript Functions](https://www.typescriptlang.org/docs/handbook/2/functions.html)
* [TypeScript Everyday Types](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html)
* [TypeScript Generics](https://www.typescriptlang.org/docs/handbook/2/generics.html)
* [TypeScript Narrowing](https://www.typescriptlang.org/docs/handbook/2/narrowing.html)
* [TypeScript Type Compatibility](https://www.typescriptlang.org/docs/handbook/type-compatibility.html)
* [TypeScript Utility Types](https://www.typescriptlang.org/docs/handbook/utility-types.html)
* [TypeScript Compiler Options](https://www.typescriptlang.org/tsconfig)

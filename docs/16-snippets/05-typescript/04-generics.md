# TypeScript Generics

Generics allow developers to create reusable components, functions, interfaces, classes, and type aliases that work with different data types while preserving type safety.

Instead of writing separate implementations for different types, generics allow a type to be supplied as a parameter.

Generics are one of the most important features for building scalable TypeScript applications, reusable libraries, APIs, and data structures.

# 🗁 What Are Generics?

A generic is a type parameter that represents a type supplied when using a function, interface, class, or type alias.

Consider a function that returns the same value it receives.

Without generics:

```typescript
function getString(value: string): string {
    return value;
}

function getNumber(value: number): number {
    return value;
}

function getBoolean(value: boolean): boolean {
    return value;
}
```

This approach requires separate functions for different types.

With generics:

```typescript
function identity<T>(value: T): T {
    return value;
}

const username = identity<string>("Muhammad");
const age = identity<number>(28);
const active = identity<boolean>(true);
```

The generic parameter `T` represents the type supplied to the function.

The same function works with different types without losing type information.

# 🗁 Generic Type Parameter

A generic type parameter is commonly represented by a single uppercase letter.

Common conventions:

| Parameter | Meaning |
|---|---|
| `T` | Type |
| `K` | Key |
| `V` | Value |
| `E` | Element |
| `R` | Result or return type |
| `U` | Another type parameter |

These are conventions, not reserved keywords. Descriptive names are also appropriate.

```typescript
function identity<Type>(value: Type): Type {
    return value;
}

const result = identity<string>("Hello");
```

# 🗁 Explicit Generic Arguments

You can explicitly specify a generic type when calling a function.

```typescript
function identity<T>(value: T): T {
    return value;
}

const username = identity<string>("Muhammad");
const score = identity<number>(95);
const isActive = identity<boolean>(true);
```

Explicit type arguments make the intended type clear.

They are particularly useful when TypeScript cannot infer the desired type from the arguments.

# 🗁 Generic Type Inference

TypeScript can often infer generic types automatically from function arguments.

```typescript
function identity<T>(value: T): T {
    return value;
}

const username = identity("Muhammad");
const score = identity(95);
const isActive = identity(true);
```

TypeScript infers:

* `username` as `string`.
* `score` as `number`.
* `isActive` as `boolean`.

Both approaches are valid:

```typescript
const first = identity<string>("Hello");

const second = identity("Hello");
```

Prefer inference when the intended type is obvious.

# 🗁 Generic Functions

Generic functions accept type parameters and use them throughout their signatures.

```typescript
function getFirst<T>(items: T[]): T | undefined {
    return items[0];
}

const firstName = getFirst(["Muhammad", "Ali", "Hasan"]);
const firstScore = getFirst([80, 90, 95]);
```

The return type depends on the supplied array type.

A generic function can also process different data structures:

```typescript
function reverseArray<T>(items: T[]): T[] {
    return [...items].reverse();
}

const names = reverseArray(["Muhammad", "Ali"]);
const numbers = reverseArray([10, 20, 30]);
```

The generic parameter preserves the element type.

# 🗁 Multiple Generic Parameters

A function can accept multiple generic parameters.

```typescript
function pair<K, V>(key: K, value: V): [K, V] {
    return [key, value];
}

const user = pair<number, string>(101, "Muhammad");

const setting = pair("darkMode", true);
```

The inferred types are:

```typescript
const user: [number, string] = [101, "Muhammad"];

const setting: [string, boolean] = ["darkMode", true];
```

Multiple generic parameters are useful when an operation combines different types.

# 🗁 Generic Constraints

Generic constraints restrict the types that can be supplied to a generic parameter.

Use the `extends` keyword.

```typescript
function printLength<T extends { length: number }>(value: T): void {
    console.log(value.length);
}

printLength("TypeScript");
printLength([10, 20, 30]);
printLength({ length: 100 });
```

The supplied type must contain a compatible `length` property.

Invalid example:

```typescript
// Type error: number does not have a length property.
// printLength(100);
```

Constraints allow generic functions to access specific properties safely.

# 🗁 Using `keyof` with Generics

The `keyof` operator creates a union of the property keys of a type.

Combine it with generics to build type-safe property access functions.

```typescript
function getProperty<T, K extends keyof T>(
    object: T,
    key: K
): T[K] {
    return object[key];
}
```

Example:

```typescript
const user = {
    id: 101,
    name: "Muhammad",
    email: "user@example.com"
};

const username = getProperty(user, "name");
const userId = getProperty(user, "id");
```

TypeScript infers:

* `username` as `string`.
* `userId` as `number`.

Invalid property names are rejected:

```typescript
// Type error:
// getProperty(user, "address");
```

This pattern is useful for reusable object utilities, form libraries, and data access functions.

# 🗁 Generic Default Types

A generic parameter can have a default type.

```typescript
interface ApiResponse<T = string> {
    success: boolean;
    data: T;
}
```

When no generic argument is provided, TypeScript uses the default.

```typescript
const response: ApiResponse = {
    success: true,
    data: "User loaded"
};
```

A different type can be specified explicitly:

```typescript
const userResponse: ApiResponse<number> = {
    success: true,
    data: 101
};
```

Generic defaults are useful when a type has a common default behavior.

# 🗁 Multiple Generic Defaults

An interface can define several generic parameters with defaults.

```typescript
interface Result<T = string, E = Error> {
    data: T;
    error?: E;
}
```

Use the default types:

```typescript
const result: Result = {
    data: "Operation completed"
};
```

Override one or both parameters:

```typescript
const userResult: Result<number, string> = {
    data: 101,
    error: "User not found"
};
```

Generic parameters with defaults must follow required generic parameters.

# 🗁 Generic Interfaces

Interfaces can use generic parameters to describe reusable object structures.

```typescript
interface Box<T> {
    value: T;
}
```

Create boxes with different types:

```typescript
const stringBox: Box<string> = {
    value: "Hello"
};

const numberBox: Box<number> = {
    value: 100
};

const booleanBox: Box<boolean> = {
    value: true
};
```

The interface remains reusable while preserving the type of its contents.

# 🗁 Generic Interfaces with Multiple Properties

A generic interface can describe complex data structures.

```typescript
interface ApiResponse<T> {
    success: boolean;
    data: T;
    message: string;
    timestamp: Date;
}
```

Example:

```typescript
interface User {
    id: number;
    name: string;
}

const response: ApiResponse<User> = {
    success: true,
    data: {
        id: 101,
        name: "Muhammad"
    },
    message: "User retrieved successfully",
    timestamp: new Date()
};
```

The same interface can represent different response payloads.

```typescript
const numberResponse: ApiResponse<number[]> = {
    success: true,
    data: [10, 20, 30],
    message: "Numbers retrieved",
    timestamp: new Date()
};
```

# 🗁 Generic Interface Constraints

Generic interfaces can restrict their parameters.

```typescript
interface Entity {
    id: number;
}

interface Repository<T extends Entity> {
    getById(id: number): T | undefined;
    save(item: T): void;
}
```

Define an entity:

```typescript
interface User extends Entity {
    name: string;
    email: string;
}
```

Implement the repository:

```typescript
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

The constraint guarantees that every repository entity contains a numeric `id`.

# 🗁 Generic Classes

Classes can use generic parameters to work with different types.

```typescript
class Storage<T> {
    private value: T;

    constructor(value: T) {
        this.value = value;
    }

    getValue(): T {
        return this.value;
    }

    setValue(value: T): void {
        this.value = value;
    }
}
```

Create instances:

```typescript
const stringStorage = new Storage<string>("Hello");

const numberStorage = new Storage<number>(100);

console.log(stringStorage.getValue());
console.log(numberStorage.getValue());
```

TypeScript can also infer the generic argument from the constructor:

```typescript
const storage = new Storage("TypeScript");
```

# 🗁 Generic Classes with Multiple Parameters

A class can accept multiple generic types.

```typescript
class KeyValueStore<K, V> {
    private items = new Map<K, V>();

    set(key: K, value: V): void {
        this.items.set(key, value);
    }

    get(key: K): V | undefined {
        return this.items.get(key);
    }

    delete(key: K): boolean {
        return this.items.delete(key);
    }
}
```

Example:

```typescript
const users = new KeyValueStore<number, string>();

users.set(101, "Muhammad");
users.set(102, "Ali");

console.log(users.get(101));
```

The class preserves the key and value types throughout its operations.

# 🗁 Generic Classes with Constraints

A generic class can require a particular structure.

```typescript
interface Identifiable {
    id: number;
}

class Collection<T extends Identifiable> {
    private items: T[] = [];

    add(item: T): void {
        this.items.push(item);
    }

    findById(id: number): T | undefined {
        return this.items.find(item => item.id === id);
    }

    getAll(): T[] {
        return [...this.items];
    }
}
```

Example:

```typescript
interface User {
    id: number;
    name: string;
}

const users = new Collection<User>();

users.add({
    id: 101,
    name: "Muhammad"
});

console.log(users.findById(101));
```

The constraint allows the class to access `id` safely.

# 🗁 Generic Type Aliases

Type aliases can define generic types.

```typescript
type Container<T> = {
    value: T;
};
```

Example:

```typescript
type UserContainer = Container<{
    id: number;
    name: string;
}>;

const user: UserContainer = {
    value: {
        id: 101,
        name: "Muhammad"
    }
};
```

Generic aliases are useful for defining reusable data structures and application models.

# 🗁 Generic Tuple Types

Generics can preserve the types of tuple elements.

```typescript
type Pair<T, U> = [T, U];

const user: Pair<number, string> = [
    101,
    "Muhammad"
];

const setting: Pair<string, boolean> = [
    "darkMode",
    true
];
```

A generic tuple function:

```typescript
function createPair<T, U>(first: T, second: U): [T, U] {
    return [first, second];
}

const pair = createPair(101, "Muhammad");
```

# 🗁 Generic Array Types

Generic array syntax uses `Array<T>`.

```typescript
const names: Array<string> = [
    "Muhammad",
    "Ali",
    "Hasan"
];

const scores: Array<number> = [
    80,
    90,
    95
];
```

It is equivalent to:

```typescript
const names: string[] = [
    "Muhammad",
    "Ali",
    "Hasan"
];
```

Both forms are valid. Use a consistent convention throughout the project.

# 🗁 Generic Functions with Callback Parameters

Generics are useful when a function accepts callbacks and preserves their input and output types.

```typescript
function transform<T, U>(
    value: T,
    callback: (input: T) => U
): U {
    return callback(value);
}
```

Example:

```typescript
const result = transform(100, value => value.toString());

console.log(result.toUpperCase());
```

TypeScript infers:

* Input type as `number`.
* Callback output type as `string`.
* Function return type as `string`.

# 🗁 Generic Functions with Promises

Generics can represent asynchronous return values.

```typescript
async function fetchData<T>(
    url: string
): Promise<T> {
    const response = await fetch(url);

    if (!response.ok) {
        throw new Error(`HTTP error: ${response.status}`);
    }

    return response.json() as Promise<T>;
}
```

Define the expected data type:

```typescript
interface User {
    id: number;
    name: string;
    email: string;
}
```

Use the function:

```typescript
async function getUser(): Promise<void> {
    const user = await fetchData<User>(
        "https://api.example.com/users/101"
    );

    console.log(user.name);
}
```

The generic argument describes the expected response shape at compile time. It does not validate the actual JSON returned by the server. Runtime validation is necessary when the response cannot be trusted.

# 🗁 Generic Constraints with Multiple Properties

A generic parameter can be constrained by an interface containing multiple required properties.

```typescript
interface UserIdentity {
    id: number;
    name: string;
}

function printUser<T extends UserIdentity>(user: T): void {
    console.log(user.id);
    console.log(user.name);
}
```

An object with additional properties is also accepted:

```typescript
printUser({
    id: 101,
    name: "Muhammad",
    email: "user@example.com"
});
```

The supplied type must contain the required structure but can include additional members.

# 🗁 Generic Constraints with `keyof`

Use `keyof` to restrict a generic parameter to the keys of another type.

```typescript
function updateProperty<T, K extends keyof T>(
    object: T,
    key: K,
    value: T[K]
): T {
    return {
        ...object,
        [key]: value
    };
}
```

Example:

```typescript
const user = {
    id: 101,
    name: "Muhammad",
    active: true
};

const updatedUser = updateProperty(
    user,
    "name",
    "Iqbal"
);
```

The key and value types are related. TypeScript prevents assigning a boolean to the `name` property.

# 🗁 Generic Constraints with `typeof`

The `typeof` operator can derive a type from an existing value.

```typescript
const defaultUser = {
    id: 0,
    name: ""
};

type User = typeof defaultUser;

function createUser<T extends User>(user: T): T {
    return user;
}
```

This technique helps reuse existing object structures as generic constraints.

# 🗁 Generic Rest Parameters

Generic rest parameters can preserve the types of multiple function arguments.

```typescript
function combine<T extends unknown[]>(...items: T): T {
    return items;
}
```

Example:

```typescript
const result = combine(
    101,
    "Muhammad",
    true
);
```

The inferred type preserves the tuple:

```typescript
const result: [number, string, boolean] = [
    101,
    "Muhammad",
    true
];
```

# 🗁 Generic Variadic Tuples

Variadic tuple types allow generic tuple structures to be combined.

```typescript
type Concat<T extends unknown[], U extends unknown[]> = [...T, ...U];

type First = [string, number];
type Second = [boolean, Date];

type Combined = Concat<First, Second>;
```

The resulting type is:

```typescript
type Combined = [
    string,
    number,
    boolean,
    Date
];
```

A generic function can use the same technique:

```typescript
function concat<T extends unknown[], U extends unknown[]>(
    first: [...T],
    second: [...U]
): [...T, ...U] {
    return [...first, ...second];
}

const result = concat(
    ["Muhammad", 28],
    [true, new Date()]
);
```

# 🗁 Generic Utility Functions

Generics are useful for building common utility functions.

**Get the first array element:**

```typescript
function first<T>(items: T[]): T | undefined {
    return items[0];
}
```

**Get the last array element:**

```typescript
function last<T>(items: T[]): T | undefined {
    return items[items.length - 1];
}
```

**Remove duplicate values:**

```typescript
function unique<T>(items: T[]): T[] {
    return [...new Set(items)];
}
```

**Swap two values:**

```typescript
function swap<T, U>(first: T, second: U): [U, T] {
    return [second, first];
}
```

**Create a key-value object:**

```typescript
function createObject<K extends PropertyKey, V>(
    key: K,
    value: V
): Record<K, V> {
    return {
        [key]: value
    } as Record<K, V>;
}
```

Example:

```typescript
const user = createObject("name", "Muhammad");
```

# 🗁 Generic Repository Pattern

The repository pattern separates data access logic from application business logic.

Define a reusable repository contract:

```typescript
interface Entity {
    id: number;
}

interface Repository<T extends Entity> {
    findAll(): T[];
    findById(id: number): T | undefined;
    create(item: T): void;
    update(id: number, item: Partial<T>): boolean;
    delete(id: number): boolean;
}
```

Implement a generic in-memory repository:

```typescript
class InMemoryRepository<T extends Entity>
    implements Repository<T> {

    private items: T[] = [];

    findAll(): T[] {
        return [...this.items];
    }

    findById(id: number): T | undefined {
        return this.items.find(item => item.id === id);
    }

    create(item: T): void {
        this.items.push(item);
    }

    update(id: number, changes: Partial<T>): boolean {
        const index = this.items.findIndex(item => item.id === id);

        if (index === -1) {
            return false;
        }

        this.items[index] = {
            ...this.items[index],
            ...changes
        };

        return true;
    }

    delete(id: number): boolean {
        const index = this.items.findIndex(item => item.id === id);

        if (index === -1) {
            return false;
        }

        this.items.splice(index, 1);

        return true;
    }
}
```

Use the repository:

```typescript
interface User {
    id: number;
    name: string;
    email: string;
}

const userRepository = new InMemoryRepository<User>();

userRepository.create({
    id: 101,
    name: "Muhammad",
    email: "user@example.com"
});

userRepository.update(101, {
    name: "Iqbal"
});

console.log(userRepository.findById(101));
```

This example demonstrates how generics support reusable data access abstractions.

# 🗁 Generic Event Systems

Generics can provide type-safe event handling.

```typescript
type EventMap = {
    login: {
        userId: number;
    };

    logout: {
        userId: number;
    };

    message: {
        content: string;
        sender: string;
    };
};

class EventEmitter<Events extends object> {
    private listeners = new Map<
        keyof Events,
        Array<(payload: never) => void>
    >();

    on<K extends keyof Events>(
        event: K,
        callback: (payload: Events[K]) => void
    ): void {
        const callbacks = this.listeners.get(event) ?? [];

        callbacks.push(
            callback as (payload: never) => void
        );

        this.listeners.set(event, callbacks);
    }

    emit<K extends keyof Events>(
        event: K,
        payload: Events[K]
    ): void {
        const callbacks = this.listeners.get(event) ?? [];

        callbacks.forEach(callback => {
            callback(payload as never);
        });
    }
}
```

Use the event emitter:

```typescript
const events = new EventEmitter<EventMap>();

events.on("login", payload => {
    console.log(payload.userId);
});

events.on("message", payload => {
    console.log(payload.content);
});

events.emit("login", {
    userId: 101
});

events.emit("message", {
    content: "Hello",
    sender: "Muhammad"
});
```

The event name determines the expected payload type.

For production event systems, prefer a well-tested implementation or a simpler design if the additional type complexity is not justified.

# 🗁 Generic Types in React

Generics are commonly used in React components and hooks.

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

# 🗁 Generic Type Design Considerations

Generics improve type safety, but excessive generic complexity can make code difficult to understand.

Prefer a generic when:

* The same logic works with multiple types.
* Input and output types are related.
* A reusable data structure is needed.
* A function should preserve the supplied type.
* A component or library must support different data models.
* Several operations share a common structural contract.

Avoid generics when:

* A function only works with one specific type.
* A generic parameter does not meaningfully affect the type.
* A simple union or concrete type is clearer.
* Complex constraints provide little practical value.

# 🗁 Common Generic Mistakes

**Using `any` inside generic code:**

```typescript
function identity<T>(value: T): any {
    return value;
}
```

This loses the relationship between the input and output types.

Prefer:

```typescript
function identity<T>(value: T): T {
    return value;
}
```

**Using a generic parameter without a relationship:**

```typescript
function logValue<T>(value: string): void {
    console.log(value);
}
```

The generic parameter does not influence the function signature.

Prefer:

```typescript
function logValue<T>(value: T): void {
    console.log(value);
}
```

**Using an unconstrained type when a property is required:**

```typescript
function printId<T>(value: T): void {
    // Type error:
    // console.log(value.id);
}
```

Add an appropriate constraint:

```typescript
function printId<T extends { id: number }>(value: T): void {
    console.log(value.id);
}
```

**Confusing a generic constraint with an exact type:**

```typescript
function printName<T extends { name: string }>(value: T): void {
    console.log(value.name);
}
```

This accepts objects with additional properties. It does not require the supplied type to contain only `name`.

**Overcomplicating generic signatures:**

Avoid deeply nested generic expressions when a named interface or type alias would improve readability.

# 🗁 Generic Best Practices

* Use meaningful generic parameter names when a single letter is unclear.
* Prefer type inference when possible.
* Use constraints to describe required structures.
* Preserve relationships between input and output types.
* Avoid unnecessary use of `any`.
* Use default generic parameters when they provide a useful common case.
* Prefer reusable interfaces for complex generic structures.
* Keep generic functions focused on one responsibility.
* Use `keyof` and indexed access types for safe property operations.
* Use generic constraints instead of unsafe type assertions.
* Document advanced generic behavior.
* Avoid excessive conditional and recursive type complexity.
* Test generic utilities with different valid types.
* Use runtime validation when generics describe external data.

# 🗁 Quick Reference

| Syntax | Purpose |
|---|---|
| `function identity<T>(value: T): T` | Generic function |
| `identity<string>("Hello")` | Explicit generic argument |
| `identity("Hello")` | Generic type inference |
| `<T, U>` | Multiple generic parameters |
| `<T extends Entity>` | Generic constraint |
| `<T = string>` | Default generic type |
| `interface Box<T>` | Generic interface |
| `class Storage<T>` | Generic class |
| `type Container<T>` | Generic type alias |
| `Array<T>` | Generic array |
| `K extends keyof T` | Restrict a key to type properties |
| `T[K]` | Property type lookup |
| `Promise<T>` | Generic asynchronous result |
| `T extends U ? X : Y` | Conditional type |
| `infer U` | Infer a type inside a conditional type |
| `[...T, ...U]` | Combine tuple types |

# 🗁 Official Documentation

* [TypeScript Generics](https://www.typescriptlang.org/docs/handbook/2/generics.html)
* [TypeScript Functions](https://www.typescriptlang.org/docs/handbook/2/functions.html)
* [TypeScript Object Types](https://www.typescriptlang.org/docs/handbook/2/objects.html)
* [TypeScript Type Manipulation](https://www.typescriptlang.org/docs/handbook/2/types-from-types.html)
* [TypeScript Conditional Types](https://www.typescriptlang.org/docs/handbook/2/conditional-types.html)
* [TypeScript Mapped Types](https://www.typescriptlang.org/docs/handbook/2/mapped-types.html)
* [TypeScript Utility Types](https://www.typescriptlang.org/docs/handbook/utility-types.html)

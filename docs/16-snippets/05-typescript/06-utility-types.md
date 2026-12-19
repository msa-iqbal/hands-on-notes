# TypeScript Utility Types

Utility types are built-in TypeScript types that transform existing types into new types.

They help developers avoid repetitive type definitions, simplify complex data models, and create reusable type-safe structures.

TypeScript provides utility types for common operations such as:

* Making properties optional or required.
* Making properties readonly.
* Selecting or excluding properties.
* Extracting union members.
* Transforming object properties.
* Working with function parameters and return types.
* Extracting constructor and instance types.
* Manipulating string literal types.

Utility types are especially useful when building APIs, forms, configuration objects, repositories, reusable components, and application state models.

# 🗁 What Are Utility Types?

Utility types operate on existing types and produce new types.

Consider an existing interface:

```typescript
interface User {
    id: number;
    name: string;
    email: string;
    active: boolean;
}
```

Without utility types, a separate interface might be needed for an update operation:

```typescript
interface UpdateUser {
    id?: number;
    name?: string;
    email?: string;
    active?: boolean;
}
```

Using `Partial<T>`:

```typescript
type UpdateUser = Partial<User>;
```

TypeScript transforms every property into an optional property.

Utility types reduce duplication and keep related type definitions synchronized.

# 🗁 Partial<T>

`Partial<T>` makes all properties of a type optional.

Syntax:

```typescript
Partial<Type>
```

Example:

```typescript
interface User {
    id: number;
    name: string;
    email: string;
}

type PartialUser = Partial<User>;
```

Equivalent result:

```typescript
type PartialUser = {
    id?: number;
    name?: string;
    email?: string;
};
```

Usage:

```typescript
const update: PartialUser = {
    name: "Muhammad"
};
```

All properties can be omitted or provided individually.

**Practical example: updating an existing object**

```typescript
interface User {
    id: number;
    name: string;
    email: string;
    active: boolean;
}

function updateUser(
    user: User,
    changes: Partial<User>
): User {
    return {
        ...user,
        ...changes
    };
}

const user: User = {
    id: 101,
    name: "Muhammad",
    email: "user@example.com",
    active: true
};

const updatedUser = updateUser(user, {
    name: "Iqbal",
    active: false
});
```

`Partial<T>` is commonly used for:

* PATCH API request bodies.
* Configuration overrides.
* Form updates.
* State updates.
* Repository update operations.

# 🗁 Required<T>

`Required<T>` makes all properties of a type required.

Syntax:

```typescript
Required<Type>
```

Example:

```typescript
interface User {
    id?: number;
    name?: string;
    email?: string;
}

type RequiredUser = Required<User>;
```

Equivalent result:

```typescript
type RequiredUser = {
    id: number;
    name: string;
    email: string;
};
```

Usage:

```typescript
const user: RequiredUser = {
    id: 101,
    name: "Muhammad",
    email: "user@example.com"
};
```

A missing property produces a type error.

`Required<T>` removes optional property modifiers. It does not automatically remove `undefined` when `undefined` is explicitly part of a property's declared value type.

# 🗁 Readonly<T>

`Readonly<T>` makes all properties readonly.

Syntax:

```typescript
Readonly<Type>
```

Example:

```typescript
interface User {
    id: number;
    name: string;
}

type ReadonlyUser = Readonly<User>;
```

Usage:

```typescript
const user: ReadonlyUser = {
    id: 101,
    name: "Muhammad"
};

// Type errors:
// user.id = 102;
// user.name = "Ali";
```

Readonly properties cannot be reassigned through that readonly type.

`Readonly<T>` is useful for:

* Immutable application state.
* Configuration objects.
* Preventing accidental property reassignment.
* Defining read-only data contracts.

Readonly is a compile-time restriction. It does not automatically freeze objects at runtime.

# 🗁 Record<K, T>

`Record<K, T>` creates an object type whose keys are `K` and whose values are `T`.

Syntax:

```typescript
Record<Keys, Type>
```

Example:

```typescript
type Role = "admin" | "editor" | "user";

type Permissions = Record<Role, boolean>;
```

Equivalent result:

```typescript
type Permissions = {
    admin: boolean;
    editor: boolean;
    user: boolean;
};
```

Usage:

```typescript
const permissions: Permissions = {
    admin: true,
    editor: true,
    user: false
};
```

**Record with string keys**

```typescript
type UserRoles = Record<string, string>;

const roles: UserRoles = {
    muhammad: "admin",
    ali: "editor",
    hasan: "user"
};
```

**Record with numeric keys**

```typescript
type ScoreMap = Record<number, number>;

const scores: ScoreMap = {
    101: 90,
    102: 85,
    103: 95
};
```

**Record with object values**

```typescript
interface User {
    id: number;
    name: string;
}

type UserDirectory = Record<number, User>;

const users: UserDirectory = {
    101: {
        id: 101,
        name: "Muhammad"
    },
    102: {
        id: 102,
        name: "Ali"
    }
};
```

`Record` is useful for dictionaries, lookup tables, configuration maps, and fixed-key object structures.

# 🗁 Pick<T, K>

`Pick<T, K>` creates a new type containing only the selected properties.

Syntax:

```typescript
Pick<Type, Keys>
```

Example:

```typescript
interface User {
    id: number;
    name: string;
    email: string;
    password: string;
}

type PublicUser = Pick<User, "id" | "name" | "email">;
```

Equivalent result:

```typescript
type PublicUser = {
    id: number;
    name: string;
    email: string;
};
```

Usage:

```typescript
const user: PublicUser = {
    id: 101,
    name: "Muhammad",
    email: "user@example.com"
};
```

`Pick` is useful when creating:

* Public API response models.
* List item models.
* Form-specific data types.
* Summary objects.
* Component property types.

# 🗁 Omit<T, K>

`Omit<T, K>` creates a new type by excluding selected properties.

Syntax:

```typescript
Omit<Type, Keys>
```

Example:

```typescript
interface User {
    id: number;
    name: string;
    email: string;
    password: string;
}

type PublicUser = Omit<User, "password">;
```

Equivalent result:

```typescript
type PublicUser = {
    id: number;
    name: string;
    email: string;
};
```

Multiple properties can be excluded:

```typescript
type SafeUser = Omit<User, "password" | "email">;
```

`Omit` is useful when creating public-facing data models from internal application types.

# 🗁 Exclude<T, U>

`Exclude<T, U>` removes from a union type every member that is assignable to `U`.

Syntax:

```typescript
Exclude<UnionType, ExcludedMembers>
```

Example:

```typescript
type Status = "pending" | "success" | "error";

type ActiveStatus = Exclude<Status, "error">;
```

Result:

```typescript
type ActiveStatus = "pending" | "success";
```

Multiple members can be excluded:

```typescript
type Status = "pending" | "success" | "error" | "cancelled";

type SuccessfulOrPending = Exclude<
    Status,
    "error" | "cancelled"
>;
```

**Exclude with primitive types**

```typescript
type Mixed = string | number | boolean;

type WithoutBoolean = Exclude<Mixed, boolean>;
// string | number
```

`Exclude` is useful for:

* Removing unsupported states.
* Creating restricted unions.
* Filtering event types.
* Defining allowed operation types.

# 🗁 Extract<T, U>

`Extract<T, U>` keeps only union members assignable to `U`.

Syntax:

```typescript
Extract<UnionType, IncludedMembers>
```

Example:

```typescript
type Status = "pending" | "success" | "error" | "cancelled";

type FinalStatus = Extract<
    Status,
    "success" | "error"
>;
```

Result:

```typescript
type FinalStatus = "success" | "error";
```

**Extract with primitive types**

```typescript
type Mixed = string | number | boolean;

type NumericType = Extract<Mixed, number>;
// number
```

`Extract` is useful when narrowing large unions into smaller groups of related types.

# 🗁 NonNullable<T>

`NonNullable<T>` removes `null` and `undefined` from a type.

Syntax:

```typescript
NonNullable<Type>
```

Example:

```typescript
type Value = string | number | null | undefined;

type DefinedValue = NonNullable<Value>;
```

Result:

```typescript
type DefinedValue = string | number;
```

**Practical example**

```typescript
interface User {
    id: number;
    name: string;
}

type NullableUser = User | null | undefined;

type ValidUser = NonNullable<NullableUser>;
```

A function can use this type when it guarantees that a valid user is available.

```typescript
function processUser(user: ValidUser): void {
    console.log(user.name);
}
```

`NonNullable<T>` is useful for filtering nullable values and defining types after validation.

# 🗁 Parameters<T>

`Parameters<T>` extracts the parameter types of a function as a tuple.

Syntax:

```typescript
Parameters<FunctionType>
```

Example:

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

Result:

```typescript
type CreateUserParameters = [
    name: string,
    age: number,
    active: boolean
];
```

**Reuse function parameters**

```typescript
function logUserCreation(
    ...args: Parameters<typeof createUser>
): void {
    createUser(...args);
}
```

**Extract parameters from an arrow function**

```typescript
const calculate = (
    a: number,
    b: number
): number => a + b;

type CalculateParameters = Parameters<typeof calculate>;
// [a: number, b: number]
```

`Parameters<T>` is useful for wrappers, decorators, middleware, and reusable function utilities.

# 🗁 ConstructorParameters<T>

`ConstructorParameters<T>` extracts the parameter types of a constructor function as a tuple.

Syntax:

```typescript
ConstructorParameters<ConstructorType>
```

Example:

```typescript
class User {
    constructor(
        public name: string,
        public age: number
    ) {}
}

type UserConstructorParameters =
    ConstructorParameters<typeof User>;
```

Result:

```typescript
type UserConstructorParameters = [
    name: string,
    age: number
];
```

Usage:

```typescript
const userArguments: UserConstructorParameters = [
    "Muhammad",
    28
];

const user = new User(...userArguments);
```

This utility is useful for factories, dependency injection, and constructor wrappers.

# 🗁 ReturnType<T>

`ReturnType<T>` extracts the return type of a function.

Syntax:

```typescript
ReturnType<FunctionType>
```

Example:

```typescript
function getUser() {
    return {
        id: 101,
        name: "Muhammad"
    };
}

type User = ReturnType<typeof getUser>;
```

Result:

```typescript
type User = {
    id: number;
    name: string;
};
```

**ReturnType with asynchronous functions**

```typescript
async function fetchUser() {
    return {
        id: 101,
        name: "Muhammad"
    };
}

type FetchUserResult = ReturnType<typeof fetchUser>;
```

The resulting type is:

```typescript
type FetchUserResult = Promise<{
    id: number;
    name: string;
}>;
```

Use `Awaited<T>` to extract the resolved value type.

```typescript
type ResolvedUser = Awaited<FetchUserResult>;
```

`ReturnType<T>` is useful when deriving types from existing functions instead of maintaining duplicate type definitions.

# 🗁 InstanceType<T>

`InstanceType<T>` extracts the instance type created by a constructor function.

Syntax:

```typescript
InstanceType<ConstructorType>
```

Example:

```typescript
class User {
    constructor(
        public id: number,
        public name: string
    ) {}
}

type UserInstance = InstanceType<typeof User>;
```

Result:

```typescript
type UserInstance = User;
```

Usage:

```typescript
const user: UserInstance = new User(
    101,
    "Muhammad"
);
```

It is useful for factory functions, dependency injection, and class-based abstractions.

# 🗁 ThisParameterType<T>

`ThisParameterType<T>` extracts the declared `this` parameter type from a function.

Syntax:

```typescript
ThisParameterType<FunctionType>
```

Example:

```typescript
function greet(this: { name: string }): string {
    return `Hello, ${this.name}`;
}

type GreetingContext = ThisParameterType<typeof greet>;
```

Result:

```typescript
type GreetingContext = {
    name: string;
};
```

If a function has no explicit `this` parameter, the extracted type is `unknown`.

# 🗁 OmitThisParameter<T>

`OmitThisParameter<T>` creates a function type without its explicit `this` parameter.

Syntax:

```typescript
OmitThisParameter<FunctionType>
```

Example:

```typescript
function greet(this: { name: string }): string {
    return `Hello, ${this.name}`;
}

type BoundGreeting = OmitThisParameter<typeof greet>;
```

The resulting function type is equivalent to:

```typescript
type BoundGreeting = () => string;
```

This utility is useful when working with bound functions and APIs that manage `this` separately.

# 🗁 Awaited<T>

`Awaited<T>` recursively unwraps promise-like types to obtain their resolved value type.

Syntax:

```typescript
Awaited<Type>
```

Example:

```typescript
type Result = Awaited<Promise<string>>;
// string
```

Nested promises are also unwrapped:

```typescript
type NestedResult = Awaited<
    Promise<Promise<number>>
>;
// number
```

**Practical example**

```typescript
async function getUser() {
    return {
        id: 101,
        name: "Muhammad"
    };
}

type User = Awaited<ReturnType<typeof getUser>>;
```

The resulting type is:

```typescript
type User = {
    id: number;
    name: string;
};
```

`Awaited<T>` is useful when working with asynchronous functions and promise-based APIs.

# 🗁 Uppercase<S>

`Uppercase<S>` converts a string literal type into uppercase.

Syntax:

```typescript
Uppercase<StringType>
```

Example:

```typescript
type Role = "admin" | "editor" | "user";

type UppercaseRole = Uppercase<Role>;
```

Result:

```typescript
type UppercaseRole = "ADMIN" | "EDITOR" | "USER";
```

# 🗁 Lowercase<S>

`Lowercase<S>` converts a string literal type into lowercase.

Syntax:

```typescript
Lowercase<StringType>
```

Example:

```typescript
type Status = "SUCCESS" | "ERROR" | "PENDING";

type LowercaseStatus = Lowercase<Status>;
```

Result:

```typescript
type LowercaseStatus = "success" | "error" | "pending";
```

# 🗁 Capitalize<S>

`Capitalize<S>` converts the first character of a string literal type to uppercase.

Syntax:

```typescript
Capitalize<StringType>
```

Example:

```typescript
type Name = "muhammad" | "ali" | "hasan";

type CapitalizedName = Capitalize<Name>;
```

Result:

```typescript
type CapitalizedName = "Muhammad" | "Ali" | "Hasan";
```

# 🗁 Uncapitalize<S>

`Uncapitalize<S>` converts the first character of a string literal type to lowercase.

Syntax:

```typescript
Uncapitalize<StringType>
```

Example:

```typescript
type Name = "Muhammad" | "Ali" | "Hasan";

type UncapitalizedName = Uncapitalize<Name>;
```

Result:

```typescript
type UncapitalizedName = "muhammad" | "ali" | "hasan";
```

# 🗁 Combining String Utility Types

String utility types can be combined with template literal types.

```typescript
type EventName = "click" | "submit" | "change";

type EventHandlerName = `on${Capitalize<EventName>}`;
```

Result:

```typescript
type EventHandlerName =
    | "onClick"
    | "onSubmit"
    | "onChange";
```

Another example:

```typescript
type Environment = "DEVELOPMENT" | "PRODUCTION";

type EnvironmentKey = Lowercase<Environment>;
```

Result:

```typescript
type EnvironmentKey = "development" | "production";
```

# 🗁 Combining Utility Types

Utility types can be combined to create more specialized types.

**Partial with Pick**

Create an update type containing only selected optional properties.

```typescript
interface User {
    id: number;
    name: string;
    email: string;
    password: string;
}

type UpdateUser = Partial<
    Pick<User, "name" | "email">
>;
```

Result:

```typescript
type UpdateUser = {
    name?: string;
    email?: string;
};
```

**Omit with Required**

Remove selected properties and make the remaining properties required.

```typescript
interface User {
    id?: number;
    name?: string;
    email?: string;
    password?: string;
}

type SecureUser = Required<
    Omit<User, "password">
>;
```

Result:

```typescript
type SecureUser = {
    id: number;
    name: string;
    email: string;
};
```

**Readonly with Partial**

Create an object with optional readonly properties.

```typescript
interface Settings {
    theme: string;
    language: string;
    notifications: boolean;
}

type SettingsPatch = Readonly<Partial<Settings>>;
```

This is useful for describing immutable update payloads.

**Record with Exclude**

Create a record using only selected union members.

```typescript
type Status = "pending" | "success" | "error";

type ActiveStatus = Exclude<Status, "error">;

type StatusMessages = Record<ActiveStatus, string>;
```

Result:

```typescript
type StatusMessages = {
    pending: string;
    success: string;
};
```

# 🗁 Nested Utility Types

Utility types such as `Partial<T>` and `Readonly<T>` are shallow transformations.

They affect the properties of the immediate object type, not every nested property.

```typescript
interface Address {
    city: string;
    country: string;
}

interface User {
    id: number;
    name: string;
    address: Address;
}

type PartialUser = Partial<User>;
```

The resulting type allows `address` to be omitted, but if it is supplied, its nested properties remain required.

```typescript
const user: PartialUser = {
    name: "Muhammad",

    address: {
        city: "Dhaka",
        country: "Bangladesh"
    }
};
```

To make nested properties optional, define a recursive utility type.

```typescript
type DeepPartial<T> = {
    [K in keyof T]?: T[K] extends object
        ? DeepPartial<T[K]>
        : T[K];
};
```

Usage:

```typescript
type DeepPartialUser = DeepPartial<User>;

const update: DeepPartialUser = {
    address: {
        city: "Gazipur"
    }
};
```

This simplified implementation has limitations with arrays, functions, built-in objects, and other special structures. Production-grade deep utility types should handle those cases deliberately.

# 🗁 Custom Utility Types

TypeScript allows developers to create their own utility types using mapped types, conditional types, and type operators.

**DeepReadonly**

```typescript
type DeepReadonly<T> = {
    readonly [K in keyof T]: T[K] extends object
        ? DeepReadonly<T[K]>
        : T[K];
};
```

Example:

```typescript
interface User {
    id: number;
    profile: {
        name: string;
        email: string;
    };
}

type ReadonlyUser = DeepReadonly<User>;
```

Nested properties become readonly.

**Nullable**

```typescript
type Nullable<T> = T | null;
```

Usage:

```typescript
type Username = Nullable<string>;
```

Result:

```typescript
type Username = string | null;
```

**Maybe**

```typescript
type Maybe<T> = T | null | undefined;
```

Usage:

```typescript
type User = {
    name: Maybe<string>;
};
```

**ValueOf**

Extract the union of all property value types from an object type.

```typescript
type ValueOf<T> = T[keyof T];
```

Example:

```typescript
interface Settings {
    theme: string;
    fontSize: number;
    active: boolean;
}

type SettingValue = ValueOf<Settings>;
```

Result:

```typescript
type SettingValue = string | number | boolean;
```

**Mutable**

Remove readonly modifiers from an object type.

```typescript
type Mutable<T> = {
    -readonly [K in keyof T]: T[K];
};
```

Example:

```typescript
interface Config {
    readonly host: string;
    readonly port: number;
}

type MutableConfig = Mutable<Config>;
```

The resulting properties are writable.

# 🗁 Utility Types for API Models

Utility types help create different representations of the same domain model.

```typescript
interface User {
    id: number;
    name: string;
    email: string;
    password: string;
    active: boolean;
}
```

**Create model**

```typescript
type CreateUser = Omit<User, "id">;
```

**Update model**

```typescript
type UpdateUser = Partial<
    Pick<User, "name" | "email" | "active">
>;
```

**Public response model**

```typescript
type UserResponse = Omit<User, "password">;
```

**User summary**

```typescript
type UserSummary = Pick<User, "id" | "name">;
```

These types preserve consistency while serving different API operations.

# 🗁 Utility Types for Forms

Utility types are useful for modeling form values and partial updates.

```typescript
interface RegistrationForm {
    username: string;
    email: string;
    password: string;
    confirmPassword: string;
    age: number;
}
```

Create a type containing only fields that should be editable.

```typescript
type EditableFields = Pick<
    RegistrationForm,
    "username" | "email" | "age"
>;
```

Create a partial form update type.

```typescript
type FormUpdate = Partial<EditableFields>;
```

Define a validation error structure.

```typescript
type FormErrors = Partial<
    Record<keyof EditableFields, string>
>;
```

Example:

```typescript
const errors: FormErrors = {
    email: "Invalid email address"
};
```

# 🗁 Utility Types for Configuration

Utility types help define flexible configuration structures.

```typescript
interface AppConfig {
    host: string;
    port: number;
    debug: boolean;
    timeout: number;
}
```

Define a default configuration:

```typescript
const defaultConfig: Readonly<AppConfig> = {
    host: "localhost",
    port: 3000,
    debug: false,
    timeout: 5000
};
```

Allow partial overrides:

```typescript
function createConfig(
    overrides: Partial<AppConfig>
): AppConfig {
    return {
        ...defaultConfig,
        ...overrides
    };
}

const config = createConfig({
    port: 8080,
    debug: true
});
```

The function combines defaults with supplied overrides.

# 🗁 Utility Types for State Management

Utility types help model application states.

```typescript
interface User {
    id: number;
    name: string;
    email: string;
}

type LoadingState = {
    status: "loading";
};

type SuccessState = {
    status: "success";
    data: User[];
};

type ErrorState = {
    status: "error";
    message: string;
};

type UserState =
    | LoadingState
    | SuccessState
    | ErrorState;
```

Use `Extract` to select a particular state.

```typescript
type SuccessUserState = Extract<
    UserState,
    { status: "success" }
>;
```

Use `Exclude` to remove a particular state.

```typescript
type NonErrorUserState = Exclude<
    UserState,
    ErrorState
>;
```

This approach is useful for strongly typed loading, success, and error states.

# 🗁 Utility Types and Mapped Types

Several built-in utility types are implemented using mapped types.

For example, `Partial<T>` is conceptually similar to:

```typescript
type MyPartial<T> = {
    [K in keyof T]?: T[K];
};
```

`Required<T>` can be represented as:

```typescript
type MyRequired<T> = {
    [K in keyof T]-?: T[K];
};
```

`Readonly<T>` can be represented as:

```typescript
type MyReadonly<T> = {
    readonly [K in keyof T]: T[K];
};
```

`Pick<T, K>` can be represented as:

```typescript
type MyPick<T, K extends keyof T> = {
    [P in K]: T[P];
};
```

`Record<K, T>` can be represented as:

```typescript
type MyRecord<K extends PropertyKey, T> = {
    [P in K]: T;
};
```

These examples demonstrate how mapped types power many utility types.

# 🗁 Utility Types and Conditional Types

Some utility types use conditional types to filter or transform unions.

`Exclude<T, U>` is conceptually similar to:

```typescript
type MyExclude<T, U> = T extends U ? never : T;
```

`Extract<T, U>` is conceptually similar to:

```typescript
type MyExtract<T, U> = T extends U ? T : never;
```

`NonNullable<T>` can be represented as:

```typescript
type MyNonNullable<T> = T & {};
```

The built-in implementation is preferable in application code.

# 🗁 Utility Types and Type Safety

Utility types transform compile-time type definitions. They do not automatically validate runtime data.

For example:

```typescript
interface User {
    id: number;
    name: string;
}

type PartialUser = Partial<User>;

const input = JSON.parse('{"id": 101}') as PartialUser;
```

The assertion tells TypeScript to treat the value as `PartialUser`, but it does not verify that the input is valid.

For untrusted data, perform runtime validation before using it.

```typescript
function isPartialUser(value: unknown): value is Partial<User> {
    if (typeof value !== "object" || value === null) {
        return false;
    }

    const candidate = value as Record<string, unknown>;

    return (
        (candidate.id === undefined ||
            typeof candidate.id === "number") &&
        (candidate.name === undefined ||
            typeof candidate.name === "string")
    );
}
```

Usage:

```typescript
const input: unknown = JSON.parse('{"id": 101}');

if (isPartialUser(input)) {
    console.log(input.id);
}
```

# 🗁 Common Utility Type Mistakes

**Confusing `Pick` and `Omit`**

* `Pick<T, K>` keeps selected properties.
* `Omit<T, K>` removes selected properties.

**Confusing `Exclude` and `Extract`**

* `Exclude<T, U>` removes matching union members.
* `Extract<T, U>` keeps matching union members.

**Assuming `Partial<T>` is recursive**

```typescript
interface User {
    profile: {
        name: string;
        email: string;
    };
}

type PartialUser = Partial<User>;
```

Only the `profile` property becomes optional. Its nested properties remain required when `profile` is provided.

**Assuming `Readonly<T>` freezes an object**

```typescript
interface User {
    name: string;
}

const user: Readonly<User> = {
    name: "Muhammad"
};
```

Readonly prevents reassignment through that TypeScript type. It does not call `Object.freeze()` or provide runtime immutability.

**Using utility types without understanding their constraints**

Utility types preserve the underlying type relationships. For example, `Pick<T, K>` requires `K` to be a valid key of `T`.

**Using assertions instead of validation**

A type assertion does not validate API responses, JSON input, or user-submitted data.

# 🗁 Utility Type Best Practices

* Reuse existing types instead of duplicating object definitions.
* Use `Partial<T>` for optional updates.
* Use `Required<T>` when every property must be present.
* Use `Readonly<T>` to communicate immutable contracts.
* Use `Pick<T, K>` to expose selected properties.
* Use `Omit<T, K>` to exclude sensitive or unnecessary properties.
* Use `Record<K, T>` for dictionaries and fixed-key maps.
* Use `Exclude<T, U>` and `Extract<T, U>` to manipulate union types.
* Use `NonNullable<T>` to remove nullish types.
* Use `Parameters<T>` and `ReturnType<T>` to derive function types.
* Use `Awaited<T>` for resolved promise values.
* Prefer built-in utility types when they already solve the problem.
* Create custom utility types only when they provide clear reusable value.
* Keep complex recursive types understandable.
* Remember that utility types operate at compile time.
* Validate external data at runtime.

# 🗁 Quick Reference

| Utility Type | Purpose |
|---|---|
| `Partial<T>` | Makes all properties optional |
| `Required<T>` | Makes all properties required |
| `Readonly<T>` | Makes all properties readonly |
| `Record<K, T>` | Creates an object with specified keys and value types |
| `Pick<T, K>` | Selects specified properties |
| `Omit<T, K>` | Removes specified properties |
| `Exclude<T, U>` | Removes matching union members |
| `Extract<T, U>` | Keeps matching union members |
| `NonNullable<T>` | Removes `null` and `undefined` |
| `Parameters<T>` | Extracts function parameter types |
| `ConstructorParameters<T>` | Extracts constructor parameter types |
| `ReturnType<T>` | Extracts a function return type |
| `InstanceType<T>` | Extracts a constructor instance type |
| `ThisParameterType<T>` | Extracts an explicit `this` parameter type |
| `OmitThisParameter<T>` | Removes an explicit `this` parameter |
| `Awaited<T>` | Unwraps promise-like types |
| `Uppercase<S>` | Converts string literal types to uppercase |
| `Lowercase<S>` | Converts string literal types to lowercase |
| `Capitalize<S>` | Capitalizes the first character |
| `Uncapitalize<S>` | Lowercases the first character |

# 🗁 Official Documentation

* [TypeScript Utility Types](https://www.typescriptlang.org/docs/handbook/utility-types.html)
* [TypeScript Mapped Types](https://www.typescriptlang.org/docs/handbook/2/mapped-types.html)
* [TypeScript Conditional Types](https://www.typescriptlang.org/docs/handbook/2/conditional-types.html)
* [TypeScript Type Manipulation](https://www.typescriptlang.org/docs/handbook/2/types-from-types.html)
* [TypeScript Generics](https://www.typescriptlang.org/docs/handbook/2/generics.html)
* [TypeScript Everyday Types](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html)

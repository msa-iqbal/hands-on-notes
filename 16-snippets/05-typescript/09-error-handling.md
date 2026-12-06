# TypeScript Error Handling

Error handling is an essential part of reliable software development. Applications interact with external services, databases, files, user input, and runtime environments where failures can occur.

TypeScript provides several mechanisms for describing, detecting, and handling errors. It builds on JavaScript's runtime error-handling features while adding static type checking.

TypeScript does not eliminate runtime errors. Instead, it helps developers model failure conditions, narrow unknown error values, and implement predictable error-handling strategies.

This document covers:

* JavaScript exceptions and TypeScript error types.
* `try`, `catch`, and `finally`.
* The `unknown` type in catch clauses.
* Throwing built-in and custom errors.
* Custom error classes.
* Error propagation and rethrowing.
* Result types and error unions.
* Async error handling.
* API and validation errors.
* Type-safe error handling patterns.

# 🗁 Understanding Errors

An error represents a problem that prevents an operation from completing as expected.

Common error categories include:

| Error Category | Description | Example |
|---|---|---|
| Syntax error | Invalid program syntax | Missing closing bracket |
| Type error | Invalid type usage | Calling a number as a function |
| Reference error | Accessing an unavailable variable | Undefined identifier |
| Range error | Value outside an allowed range | Invalid array length |
| URI error | Invalid URI encoding or decoding | Malformed encoded URI |
| Runtime error | Failure during execution | Accessing an unavailable resource |
| Network error | Failure during communication | Server unavailable |
| Validation error | Input does not satisfy requirements | Invalid email address |
| Business logic error | Application rule violation | Insufficient account balance |

TypeScript catches many type-related mistakes during development, but runtime errors still require explicit handling.

# 🗁 JavaScript Error Objects

JavaScript provides the built-in `Error` class for representing errors.

```typescript
const error = new Error("Something went wrong");

console.log(error.name);
console.log(error.message);
console.log(error.stack);
```

Common properties:

| Property | Description |
|---|---|
| `name` | Error type or name |
| `message` | Human-readable error message |
| `stack` | Stack trace where supported |

The `Error` object is useful for creating and propagating exceptions.

# 🗁 Built-in Error Types

JavaScript provides several built-in error classes.

**Error**

General-purpose error.

```typescript
throw new Error("Operation failed");
```

**TypeError**

Represents an operation performed on an incompatible value.

```typescript
throw new TypeError("Expected a string");
```

**ReferenceError**

Represents an invalid variable reference.

```typescript
throw new ReferenceError("User variable is not available");
```

**RangeError**

Represents a value outside an acceptable range.

```typescript
throw new RangeError("Age must be between 0 and 120");
```

**SyntaxError**

Represents invalid syntax, including malformed JSON.

```typescript
try {
    JSON.parse("{ invalid json }");
} catch (error) {
    console.error(error);
}
```

**URIError**

Represents an error related to URI encoding or decoding.

```typescript
try {
    decodeURIComponent("%");
} catch (error) {
    console.error(error);
}
```

# 🗁 try...catch Statement

The `try...catch` statement handles exceptions without terminating the entire application flow.

Syntax:

```typescript
try {
    // Code that may throw an error
} catch (error) {
    // Handle the error
}
```

Example:

```typescript
try {
    const result = JSON.parse('{"name":"Muhammad"}');

    console.log(result.name);
} catch (error) {
    console.error("Unable to parse JSON");
}
```

If the code inside `try` throws an exception, execution moves to the `catch` block.

If no exception occurs, the `catch` block is skipped.

# 🗁 The unknown Type in Catch Clauses

TypeScript treats caught values as `unknown` when `useUnknownInCatchVariables` is enabled. This behavior is included in strict configurations.

```typescript
try {
    throw new Error("Something went wrong");
} catch (error) {
    console.log(error);
}
```

An `unknown` value cannot be used without first narrowing its type.

```typescript
try {
    throw new Error("Database connection failed");
} catch (error) {
    // TypeScript requires narrowing before
    // accessing error.message.

    if (error instanceof Error) {
        console.error(error.message);
    }
}
```

This is safer than assuming every thrown value is an `Error` instance.

# 🗁 Checking Unknown Error Values

JavaScript allows throwing any value, not only `Error` objects.

```typescript
throw "Something went wrong";

throw 404;

throw {
    message: "Request failed"
};
```

Therefore, robust error handling should account for different thrown values.

A reusable error-message function:

```typescript
function getErrorMessage(error: unknown): string {
    if (error instanceof Error) {
        return error.message;
    }

    if (typeof error === "string") {
        return error;
    }

    return "An unexpected error occurred";
}
```

Usage:

```typescript
try {
    throw new Error("Unable to connect");
} catch (error) {
    console.error(getErrorMessage(error));
}
```

This function provides a consistent message without unsafe type assertions.

# 🗁 Handling Unknown Object Errors

Sometimes an external library or legacy application throws an object rather than an `Error`.

Use runtime checks to inspect its structure.

```typescript
function getErrorMessage(error: unknown): string {
    if (error instanceof Error) {
        return error.message;
    }

    if (
        typeof error === "object" &&
        error !== null &&
        "message" in error &&
        typeof error.message === "string"
    ) {
        return error.message;
    }

    return "Unknown error";
}
```

The `in` operator and property type check narrow the value before accessing `message`.

# 🗁 finally Block

The `finally` block executes after `try` and `catch`, regardless of whether an exception occurred.

```typescript
try {
    console.log("Opening connection");

    throw new Error("Connection failed");
} catch (error) {
    console.error("Error:", getErrorMessage(error));
} finally {
    console.log("Closing connection");
}
```

Typical uses include:

* Releasing resources.
* Closing connections.
* Cleaning up temporary state.
* Hiding loading indicators.
* Resetting application flags.

Example:

```typescript
let isLoading = true;

try {
    await fetch("/api/users");
} catch (error) {
    console.error(getErrorMessage(error));
} finally {
    isLoading = false;
}
```

A `finally` block executes even when control leaves the `try` or `catch` block through `return` or `throw`.

Avoid returning or throwing from `finally` unless intentionally overriding an earlier return value or exception.

# 🗁 Throwing Errors

The `throw` statement raises an exception.

```typescript
function divide(a: number, b: number): number {
    if (b === 0) {
        throw new Error("Division by zero is not allowed");
    }

    return a / b;
}
```

Usage:

```typescript
try {
    console.log(divide(10, 2));
    console.log(divide(10, 0));
} catch (error) {
    console.error(getErrorMessage(error));
}
```

After a `throw` statement executes, the current function stops unless the exception is caught within that function.

Prefer throwing `Error` instances instead of strings or arbitrary values.

# 🗁 Throwing Built-in Errors

Choose a built-in error class that best describes the failure.

```typescript
function validateAge(age: number): void {
    if (typeof age !== "number") {
        throw new TypeError("Age must be a number");
    }

    if (!Number.isFinite(age)) {
        throw new TypeError("Age must be a finite number");
    }

    if (age < 0 || age > 120) {
        throw new RangeError("Age must be between 0 and 120");
    }
}
```

Usage:

```typescript
try {
    validateAge(150);
} catch (error) {
    console.error(getErrorMessage(error));
}
```

Selecting an appropriate error type makes failures easier to understand and handle.

# 🗁 Custom Error Classes

Custom error classes represent application-specific failures.

Extend the built-in `Error` class.

```typescript
class ValidationError extends Error {
    constructor(message: string) {
        super(message);

        this.name = "ValidationError";
    }
}
```

Usage:

```typescript
function createUser(name: string): void {
    if (!name.trim()) {
        throw new ValidationError("Name is required");
    }
}

try {
    createUser("");
} catch (error) {
    if (error instanceof ValidationError) {
        console.error(error.message);
    }
}
```

Custom classes allow errors to carry meaningful application-specific information.

# 🗁 Custom Error with Additional Properties

A custom error can contain extra properties.

```typescript
class HttpError extends Error {
    constructor(
        message: string,
        public readonly statusCode: number
    ) {
        super(message);

        this.name = "HttpError";
    }
}
```

Usage:

```typescript
throw new HttpError("User not found", 404);
```

Handle the error:

```typescript
try {
    throw new HttpError("User not found", 404);
} catch (error) {
    if (error instanceof HttpError) {
        console.error(error.statusCode);
        console.error(error.message);
    }
}
```

This pattern is useful for HTTP responses, database failures, and application-level error reporting.

# 🗁 Error Cause

Modern JavaScript supports the `cause` property in `Error` options.

It allows a higher-level error to retain the original failure.

```typescript
try {
    JSON.parse("{ invalid }");
} catch (error) {
    throw new Error(
        "Unable to load application configuration",
        {
            cause: error
        }
    );
}
```

The original error can be inspected through `cause`.

```typescript
try {
    loadConfiguration();
} catch (error) {
    if (error instanceof Error) {
        console.error(error.message);
        console.error(error.cause);
    }
}
```

Error causes are useful when adding context without losing the original failure information.

# 🗁 Custom Error Hierarchies

A shared base error class can provide common behavior.

```typescript
class AppError extends Error {
    constructor(
        message: string,
        public readonly code: string
    ) {
        super(message);

        this.name = new.target.name;
    }
}
```

Create specialized errors:

```typescript
class ValidationError extends AppError {
    constructor(message: string) {
        super(message, "VALIDATION_ERROR");
    }
}

class NotFoundError extends AppError {
    constructor(message: string) {
        super(message, "NOT_FOUND");
    }
}

class AuthenticationError extends AppError {
    constructor(message: string) {
        super(message, "AUTHENTICATION_ERROR");
    }
}
```

Usage:

```typescript
throw new NotFoundError("User does not exist");
```

Handle all application errors through the base class:

```typescript
try {
    throw new NotFoundError("User does not exist");
} catch (error) {
    if (error instanceof AppError) {
        console.error(error.code);
        console.error(error.message);
    }
}
```

This provides a consistent error model across application modules.

# 🗁 Error Propagation

An error propagates through the call stack until a matching `catch` block handles it.

```typescript
function first(): void {
    second();
}

function second(): void {
    third();
}

function third(): void {
    throw new Error("Failure in third function");
}

try {
    first();
} catch (error) {
    console.error(getErrorMessage(error));
}
```

The exception moves from `third()` through `second()` and `first()` until it reaches the outer `catch`.

This allows lower-level functions to report failures while higher-level functions decide how to handle them.

# 🗁 Rethrowing Errors

A `catch` block can inspect an error and rethrow it.

```typescript
function loadUser(): void {
    try {
        throw new Error("Database unavailable");
    } catch (error) {
        console.error("User loading failed");

        throw error;
    }
}
```

The caller can handle the propagated error.

```typescript
try {
    loadUser();
} catch (error) {
    console.error("Application error:", getErrorMessage(error));
}
```

Rethrowing is useful when a function needs to log or add context but cannot recover from the failure.

# 🗁 Wrapping Errors

Error wrapping creates a higher-level error while preserving the original cause.

```typescript
class DatabaseError extends Error {
    constructor(message: string, options?: ErrorOptions) {
        super(message, options);

        this.name = "DatabaseError";
    }
}

async function loadUsers(): Promise<void> {
    try {
        throw new Error("Connection refused");
    } catch (error) {
        throw new DatabaseError(
            "Unable to load users from the database",
            { cause: error }
        );
    }
}
```

Handle the wrapped error:

```typescript
try {
    await loadUsers();
} catch (error) {
    if (error instanceof DatabaseError) {
        console.error(error.message);
        console.error("Original cause:", error.cause);
    }
}
```

Wrapping separates internal implementation details from the higher-level failure reported to the caller.

# 🗁 Error Handling with Async Functions

Asynchronous functions return promises. Errors thrown inside an `async` function reject the returned promise.

```typescript
async function getUser(): Promise<string> {
    throw new Error("Unable to retrieve user");
}
```

Handle the rejection with `try...catch`:

```typescript
async function main(): Promise<void> {
    try {
        const user = await getUser();

        console.log(user);
    } catch (error) {
        console.error(getErrorMessage(error));
    }
}

main();
```

The `await` expression throws when the awaited promise rejects, allowing the surrounding `catch` block to handle the failure.

# 🗁 Promise catch Method

Promises provide a `.catch()` method for handling rejected promises.

```typescript
function getUser(): Promise<string> {
    return Promise.reject(
        new Error("User request failed")
    );
}

getUser()
    .then((user) => {
        console.log(user);
    })
    .catch((error: unknown) => {
        console.error(getErrorMessage(error));
    });
```

Use either promise chaining or `async`/`await` according to the surrounding code structure.

# 🗁 Promise finally Method

Promises also provide a `.finally()` method.

```typescript
async function loadData(): Promise<void> {
    console.log("Loading started");

    try {
        await getUser();
    } catch (error) {
        console.error(getErrorMessage(error));
    } finally {
        console.log("Loading completed");
    }
}
```

The promise `.finally()` callback runs when the promise settles, whether fulfilled or rejected.

# 🗁 Handling Multiple Promise Failures

`Promise.all()` rejects when any input promise rejects.

```typescript
async function loadDashboard(): Promise<void> {
    try {
        const [users, products] = await Promise.all([
            fetch("/api/users"),
            fetch("/api/products")
        ]);

        console.log(users.status);
        console.log(products.status);
    } catch (error) {
        console.error(getErrorMessage(error));
    }
}
```

Use `Promise.allSettled()` when every operation should be allowed to finish, regardless of individual failures.

```typescript
const results = await Promise.allSettled([
    fetch("/api/users"),
    fetch("/api/products"),
    fetch("/api/orders")
]);

for (const result of results) {
    if (result.status === "fulfilled") {
        console.log(result.value.status);
    } else {
        console.error(getErrorMessage(result.reason));
    }
}
```

The result of each operation is represented by either a fulfilled or rejected state.

# 🗁 Async Error Handling with fetch

The `fetch()` API does not reject its promise for HTTP error status codes such as `404` or `500`.

It generally rejects for network-level failures and certain request errors.

Always check `response.ok` when handling HTTP responses.

```typescript
async function getUsers(): Promise<unknown> {
    const response = await fetch("/api/users");

    if (!response.ok) {
        throw new Error(
            `HTTP error: ${response.status}`
        );
    }

    return response.json();
}
```

Usage:

```typescript
async function main(): Promise<void> {
    try {
        const users = await getUsers();

        console.log(users);
    } catch (error) {
        console.error(getErrorMessage(error));
    }
}
```

The returned JSON is typed as `any` by the standard `Response.json()` TypeScript declaration in common DOM library versions. Treat external JSON as untrusted and validate it before using it as a specific application type.

# 🗁 Network Error Handling

Network requests can fail for several reasons:

* Server unavailable.
* DNS resolution failure.
* Connection timeout.
* Network interruption.
* CORS restrictions.
* Invalid request configuration.

A basic network request wrapper:

```typescript
async function fetchData(url: string): Promise<unknown> {
    try {
        const response = await fetch(url);

        if (!response.ok) {
            throw new Error(
                `Request failed with status ${response.status}`
            );
        }

        return await response.json();
    } catch (error) {
        throw new Error(
            "Unable to fetch data",
            { cause: error }
        );
    }
}
```

The caller can handle the resulting error:

```typescript
try {
    const data = await fetchData("/api/users");
    console.log(data);
} catch (error) {
    console.error(getErrorMessage(error));
}
```

In production applications, distinguish network failures, HTTP failures, parsing failures, and validation failures when different recovery actions are required.

# 🗁 Validation Errors

Validation errors occur when input does not satisfy application requirements.

```typescript
interface UserInput {
    name: string;
    email: string;
    age: number;
}

function validateUser(input: UserInput): void {
    if (!input.name.trim()) {
        throw new ValidationError("Name is required");
    }

    if (!input.email.includes("@")) {
        throw new ValidationError("Invalid email address");
    }

    if (input.age < 18) {
        throw new ValidationError("User must be at least 18");
    }
}
```

Usage:

```typescript
const input: UserInput = {
    name: "Muhammad",
    email: "invalid-email",
    age: 28
};

try {
    validateUser(input);
} catch (error) {
    if (error instanceof ValidationError) {
        console.error(error.message);
    }
}
```

This example demonstrates application-level validation. Production applications should use comprehensive validation rules rather than relying on simple string checks.

# 🗁 Validation with Error Collections

Sometimes an application should report multiple validation failures instead of stopping at the first one.

```typescript
interface UserInput {
    name: string;
    email: string;
    age: number;
}

function validateUser(
    input: UserInput
): string[] {
    const errors: string[] = [];

    if (!input.name.trim()) {
        errors.push("Name is required");
    }

    if (!input.email.includes("@")) {
        errors.push("Invalid email address");
    }

    if (input.age < 18) {
        errors.push("User must be at least 18");
    }

    return errors;
}
```

Usage:

```typescript
const errors = validateUser({
    name: "",
    email: "invalid",
    age: 16
});

if (errors.length > 0) {
    console.error(errors);
}
```

This approach is useful for forms where users benefit from seeing all validation errors together.

# 🗁 Error Handling with Result Types

Not every failure needs to be represented by an exception.

A `Result` type represents success and failure as explicit return values.

```typescript
type Result<T, E> =
    | {
        success: true;
        data: T;
    }
    | {
        success: false;
        error: E;
    };
```

The discriminant property `success` allows TypeScript to narrow the result.

Example:

```typescript
function divide(
    a: number,
    b: number
): Result<number, string> {
    if (b === 0) {
        return {
            success: false,
            error: "Division by zero"
        };
    }

    return {
        success: true,
        data: a / b
    };
}
```

Usage:

```typescript
const result = divide(10, 2);

if (result.success) {
    console.log(result.data);
} else {
    console.error(result.error);
}
```

This pattern makes expected failures explicit in a function's return type.

# 🗁 Result Types with Error Objects

A result type can use structured errors instead of strings.

```typescript
interface AppFailure {
    code: string;
    message: string;
}

type Result<T> =
    | {
        success: true;
        data: T;
    }
    | {
        success: false;
        error: AppFailure;
    };
```

Implementation:

```typescript
function findUser(id: number): Result<User> {
    const user = users.find((item) => item.id === id);

    if (!user) {
        return {
            success: false,
            error: {
                code: "USER_NOT_FOUND",
                message: "User does not exist"
            }
        };
    }

    return {
        success: true,
        data: user
    };
}
```

The caller can handle each outcome:

```typescript
const result = findUser(100);

if (result.success) {
    console.log(result.data.name);
} else {
    console.error(result.error.code);
    console.error(result.error.message);
}
```

Result types are especially useful for expected application failures such as missing records, validation errors, and business rule violations.

# 🗁 Discriminated Union Error Types

A discriminated union can model multiple error categories.

```typescript
type AppError =
    | {
        type: "validation";
        message: string;
        field: string;
    }
    | {
        type: "not-found";
        message: string;
        resource: string;
    }
    | {
        type: "network";
        message: string;
        statusCode?: number;
    };
```

Handle each category:

```typescript
function handleError(error: AppError): void {
    switch (error.type) {
        case "validation":
            console.error(error.field, error.message);
            break;

        case "not-found":
            console.error(error.resource, error.message);
            break;

        case "network":
            console.error(error.statusCode, error.message);
            break;
    }
}
```

TypeScript narrows the error structure according to the `type` property.

This approach avoids loosely structured error objects.

# 🗁 Never Type and Error Handling

The `never` type represents values that cannot occur.

A function that always throws an error can have a `never` return type.

```typescript
function throwError(message: string): never {
    throw new Error(message);
}
```

Another example:

```typescript
function fail(message: string): never {
    throw new Error(message);
}

function processValue(value: string | number): string {
    if (typeof value === "string") {
        return value.toUpperCase();
    }

    if (typeof value === "number") {
        return value.toString();
    }

    return fail("Unsupported value");
}
```

The `never` type is also useful for exhaustive checking.

```typescript
type Status = "success" | "error" | "loading";

function handleStatus(status: Status): string {
    switch (status) {
        case "success":
            return "Completed";

        case "error":
            return "Failed";

        case "loading":
            return "Please wait";

        default: {
            const exhaustiveCheck: never = status;
            return exhaustiveCheck;
        }
    }
}
```

If another status is added without updating the switch statement, TypeScript reports an error.

# 🗁 Type Guards for Error Handling

Type guards help determine the structure of an unknown error.

```typescript
function isError(value: unknown): value is Error {
    return value instanceof Error;
}
```

Usage:

```typescript
try {
    throw new Error("Request failed");
} catch (error) {
    if (isError(error)) {
        console.error(error.message);
    }
}
```

A custom guard can recognize application-specific error objects.

```typescript
interface ErrorWithCode {
    code: string;
    message: string;
}

function isErrorWithCode(
    value: unknown
): value is ErrorWithCode {
    return (
        typeof value === "object" &&
        value !== null &&
        "code" in value &&
        typeof value.code === "string" &&
        "message" in value &&
        typeof value.message === "string"
    );
}
```

Usage:

```typescript
function handleUnknownError(error: unknown): void {
    if (isErrorWithCode(error)) {
        console.error(error.code);
        console.error(error.message);
    }
}
```

# 🗁 Error Handling with Optional Properties

Sometimes an error may contain optional information.

```typescript
interface ApiError {
    message: string;
    statusCode?: number;
    details?: string;
}
```

Example:

```typescript
function displayApiError(error: ApiError): void {
    console.error(error.message);

    if (error.statusCode !== undefined) {
        console.error("Status:", error.statusCode);
    }

    if (error.details) {
        console.error("Details:", error.details);
    }
}
```

Optional chaining can also be used when accessing optional properties.

```typescript
console.log(error.details?.toUpperCase());
```

# 🗁 Error Handling in Express Applications

Backend applications often need consistent error handling across routes and services.

A custom application error:

```typescript
class HttpError extends Error {
    constructor(
        message: string,
        public readonly statusCode: number
    ) {
        super(message);

        this.name = "HttpError";
    }
}
```

A service function:

```typescript
interface User {
    id: number;
    name: string;
}

const users: User[] = [
    { id: 1, name: "Muhammad" },
    { id: 2, name: "Ali" }
];

function getUserById(id: number): User {
    const user = users.find((item) => item.id === id);

    if (!user) {
        throw new HttpError("User not found", 404);
    }

    return user;
}
```

Express route handler:

```typescript
import express from "express";

const app = express();

app.get("/users/:id", (req, res, next) => {
    try {
        const id = Number(req.params.id);

        if (!Number.isInteger(id) || id <= 0) {
            throw new HttpError("Invalid user ID", 400);
        }

        const user = getUserById(id);

        res.json(user);
    } catch (error) {
        next(error);
    }
});
```

Centralized error middleware:

```typescript
import type {
    ErrorRequestHandler
} from "express";

const errorHandler: ErrorRequestHandler = (
    error,
    req,
    res,
    next
) => {
    if (res.headersSent) {
        next(error);
        return;
    }

    if (error instanceof HttpError) {
        res.status(error.statusCode).json({
            success: false,
            message: error.message
        });

        return;
    }

    console.error(error);

    res.status(500).json({
        success: false,
        message: "Internal server error"
    });
};

app.use(errorHandler);
```

This example uses Express's four-argument error middleware signature. In production, validate route parameters and avoid exposing internal exception details to clients.

# 🗁 Error Handling in Node.js

Node.js applications have several error-handling mechanisms.

**Synchronous exceptions**

```typescript
try {
    JSON.parse("{ invalid }");
} catch (error) {
    console.error(getErrorMessage(error));
}
```

**Promise rejections**

```typescript
async function main(): Promise<void> {
    try {
        await Promise.reject(
            new Error("Operation failed")
        );
    } catch (error) {
        console.error(getErrorMessage(error));
    }
}
```

**Callback errors**

Node.js APIs commonly use the error-first callback pattern.

```typescript
import { readFile } from "node:fs";

readFile("data.txt", "utf8", (error, data) => {
    if (error) {
        console.error(error.message);
        return;
    }

    console.log(data);
});
```

Always handle errors according to the API's documented failure mechanism.

# 🗁 Error Handling in File Operations

File operations may fail because of missing files, permission problems, invalid paths, or storage issues.

```typescript
import { readFile } from "node:fs/promises";

async function readConfiguration(): Promise<string> {
    try {
        return await readFile(
            "config.json",
            "utf8"
        );
    } catch (error) {
        throw new Error(
            "Unable to read configuration file",
            { cause: error }
        );
    }
}
```

Usage:

```typescript
try {
    const config = await readConfiguration();

    console.log(config);
} catch (error) {
    console.error(getErrorMessage(error));
}
```

# 🗁 Error Handling in JSON Parsing

`JSON.parse()` throws a `SyntaxError` when the input contains invalid JSON.

```typescript
function parseJson<T = unknown>(json: string): T {
    try {
        return JSON.parse(json) as T;
    } catch (error) {
        if (error instanceof SyntaxError) {
            throw new Error("Invalid JSON input", {
                cause: error
            });
        }

        throw error;
    }
}
```

Usage:

```typescript
try {
    const data = parseJson(
        '{"name":"Muhammad"}'
    );

    console.log(data);
} catch (error) {
    console.error(getErrorMessage(error));
}
```

The generic type parameter does not validate the parsed data. The assertion only affects TypeScript's static type checking. Runtime validation is still required before trusting external JSON.

# 🗁 Runtime Data Validation

TypeScript types disappear during compilation. They cannot validate incoming JSON, HTTP requests, or database records at runtime.

For example:

```typescript
interface User {
    id: number;
    name: string;
}

const input: unknown = JSON.parse(
    '{"id":101,"name":"Muhammad"}'
);
```

Use a type guard to validate the structure:

```typescript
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
if (isUser(input)) {
    console.log(input.name);
} else {
    throw new ValidationError("Invalid user data");
}
```

For complex schemas, a runtime validation library can reduce repetitive validation code.

# 🗁 Logging Errors

Logging records information about failures for debugging and monitoring.

```typescript
try {
    throw new Error("Database connection failed");
} catch (error) {
    console.error("Application failure:", error);
}
```

A reusable logger:

```typescript
function logError(
    context: string,
    error: unknown
): void {
    console.error({
        context,
        message: getErrorMessage(error),
        timestamp: new Date().toISOString()
    });
}
```

Usage:

```typescript
try {
    throw new Error("Request timeout");
} catch (error) {
    logError("User service", error);
}
```

Production logging should include useful context such as request identifiers and operation names. Avoid logging passwords, access tokens, personal data, or other secrets.

# 🗁 Error Handling Architecture

A typical application separates error handling into multiple layers.

```mermaid
flowchart TD
    A[User Request] --> B[Controller or Route]
    B --> C[Service Layer]
    C --> D[Repository or External API]
    D --> E{Operation Successful?}
    E -->|Yes| F[Return Data]
    E -->|No| G[Create or Propagate Error]
    G --> H[Centralized Error Handler]
    H --> I[Log Error]
    H --> J[Return Safe Error Response]
```

Responsibilities:

* Controller: receives input and coordinates application operations.
* Service: implements business logic and application rules.
* Repository: handles database and persistence operations.
* Error handler: converts failures into consistent responses.
* Logger: records diagnostic information.

This separation keeps error-handling behavior consistent and maintainable.

# 🗁 Common Error Handling Mistakes

**Using any for caught errors**

```typescript
try {
    performOperation();
} catch (error: any) {
    console.log(error.message);
}
```

Using `any` bypasses type checking. Prefer `unknown` and narrow the value.

**Assuming every thrown value is an Error**

JavaScript permits throwing strings, numbers, objects, and other values. Use runtime checks before accessing error properties.

**Ignoring rejected promises**

```typescript
// Avoid leaving a rejected promise unhandled.
getUser();
```

Await the promise or attach a rejection handler.

**Assuming fetch rejects on HTTP errors**

A `404` or `500` response does not normally reject the `fetch()` promise. Check `response.ok`.

**Swallowing errors**

```typescript
try {
    performOperation();
} catch (error) {
    // Nothing happens.
}
```

An empty catch block hides failures. Handle, report, or deliberately suppress errors only when appropriate.

**Throwing strings**

```typescript
// Avoid
throw "Something failed";
```

Prefer `Error` instances.

**Losing the original error**

Creating a new error without preserving the cause can make debugging difficult.

Use the `cause` option when wrapping errors.

**Exposing internal errors to clients**

Internal stack traces and database messages should not be returned directly in public API responses.

**Using exceptions for every expected outcome**

For predictable failures such as validation or missing records, a `Result` type may provide a clearer contract.

**Returning from finally**

A `return` or `throw` inside `finally` can override an earlier return value or exception. Keep cleanup logic separate from control-flow decisions.

# 🗁 Error Handling Best Practices

* Use `unknown` for caught error values.
* Narrow error values before accessing their properties.
* Prefer `Error` instances over strings or arbitrary thrown values.
* Create custom error classes for meaningful application failures.
* Use error codes when callers need stable error identification.
* Preserve original errors through the `cause` property.
* Handle rejected promises explicitly.
* Check `response.ok` when using `fetch()`.
* Validate external data at runtime.
* Use discriminated unions for structured error models.
* Use `Result` types for expected failures when appropriate.
* Keep error handling at the layer responsible for recovery.
* Use centralized error middleware in backend applications.
* Avoid swallowing errors silently.
* Avoid exposing sensitive implementation details.
* Log useful context without logging secrets.
* Keep cleanup operations in `finally`.
* Use exhaustive checking for discriminated error unions.
* Document the expected error behavior of public functions.

# 🗁 Quick Reference

| Feature | Syntax | Purpose |
|---|---|---|
| Error creation | `new Error("message")` | Creates an error |
| Throw error | `throw new Error()` | Raises an exception |
| Try block | `try { }` | Executes potentially failing code |
| Catch block | `catch (error: unknown)` | Handles exceptions |
| Finally block | `finally { }` | Performs cleanup |
| Error message | `error.message` | Reads an error message after narrowing |
| Error type check | `error instanceof Error` | Checks an Error instance |
| Error cause | `new Error("message", { cause })` | Preserves original failure |
| Custom error | `class MyError extends Error` | Defines application-specific errors |
| Async handling | `try { await task(); } catch { }` | Handles rejected promises |
| Promise handling | `.catch()` | Handles promise rejection |
| Promise cleanup | `.finally()` | Runs after promise settlement |
| Unknown value | `unknown` | Requires narrowing before use |
| Type predicate | `value is SomeType` | Defines a custom type guard |
| Never return | `(): never` | Represents a function that cannot return normally |
| Result type | `Result<T, E>` | Models success and failure as values |
| Error propagation | `throw error` | Passes failure to the caller |
| Error logging | `console.error()` | Reports diagnostic information |

# 🗁 Official Documentation

* [TypeScript Handbook: Everyday Types](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html)
* [TypeScript Handbook: Narrowing](https://www.typescriptlang.org/docs/handbook/2/narrowing.html)
* [TypeScript Handbook: Functions](https://www.typescriptlang.org/docs/handbook/2/functions.html)
* [TypeScript Compiler Options](https://www.typescriptlang.org/tsconfig/)
* [TypeScript: useUnknownInCatchVariables](https://www.typescriptlang.org/tsconfig/#useUnknownInCatchVariables)
* [MDN: Error](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Error)
* [MDN: try...catch](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/try...catch)
* [MDN: throw](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/throw)
* [MDN: Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)
* [MDN: Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API)
* [Node.js: Errors](https://nodejs.org/api/errors.html)

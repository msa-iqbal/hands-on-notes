# TypeScript Common Tasks

TypeScript is designed to make JavaScript development safer and more maintainable through static typing. Many everyday programming tasks involve combining TypeScript's type system with JavaScript's built-in APIs and common development patterns.

This document provides practical TypeScript examples for frequently performed programming tasks, including:

* Working with strings, numbers, arrays, and objects.
* Transforming and filtering data.
* Handling dates and JSON.
* Working with asynchronous operations.
* Creating reusable utility functions.
* Managing application configuration.
* Handling API requests and responses.
* Writing type-safe application logic.
* Using modern JavaScript features with TypeScript.

# 🗁 String Operations

**Declare strings**

```typescript
const firstName: string = "Muhammad";
const lastName: string = "Iqbal";
```

**Concatenate strings**

```typescript
const fullName = firstName + " " + lastName;
```

**Use template literals**

```typescript
const greeting = `Hello, ${fullName}!`;

console.log(greeting);
```

**Convert string case**

```typescript
const text = "TypeScript Programming";

console.log(text.toUpperCase());
console.log(text.toLowerCase());
```

**Remove whitespace**

```typescript
const input = "  TypeScript  ";

console.log(input.trim());
console.log(input.trimStart());
console.log(input.trimEnd());
```

**Check whether a string contains text**

```typescript
const message = "Learning TypeScript";

console.log(message.includes("TypeScript"));
console.log(message.startsWith("Learning"));
console.log(message.endsWith("Script"));
```

**Replace text**

```typescript
const message = "Hello JavaScript";

const updated = message.replace(
    "JavaScript",
    "TypeScript"
);

console.log(updated);
```

**Split a string**

```typescript
const technologies = "HTML,CSS,JavaScript,TypeScript";

const items: string[] = technologies.split(",");

console.log(items);
```

**Convert a string to an array of characters**

```typescript
const characters = Array.from("TypeScript");

console.log(characters);
```

**Check empty or whitespace-only strings**

```typescript
function isEmpty(value: string): boolean {
    return value.trim().length === 0;
}

console.log(isEmpty("   "));
```

# 🗁 Number Operations

**Declare numbers**

```typescript
const age: number = 28;
const price: number = 99.99;
const quantity: number = 5;
```

**Convert strings to numbers**

```typescript
const integerValue = Number.parseInt("100", 10);
const decimalValue = Number.parseFloat("99.50");

console.log(integerValue);
console.log(decimalValue);
```

**Validate numeric values**

```typescript
const value = Number("123");

console.log(Number.isNaN(value));
console.log(Number.isFinite(value));
console.log(Number.isInteger(value));
```

**Round numbers**

```typescript
const number = 12.5678;

console.log(Math.round(number));
console.log(Math.floor(number));
console.log(Math.ceil(number));
console.log(number.toFixed(2));
```

**Generate random integers**

```typescript
function randomInteger(min: number, max: number): number {
    return Math.floor(
        Math.random() * (max - min + 1)
    ) + min;
}

console.log(randomInteger(1, 100));
```

**Calculate percentage**

```typescript
function calculatePercentage(
    value: number,
    total: number
): number {
    if (total === 0) {
        throw new RangeError("Total cannot be zero");
    }

    return (value / total) * 100;
}

console.log(calculatePercentage(25, 200));
```

**Format currency**

```typescript
const amount = 12500.5;

const formatted = new Intl.NumberFormat("en-BD", {
    style: "currency",
    currency: "BDT"
}).format(amount);

console.log(formatted);
```

**Format numbers with locale settings**

```typescript
const number = 1234567.89;

console.log(
    new Intl.NumberFormat("en-US").format(number)
);

console.log(
    new Intl.NumberFormat("en-BD").format(number)
);
```

# 🗁 Array Operations

**Declare arrays**

```typescript
const numbers: number[] = [10, 20, 30, 40];

const names: Array<string> = [
    "Muhammad",
    "Ali",
    "Hasan"
];
```

**Access array elements**

```typescript
console.log(numbers[0]);
console.log(numbers[numbers.length - 1]);
```

**Add elements**

```typescript
numbers.push(50);
numbers.unshift(5);
```

**Remove elements**

```typescript
numbers.pop();
numbers.shift();
```

**Find an element**

```typescript
const found = numbers.find((number) => number > 20);

console.log(found);
```

**Check whether an element exists**

```typescript
const exists = numbers.includes(30);

console.log(exists);
```

**Filter elements**

```typescript
const evenNumbers = numbers.filter(
    (number) => number % 2 === 0
);
```

**Transform elements**

```typescript
const doubled = numbers.map(
    (number) => number * 2
);
```

**Calculate the sum**

```typescript
const total = numbers.reduce(
    (sum, number) => sum + number,
    0
);
```

**Calculate the average**

```typescript
function calculateAverage(values: number[]): number {
    if (values.length === 0) {
        return 0;
    }

    const total = values.reduce(
        (sum, value) => sum + value,
        0
    );

    return total / values.length;
}
```

**Sort numbers**

```typescript
const values = [40, 10, 100, 25, 5];

const ascending = [...values].sort(
    (a, b) => a - b
);

const descending = [...values].sort(
    (a, b) => b - a
);
```

**Remove duplicate values**

```typescript
const values = [1, 2, 2, 3, 3, 4];

const uniqueValues = [...new Set(values)];

console.log(uniqueValues);
```

**Flatten nested arrays**

```typescript
const nested: number[][] = [
    [1, 2],
    [3, 4],
    [5, 6]
];

const flattened = nested.flat();

console.log(flattened);
```

**Check every element**

```typescript
const allPositive = numbers.every(
    (number) => number > 0
);
```

**Check whether any element matches**

```typescript
const hasLargeNumber = numbers.some(
    (number) => number > 100
);
```

**Create an array with a fixed number of elements**

```typescript
const items = Array.from(
    { length: 5 },
    (_, index) => index + 1
);

console.log(items);
```

**Use readonly arrays**

```typescript
const roles: readonly string[] = [
    "admin",
    "editor",
    "viewer"
];

// Compile-time error:
// roles.push("guest");
```

Readonly arrays prevent mutation through that reference during type checking.

# 🗁 Object Operations

**Declare an object**

```typescript
interface User {
    id: number;
    name: string;
    email: string;
}

const user: User = {
    id: 1,
    name: "Muhammad",
    email: "muhammad@example.com"
};
```

**Access object properties**

```typescript
console.log(user.name);
console.log(user["email"]);
```

**Update object properties**

```typescript
user.name = "Muhammad Iqbal";
```

**Add optional properties**

```typescript
interface Profile {
    name: string;
    age?: number;
}

const profile: Profile = {
    name: "Muhammad"
};

profile.age = 28;
```

**Check whether a property exists**

```typescript
if ("email" in user) {
    console.log(user.email);
}
```

**Get object keys**

```typescript
const keys = Object.keys(user);

console.log(keys);
```

**Get object values**

```typescript
const values = Object.values(user);

console.log(values);
```

**Get object entries**

```typescript
const entries = Object.entries(user);

console.log(entries);
```

**Convert entries back to an object**

```typescript
const object = Object.fromEntries(entries);

console.log(object);
```

**Merge objects**

```typescript
const personalInfo = {
    name: "Muhammad",
    age: 28
};

const contactInfo = {
    email: "muhammad@example.com",
    phone: "0123456789"
};

const combined = {
    ...personalInfo,
    ...contactInfo
};
```

When properties have the same name, properties from later objects overwrite earlier ones.

**Clone an object**

```typescript
const original = {
    name: "Muhammad",
    address: {
        city: "Gazipur"
    }
};

const cloned = {
    ...original
};
```

Object spread creates a shallow copy. Nested objects remain shared references.

**Create a deep copy**

```typescript
const deepCloned = structuredClone(original);
```

`structuredClone()` supports many structured data types, but not every JavaScript value. It also does not preserve functions or arbitrary prototype behavior.

# 🗁 Object Destructuring

**Extract properties**

```typescript
const { name, email } = user;

console.log(name);
console.log(email);
```

**Rename extracted properties**

```typescript
const {
    name: userName,
    email: userEmail
} = user;
```

**Set default values**

```typescript
interface Settings {
    theme?: string;
    language?: string;
}

const settings: Settings = {};

const {
    theme = "light",
    language = "en"
} = settings;
```

**Nested destructuring**

```typescript
const employee = {
    name: "Muhammad",
    department: {
        name: "IT",
        location: "Dhaka"
    }
};

const {
    department: {
        name: departmentName
    }
} = employee;
```

# 🗁 Spread and Rest Operators

**Spread an array**

```typescript
const first = [1, 2, 3];
const second = [4, 5, 6];

const combined = [...first, ...second];
```

**Spread an object**

```typescript
const updatedUser = {
    ...user,
    name: "Updated Name"
};
```

**Rest parameters**

```typescript
function sum(...numbers: number[]): number {
    return numbers.reduce(
        (total, number) => total + number,
        0
    );
}

console.log(sum(10, 20, 30));
```

**Rest destructuring**

```typescript
const [firstValue, ...remainingValues] = [
    10,
    20,
    30,
    40
];

console.log(firstValue);
console.log(remainingValues);
```

# 🗁 Type-safe Function Utilities

**Create a reusable function**

```typescript
function greet(name: string): string {
    return `Hello, ${name}!`;
}
```

**Use optional parameters**

```typescript
function createMessage(
    name: string,
    prefix?: string
): string {
    return `${prefix ?? "Hello"}, ${name}`;
}
```

**Use default parameters**

```typescript
function calculatePrice(
    price: number,
    taxRate: number = 0.05
): number {
    return price + price * taxRate;
}
```

**Use generic functions**

```typescript
function identity<T>(value: T): T {
    return value;
}

const name = identity("Muhammad");
const age = identity(28);
```

**Create a typed callback**

```typescript
type Callback<T> = (value: T) => void;

function processValue<T>(
    value: T,
    callback: Callback<T>
): void {
    callback(value);
}

processValue("TypeScript", (value) => {
    console.log(value.toUpperCase());
});
```

**Create a function with multiple return types**

```typescript
function parseValue(
    value: string
): number | null {
    const result = Number(value);

    return Number.isFinite(result)
        ? result
        : null;
}
```

# 🗁 Type-safe Array Transformation

**Transform objects**

```typescript
interface Product {
    id: number;
    name: string;
    price: number;
}

const products: Product[] = [
    { id: 1, name: "Keyboard", price: 1200 },
    { id: 2, name: "Mouse", price: 600 },
    { id: 3, name: "Monitor", price: 15000 }
];

const productNames = products.map(
    (product) => product.name
);
```

**Filter products by price**

```typescript
const affordableProducts = products.filter(
    (product) => product.price < 2000
);
```

**Calculate total product value**

```typescript
const totalValue = products.reduce(
    (total, product) => total + product.price,
    0
);
```

**Find the most expensive product**

```typescript
const mostExpensive = products.reduce<Product | null>(
    (highest, product) => {
        if (highest === null || product.price > highest.price) {
            return product;
        }

        return highest;
    },
    null
);
```

**Group objects by a property**

```typescript
interface Employee {
    name: string;
    department: string;
}

const employees: Employee[] = [
    { name: "Ali", department: "IT" },
    { name: "Hasan", department: "HR" },
    { name: "Sara", department: "IT" }
];

const grouped = Object.groupBy(
    employees,
    (employee) => employee.department
);

console.log(grouped);
```

`Object.groupBy()` requires a runtime that supports it and an appropriate TypeScript library definition. Its result contains optional groups because a particular key may not exist.

# 🗁 Working with Dates

**Create a date**

```typescript
const currentDate = new Date();

const specificDate = new Date("2026-12-05");
```

**Get date components**

```typescript
const date = new Date();

const year = date.getFullYear();
const month = date.getMonth() + 1;
const day = date.getDate();

console.log(year, month, day);
```

JavaScript months returned by `getMonth()` start at zero, so adding one produces the conventional month number.

**Get time components**

```typescript
const hours = date.getHours();
const minutes = date.getMinutes();
const seconds = date.getSeconds();
```

**Format a date**

```typescript
const formattedDate = new Intl.DateTimeFormat(
    "en-BD",
    {
        year: "numeric",
        month: "long",
        day: "numeric"
    }
).format(date);

console.log(formattedDate);
```

**Format date and time**

```typescript
const formattedDateTime = new Intl.DateTimeFormat(
    "en-BD",
    {
        dateStyle: "medium",
        timeStyle: "short"
    }
).format(date);
```

**Convert a date to ISO format**

```typescript
const isoDate = date.toISOString();

console.log(isoDate);
```

**Compare dates**

```typescript
const firstDate = new Date("2026-01-01");
const secondDate = new Date("2026-12-31");

if (firstDate < secondDate) {
    console.log("First date is earlier");
}
```

**Calculate the difference between dates**

```typescript
function differenceInDays(
    start: Date,
    end: Date
): number {
    const difference = end.getTime() - start.getTime();

    return Math.floor(
        difference / (1000 * 60 * 60 * 24)
    );
}
```

This calculates elapsed 24-hour periods. Calendar-day differences can require timezone-aware handling.

# 🗁 JSON Operations

**Convert an object to JSON**

```typescript
const userData = {
    id: 1,
    name: "Muhammad"
};

const json = JSON.stringify(userData);

console.log(json);
```

**Format JSON with indentation**

```typescript
const formattedJson = JSON.stringify(
    userData,
    null,
    4
);

console.log(formattedJson);
```

**Parse JSON**

```typescript
const parsed = JSON.parse(json) as unknown;

console.log(parsed);
```

**Safely parse JSON**

```typescript
function safeJsonParse(
    value: string
): unknown {
    try {
        return JSON.parse(value) as unknown;
    } catch {
        return null;
    }
}
```

Returning `null` makes parsing failure indistinguishable from valid JSON containing `null`. When that distinction matters, return a discriminated result.

```typescript
type JsonParseResult =
    | {
        success: true;
        data: unknown;
    }
    | {
        success: false;
        error: string;
    };

function parseJson(
    value: string
): JsonParseResult {
    try {
        return {
            success: true,
            data: JSON.parse(value) as unknown
        };
    } catch (error) {
        return {
            success: false,
            error: error instanceof Error
                ? error.message
                : "Invalid JSON"
        };
    }
}
```

# 🗁 Working with Maps

A `Map` stores key-value pairs and supports keys of different types.

**Create a map**

```typescript
const users = new Map<number, string>();

users.set(1, "Muhammad");
users.set(2, "Ali");
```

**Read a value**

```typescript
console.log(users.get(1));
```

**Check whether a key exists**

```typescript
console.log(users.has(1));
```

**Delete an entry**

```typescript
users.delete(2);
```

**Iterate through a map**

```typescript
for (const [id, name] of users) {
    console.log(id, name);
}
```

**Get map size**

```typescript
console.log(users.size);
```

# 🗁 Working with Sets

A `Set` stores unique values.

**Create a set**

```typescript
const roles = new Set<string>([
    "admin",
    "editor",
    "viewer"
]);
```

**Add an element**

```typescript
roles.add("moderator");
```

**Check an element**

```typescript
console.log(roles.has("admin"));
```

**Remove an element**

```typescript
roles.delete("viewer");
```

**Convert a set to an array**

```typescript
const roleList = [...roles];
```

**Remove duplicate array values**

```typescript
const values = [1, 2, 2, 3, 4, 4];

const unique = [...new Set(values)];
```

# 🗁 Asynchronous Operations

**Create an async function**

```typescript
async function getMessage(): Promise<string> {
    return "Hello from TypeScript";
}
```

**Await a promise**

```typescript
const message = await getMessage();

console.log(message);
```

**Create a promise**

```typescript
function delay(
    milliseconds: number
): Promise<void> {
    return new Promise((resolve) => {
        setTimeout(resolve, milliseconds);
    });
}
```

**Wait before continuing**

```typescript
async function run(): Promise<void> {
    console.log("Started");

    await delay(1000);

    console.log("Finished");
}
```

**Execute asynchronous operations in parallel**

```typescript
async function loadData(): Promise<void> {
    const [users, products] = await Promise.all([
        getUsers(),
        getProducts()
    ]);

    console.log(users, products);
}
```

**Handle asynchronous errors**

```typescript
async function runTask(): Promise<void> {
    try {
        await performTask();
    } catch (error) {
        console.error(
            error instanceof Error
                ? error.message
                : "Unexpected failure"
        );
    }
}
```

# 🗁 Fetch API Requests

**Perform a GET request**

```typescript
async function getUsers(): Promise<unknown> {
    const response = await fetch("/api/users");

    if (!response.ok) {
        throw new Error(
            `Request failed: ${response.status}`
        );
    }

    return response.json();
}
```

**Perform a POST request**

```typescript
interface CreateUserInput {
    name: string;
    email: string;
}

async function createUser(
    input: CreateUserInput
): Promise<unknown> {
    const response = await fetch("/api/users", {
        method: "POST",
        headers: {
            "Content-Type": "application/json"
        },
        body: JSON.stringify(input)
    });

    if (!response.ok) {
        throw new Error(
            `Request failed: ${response.status}`
        );
    }

    return response.json();
}
```

**Perform a PUT request**

```typescript
async function updateUser(
    id: number,
    input: CreateUserInput
): Promise<unknown> {
    const response = await fetch(`/api/users/${id}`, {
        method: "PUT",
        headers: {
            "Content-Type": "application/json"
        },
        body: JSON.stringify(input)
    });

    if (!response.ok) {
        throw new Error(
            `Unable to update user: ${response.status}`
        );
    }

    return response.json();
}
```

**Perform a DELETE request**

```typescript
async function deleteUser(id: number): Promise<void> {
    const response = await fetch(`/api/users/${id}`, {
        method: "DELETE"
    });

    if (!response.ok) {
        throw new Error(
            `Unable to delete user: ${response.status}`
        );
    }
}
```

**Set request headers**

```typescript
const response = await fetch("/api/profile", {
    headers: {
        Accept: "application/json",
        Authorization: `Bearer ${token}`
    }
});
```

Never hardcode real access tokens in source code. Obtain credentials through an appropriate authentication mechanism.

# 🗁 Type-safe API Response

Define a reusable API response structure.

```typescript
interface ApiResponse<T> {
    success: boolean;
    data: T;
    message?: string;
}
```

Use it with different data types.

```typescript
interface User {
    id: number;
    name: string;
}

type UserResponse = ApiResponse<User>;

type UserListResponse = ApiResponse<User[]>;
```

Example:

```typescript
const response: UserListResponse = {
    success: true,
    data: [
        {
            id: 1,
            name: "Muhammad"
        }
    ],
    message: "Users retrieved successfully"
};
```

A TypeScript interface describes the expected structure but does not validate server responses at runtime.

# 🗁 Working with URL and URLSearchParams

**Create a URL**

```typescript
const url = new URL(
    "https://example.com/users"
);
```

**Add query parameters**

```typescript
url.searchParams.set("page", "1");
url.searchParams.set("limit", "10");

console.log(url.toString());
```

**Read query parameters**

```typescript
const page = url.searchParams.get("page");
const limit = url.searchParams.get("limit");
```

**Delete query parameters**

```typescript
url.searchParams.delete("limit");
```

**Build query parameters from an object**

```typescript
const params = new URLSearchParams({
    page: "1",
    limit: "20",
    search: "typescript"
});

console.log(params.toString());
```

# 🗁 Working with Type Guards

**Check primitive types**

```typescript
function describe(value: string | number): string {
    if (typeof value === "string") {
        return value.toUpperCase();
    }

    return value.toFixed(2);
}
```

**Check arrays**

```typescript
function isStringArray(
    value: unknown
): value is string[] {
    return (
        Array.isArray(value) &&
        value.every(
            (item): item is string =>
                typeof item === "string"
        )
    );
}
```

**Check object structures**

```typescript
interface Product {
    id: number;
    name: string;
}

function isProduct(
    value: unknown
): value is Product {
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

**Use a discriminated union**

```typescript
type ResponseState<T> =
    | {
        status: "loading";
    }
    | {
        status: "success";
        data: T;
    }
    | {
        status: "error";
        message: string;
    };

function displayState(
    state: ResponseState<string>
): string {
    switch (state.status) {
        case "loading":
            return "Loading...";

        case "success":
            return state.data;

        case "error":
            return state.message;
    }
}
```

# 🗁 Utility Types in Practice

**Make all properties optional**

```typescript
interface User {
    id: number;
    name: string;
    email: string;
}

type UserUpdate = Partial<User>;
```

**Make all properties required**

```typescript
type RequiredUser = Required<{
    name?: string;
    email?: string;
}>;
```

**Select specific properties**

```typescript
type UserSummary = Pick<User, "id" | "name">;
```

**Exclude properties**

```typescript
type PublicUser = Omit<User, "email">;
```

**Create a record**

```typescript
type UserRoles = Record<
    string,
    "admin" | "editor" | "viewer"
>;

const roles: UserRoles = {
    muhammad: "admin",
    ali: "editor"
};
```

**Extract a function return type**

```typescript
function getUserData() {
    return {
        id: 1,
        name: "Muhammad"
    };
}

type UserData = ReturnType<typeof getUserData>;
```

**Extract array element types**

```typescript
const names = ["Muhammad", "Ali", "Hasan"];

type Name = typeof names[number];
```

**Extract object property types**

```typescript
type UserName = User["name"];
```

# 🗁 Type-safe Configuration

Configuration objects can use interfaces and readonly properties.

```typescript
interface AppConfig {
    readonly appName: string;
    readonly version: string;
    readonly debug: boolean;
    readonly apiUrl: string;
}

const config: AppConfig = {
    appName: "Hands-on-Notes",
    version: "1.0.0",
    debug: false,
    apiUrl: "https://api.example.com"
};
```

For fixed configuration values, use `as const`.

```typescript
const appSettings = {
    environment: "production",
    debug: false,
    retryCount: 3
} as const;
```

Properties become readonly and literal types are preserved.

# 🗁 Environment Variables in Node.js

Node.js exposes environment variables through `process.env`.

```typescript
const port = process.env.PORT;
const databaseUrl = process.env.DATABASE_URL;
```

Environment variables are generally typed as possibly undefined strings.

Validate required values:

```typescript
function getRequiredEnv(
    name: string
): string {
    const value = process.env[name];

    if (!value) {
        throw new Error(
            `Missing environment variable: ${name}`
        );
    }

    return value;
}
```

Usage:

```typescript
const databaseUrl = getRequiredEnv("DATABASE_URL");
```

Parse numeric environment variables carefully:

```typescript
function getPort(): number {
    const value = process.env.PORT ?? "3000";
    const port = Number(value);

    if (
        !Number.isInteger(port) ||
        port < 1 ||
        port > 65535
    ) {
        throw new Error("Invalid PORT configuration");
    }

    return port;
}
```

Do not assume environment variables have the correct format merely because they exist.

# 🗁 Working with Modules

**Export a function**

```typescript
export function add(
    a: number,
    b: number
): number {
    return a + b;
}
```

**Import a function**

```typescript
import { add } from "./math.js";

console.log(add(10, 20));
```

**Export a type**

```typescript
export interface User {
    id: number;
    name: string;
}
```

**Import a type**

```typescript
import type { User } from "./types.js";
```

**Default export**

```typescript
export default function greet(
    name: string
): string {
    return `Hello, ${name}`;
}
```

**Default import**

```typescript
import greet from "./greet.js";
```

The correct import extension depends on the project's module system and compiler configuration. In Node.js projects using native ECMAScript modules with TypeScript's Node-aware module resolution, relative imports commonly use the emitted `.js` extension.

# 🗁 Type-safe Event Handling

DOM event handlers can use specific event types.

**Handle a button click**

```typescript
const button = document.querySelector<HTMLButtonElement>(
    "#submit"
);

button?.addEventListener("click", (event: MouseEvent) => {
    console.log("Button clicked");

    console.log(event.clientX);
});
```

**Handle input changes**

```typescript
const input = document.querySelector<HTMLInputElement>(
    "#username"
);

input?.addEventListener("input", (event: Event) => {
    const target = event.currentTarget;

    if (target instanceof HTMLInputElement) {
        console.log(target.value);
    }
});
```

**Handle form submission**

```typescript
const form = document.querySelector<HTMLFormElement>(
    "#user-form"
);

form?.addEventListener("submit", (event: SubmitEvent) => {
    event.preventDefault();

    const formData = new FormData(form);

    console.log(formData.get("name"));
});
```

# 🗁 Local Storage Operations

Browser storage stores strings, so objects must be serialized.

**Save data**

```typescript
interface User {
    id: number;
    name: string;
}

const user: User = {
    id: 1,
    name: "Muhammad"
};

localStorage.setItem(
    "user",
    JSON.stringify(user)
);
```

**Read data**

```typescript
const storedUser = localStorage.getItem("user");

if (storedUser !== null) {
    const parsed: unknown = JSON.parse(storedUser);

    console.log(parsed);
}
```

**Remove data**

```typescript
localStorage.removeItem("user");
```

**Clear all local storage**

```typescript
localStorage.clear();
```

Validate stored data before treating it as a specific application type. Browser storage can contain outdated, malformed, or manually modified values.

# 🗁 Reusable Utility Functions

**Generate a unique identifier**

```typescript
const id = crypto.randomUUID();

console.log(id);
```

`crypto.randomUUID()` is available in supported secure contexts and modern runtimes.

**Capitalize the first character**

```typescript
function capitalize(value: string): string {
    if (value.length === 0) {
        return value;
    }

    return value.charAt(0).toUpperCase() +
        value.slice(1);
}
```

**Convert a string to kebab-case**

```typescript
function toKebabCase(value: string): string {
    return value
        .trim()
        .replace(/([a-z0-9])([A-Z])/g, "$1-$2")
        .replace(/[\s_]+/g, "-")
        .toLowerCase();
}

console.log(toKebabCase("TypeScript Common Tasks"));
```

**Convert a string to camelCase**

```typescript
function toCamelCase(value: string): string {
    return value
        .replace(/[-_\s]+(.)?/g, (_, character: string | undefined) =>
            character ? character.toUpperCase() : ""
        )
        .replace(/^[A-Z]/, (character) =>
            character.toLowerCase()
        );
}
```

**Clamp a number**

```typescript
function clamp(
    value: number,
    min: number,
    max: number
): number {
    if (min > max) {
        throw new RangeError(
            "Minimum cannot exceed maximum"
        );
    }

    return Math.min(Math.max(value, min), max);
}

console.log(clamp(150, 0, 100));
```

**Chunk an array**

```typescript
function chunkArray<T>(
    values: T[],
    size: number
): T[][] {
    if (!Number.isInteger(size) || size <= 0) {
        throw new RangeError(
            "Chunk size must be a positive integer"
        );
    }

    const chunks: T[][] = [];

    for (let index = 0; index < values.length; index += size) {
        chunks.push(values.slice(index, index + size));
    }

    return chunks;
}

console.log(
    chunkArray([1, 2, 3, 4, 5, 6, 7], 3)
);
```

**Shuffle an array**

```typescript
function shuffleArray<T>(values: T[]): T[] {
    const result = [...values];

    for (let index = result.length - 1; index > 0; index--) {
        const randomIndex = Math.floor(
            Math.random() * (index + 1)
        );

        [result[index], result[randomIndex]] = [
            result[randomIndex],
            result[index]
        ];
    }

    return result;
}
```

This is the Fisher-Yates shuffle. For security-sensitive randomization, use a cryptographically secure random source instead of `Math.random()`.

**Remove falsy values with a type guard**

```typescript
function isDefined<T>(
    value: T | null | undefined
): value is T {
    return value !== null && value !== undefined;
}

const values = [1, null, 2, undefined, 3];

const filtered = values.filter(isDefined);
```

This removes only `null` and `undefined`, preserving valid values such as `0`, `false`, and empty strings.

# 🗁 Common Programming Patterns

**Pagination**

```typescript
function paginate<T>(
    items: T[],
    page: number,
    pageSize: number
): T[] {
    if (
        !Number.isInteger(page) ||
        !Number.isInteger(pageSize) ||
        page < 1 ||
        pageSize < 1
    ) {
        throw new RangeError(
            "Page and page size must be positive integers"
        );
    }

    const start = (page - 1) * pageSize;

    return items.slice(start, start + pageSize);
}

const pageData = paginate(products, 1, 10);
```

**Search an array of objects**

```typescript
function searchProducts(
    items: Product[],
    query: string
): Product[] {
    const normalizedQuery = query
        .trim()
        .toLowerCase();

    return items.filter((product) =>
        product.name
            .toLowerCase()
            .includes(normalizedQuery)
    );
}
```

**Sort objects by a property**

```typescript
function sortByPrice(
    items: Product[]
): Product[] {
    return [...items].sort(
        (a, b) => a.price - b.price
    );
}
```

**Calculate object totals**

```typescript
interface OrderItem {
    name: string;
    quantity: number;
    price: number;
}

function calculateOrderTotal(
    items: OrderItem[]
): number {
    return items.reduce(
        (total, item) =>
            total + item.quantity * item.price,
        0
    );
}
```

**Create a lookup dictionary**

```typescript
const productLookup = new Map(
    products.map((product) => [
        product.id,
        product
    ])
);

const selectedProduct = productLookup.get(2);
```

**Debounce a function**

```typescript
function debounce<T extends (...args: any[]) => void>(
    callback: T,
    delay: number
): (...args: Parameters<T>) => void {
    let timeoutId: ReturnType<typeof setTimeout>;

    return (...args: Parameters<T>): void => {
        clearTimeout(timeoutId);

        timeoutId = setTimeout(() => {
            callback(...args);
        }, delay);
    };
}

const search = debounce((query: string) => {
    console.log("Searching:", query);
}, 300);
```

The `any[]` constraint here is used to express a generic callable function. In stricter reusable libraries, the callback signature can be modeled with a `this` parameter and additional constraints when necessary.

**Throttle a function**

```typescript
function throttle<T extends (...args: any[]) => void>(
    callback: T,
    delay: number
): (...args: Parameters<T>) => void {
    let lastExecution = 0;

    return (...args: Parameters<T>): void => {
        const now = Date.now();

        if (now - lastExecution >= delay) {
            lastExecution = now;

            callback(...args);
        }
    };
}
```

Debouncing delays execution until activity stops. Throttling limits how frequently a function can execute.

# 🗁 Working with AbortController

`AbortController` allows supported asynchronous operations, including `fetch()`, to be cancelled.

```typescript
async function fetchUsers(): Promise<unknown> {
    const controller = new AbortController();

    const timeoutId = setTimeout(() => {
        controller.abort();
    }, 5000);

    try {
        const response = await fetch("/api/users", {
            signal: controller.signal
        });

        if (!response.ok) {
            throw new Error(
                `Request failed: ${response.status}`
            );
        }

        return await response.json();
    } finally {
        clearTimeout(timeoutId);
    }
}
```

Handle cancellation separately when required:

```typescript
try {
    await fetchUsers();
} catch (error) {
    if (
        error instanceof DOMException &&
        error.name === "AbortError"
    ) {
        console.log("Request was cancelled");
    } else {
        console.error(error);
    }
}
```

# 🗁 Working with Regular Expressions

**Validate an email-like string**

```typescript
function isValidEmail(value: string): boolean {
    return /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(value);
}
```

This is a basic format check, not complete email-address validation.

**Extract numbers from text**

```typescript
const text = "Order 123 costs 450 BDT";

const numbers = text.match(/\d+/g);

console.log(numbers);
```

**Replace multiple spaces**

```typescript
const normalized = "TypeScript    is   useful"
    .replace(/\s+/g, " ");
```

**Check a string pattern**

```typescript
const pattern = /^[A-Z]{2}\d{4}$/;

console.log(pattern.test("AB1234"));
```

# 🗁 Common Task Workflow

The following diagram shows a typical TypeScript data-processing workflow.

```mermaid
flowchart TD
    A[Receive Input] --> B[Validate Input]
    B --> C{Valid?}
    C -->|No| D[Return Validation Error]
    C -->|Yes| E[Transform Data]
    E --> F[Perform Operation]
    F --> G{Successful?}
    G -->|No| H[Handle or Propagate Error]
    G -->|Yes| I[Return Typed Result]
    I --> J[Display or Store Data]
```

A reliable workflow separates input validation, business logic, error handling, and output formatting.

# 🗁 Best Practices

* Use explicit types for public function parameters and return values.
* Prefer type inference for straightforward local variables.
* Use `unknown` instead of `any` when handling untrusted data.
* Validate external data at runtime.
* Prefer immutable transformations when practical.
* Use `readonly` for data that should not be modified.
* Use generics to create reusable functions and utilities.
* Handle empty arrays and invalid numeric inputs.
* Avoid mutating input arrays when returning transformed results.
* Use `Map` when keys are not limited to strings or when frequent lookup operations are required.
* Use `Set` when unique values are required.
* Use `Intl` APIs for locale-aware formatting.
* Use `Promise.all()` for independent asynchronous operations.
* Use `Promise.allSettled()` when every operation must be evaluated.
* Handle rejected promises explicitly.
* Check HTTP response status when using `fetch()`.
* Keep API response types separate from runtime validation.
* Use `AbortController` when operations need cancellation.
* Avoid exposing sensitive configuration values.
* Write reusable helpers for repeated application logic.
* Choose descriptive names for variables, functions, interfaces, and types.

# 🗁 Quick Reference

| Task | TypeScript or JavaScript API |
|---|---|
| String uppercase | `value.toUpperCase()` |
| String lowercase | `value.toLowerCase()` |
| Remove whitespace | `value.trim()` |
| Replace text | `value.replace()` |
| Split string | `value.split()` |
| Convert to number | `Number(value)` |
| Parse integer | `Number.parseInt()` |
| Parse decimal | `Number.parseFloat()` |
| Check NaN | `Number.isNaN()` |
| Format currency | `Intl.NumberFormat()` |
| Transform array | `array.map()` |
| Filter array | `array.filter()` |
| Find element | `array.find()` |
| Calculate total | `array.reduce()` |
| Sort array | `array.sort()` |
| Remove duplicates | `[...new Set(array)]` |
| Check array | `Array.isArray()` |
| Get object keys | `Object.keys()` |
| Get object values | `Object.values()` |
| Get object entries | `Object.entries()` |
| Merge objects | `{ ...objectA, ...objectB }` |
| Clone structured data | `structuredClone()` |
| Create map | `new Map()` |
| Create set | `new Set()` |
| Create date | `new Date()` |
| Format date | `Intl.DateTimeFormat()` |
| Convert to JSON | `JSON.stringify()` |
| Parse JSON | `JSON.parse()` |
| Create unique ID | `crypto.randomUUID()` |
| Create promise | `new Promise()` |
| Wait for promise | `await` |
| Run promises together | `Promise.all()` |
| Handle all settlements | `Promise.allSettled()` |
| Cancel supported operations | `AbortController` |
| Make HTTP request | `fetch()` |
| Store browser data | `localStorage.setItem()` |
| Read browser data | `localStorage.getItem()` |
| Extract type from function | `ReturnType<typeof fn>` |
| Extract array element type | `typeof array[number]` |
| Make properties optional | `Partial<T>` |
| Select object properties | `Pick<T, K>` |
| Exclude object properties | `Omit<T, K>` |
| Create key-value type | `Record<K, T>` |

# 🗁 Official Documentation

* [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/intro.html)
* [TypeScript: Everyday Types](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html)
* [TypeScript: Object Types](https://www.typescriptlang.org/docs/handbook/2/objects.html)
* [TypeScript: Functions](https://www.typescriptlang.org/docs/handbook/2/functions.html)
* [TypeScript: Generics](https://www.typescriptlang.org/docs/handbook/2/generics.html)
* [TypeScript: Utility Types](https://www.typescriptlang.org/docs/handbook/utility-types.html)
* [MDN: JavaScript Reference](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference)
* [MDN: Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)
* [MDN: Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)
* [MDN: Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)
* [MDN: Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API)
* [MDN: Intl](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl)
* [Node.js Documentation](https://nodejs.org/docs/latest/api/)

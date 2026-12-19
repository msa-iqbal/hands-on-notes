# TypeScript Arrays

Arrays are fundamental data structures in JavaScript and TypeScript. They store multiple values in an ordered collection and provide methods for adding, removing, searching, transforming, and processing elements.

TypeScript adds static type checking to arrays. It allows developers to specify the types of elements an array can contain, helping prevent invalid values and unsafe operations.

Arrays are commonly used for:

* Storing lists of users, products, and orders.
* Managing API response data.
* Processing collections of records.
* Representing application state.
* Implementing queues, stacks, and other data structures.
* Working with grouped and multidimensional data.

# 🗁 Array Type Basics

An array stores multiple values under a single variable.

JavaScript example:

```javascript
const languages = [
    "JavaScript",
    "TypeScript",
    "Python"
];
```

TypeScript can infer the array type automatically:

```typescript
const languages = [
    "JavaScript",
    "TypeScript",
    "Python"
];
```

TypeScript infers the type as `string[]`.

All elements must be compatible with the inferred element type.

```typescript
const numbers = [10, 20, 30];

numbers.push(40);

// Type error
// numbers.push("50");
```

# 🗁 Array Type Annotations

TypeScript supports two common syntaxes for declaring array types.

**Array type syntax**

```typescript
let numbers: number[] = [10, 20, 30];

let names: string[] = [
    "Muhammad",
    "Ali",
    "Hasan"
];

let flags: boolean[] = [
    true,
    false,
    true
];
```

**Generic array syntax**

```typescript
let numbers: Array<number> = [10, 20, 30];

let names: Array<string> = [
    "Muhammad",
    "Ali"
];
```

Both syntaxes represent the same array types.

For simple types, `number[]` and `string[]` are generally easier to read. The generic syntax is particularly useful when working with complex types.

# 🗁 Primitive Type Arrays

Arrays can contain primitive values.

**String array**

```typescript
const skills: string[] = [
    "HTML",
    "CSS",
    "JavaScript",
    "TypeScript"
];
```

**Number array**

```typescript
const prices: number[] = [
    100,
    250,
    500,
    1000
];
```

**Boolean array**

```typescript
const permissions: boolean[] = [
    true,
    false,
    true
];
```

**BigInt array**

```typescript
const largeNumbers: bigint[] = [
    100n,
    200n,
    300n
];
```

Each array has a consistent element type.

# 🗁 Union Type Arrays

A union type allows an array to contain values from multiple types.

```typescript
let values: (string | number)[] = [
    "Muhammad",
    101,
    "TypeScript",
    500
];
```

The parentheses are important.

```typescript
let values: (string | number)[];
```

This means an array whose elements can individually be strings or numbers.

Without parentheses:

```typescript
let values: string | number[];
```

This means either a string or an array of numbers, not an array containing both types.

A union array can also contain several primitive types:

```typescript
let data: (string | number | boolean)[] = [
    "Hello",
    100,
    true
];
```

Use union arrays when different element types are genuinely valid.

# 🗁 Arrays of Objects

Arrays commonly store structured objects.

```typescript
interface User {
    id: number;
    name: string;
    email: string;
}

const users: User[] = [
    {
        id: 1,
        name: "Muhammad",
        email: "muhammad@example.com"
    },
    {
        id: 2,
        name: "Ali",
        email: "ali@example.com"
    },
    {
        id: 3,
        name: "Hasan",
        email: "hasan@example.com"
    }
];
```

Access object properties through array elements:

```typescript
console.log(users[0].name);
console.log(users[1].email);
```

The array type ensures that every element follows the `User` structure.

# 🗁 Empty Arrays

An empty array can be declared with an explicit element type.

```typescript
const users: string[] = [];
const numbers: number[] = [];
const products: Product[] = [];
```

Without an explicit type, TypeScript may infer an empty array in a way that is less useful for the intended operation, depending on the compiler configuration and context.

Prefer explicit annotations when initializing an empty collection.

```typescript
interface Product {
    id: number;
    name: string;
}

const products: Product[] = [];

products.push({
    id: 1,
    name: "Keyboard"
});
```

# 🗁 Array Indexing

Array elements are accessed using zero-based indexes.

```typescript
const languages: string[] = [
    "JavaScript",
    "TypeScript",
    "Python"
];

console.log(languages[0]); // JavaScript
console.log(languages[1]); // TypeScript
console.log(languages[2]); // Python
```

The first element has index `0`.

The last element can be accessed using:

```typescript
const lastLanguage = languages[languages.length - 1];
```

An index outside the valid range returns `undefined` at runtime.

```typescript
const language = languages[10];
```

With `noUncheckedIndexedAccess` enabled, TypeScript also includes `undefined` in the type of indexed access where an element may not exist.

# 🗁 Updating Array Elements

Array elements can be updated through their indexes.

```typescript
const languages: string[] = [
    "JavaScript",
    "Python"
];

languages[1] = "TypeScript";

console.log(languages);
```

The resulting array contains:

```typescript
[
    "JavaScript",
    "TypeScript"
]
```

The assigned value must match the array's element type.

```typescript
const numbers: number[] = [10, 20, 30];

numbers[0] = 100;

// Type error
// numbers[1] = "Twenty";
```

# 🗁 Array Length

The `length` property returns the number of elements in an array.

```typescript
const languages: string[] = [
    "JavaScript",
    "TypeScript",
    "Python"
];

console.log(languages.length); // 3
```

The length can be used to iterate over an array.

```typescript
for (let index = 0; index < languages.length; index++) {
    console.log(languages[index]);
}
```

Setting `length` can truncate or expand an array.

```typescript
const numbers = [10, 20, 30, 40];

numbers.length = 2;

console.log(numbers); // [10, 20]
```

Increasing the length creates empty slots.

```typescript
const values = [10, 20];

values.length = 5;

console.log(values.length); // 5
```

Avoid modifying `length` unless resizing the array is intentional.

# 🗁 Adding Array Elements

The `push()` method adds one or more elements to the end of an array.

```typescript
const languages: string[] = [
    "JavaScript",
    "TypeScript"
];

languages.push("Python");

console.log(languages);
```

Add multiple elements:

```typescript
languages.push("PHP", "Go");
```

The method returns the new array length.

```typescript
const numbers = [10, 20];

const newLength = numbers.push(30, 40);

console.log(newLength); // 4
```

The `unshift()` method adds elements to the beginning.

```typescript
const numbers = [20, 30];

numbers.unshift(10);

console.log(numbers); // [10, 20, 30]
```

# 🗁 Removing Array Elements

The `pop()` method removes the last element and returns it.

```typescript
const languages = [
    "JavaScript",
    "TypeScript",
    "Python"
];

const removed = languages.pop();

console.log(removed); // Python
console.log(languages);
```

The `shift()` method removes the first element.

```typescript
const numbers = [10, 20, 30];

const removed = numbers.shift();

console.log(removed); // 10
console.log(numbers); // [20, 30]
```

Both methods modify the original array.

For an empty array, `pop()` and `shift()` return `undefined`.

# 🗁 Splice Method

The `splice()` method modifies an array by removing, replacing, or inserting elements at a specified position.

Syntax:

```typescript
array.splice(start, deleteCount, item1, item2, ...);
```

**Remove elements**

```typescript
const numbers = [10, 20, 30, 40, 50];

numbers.splice(1, 2);

console.log(numbers); // [10, 40, 50]
```

Starting at index `1`, two elements are removed.

**Insert elements**

```typescript
const numbers = [10, 30, 40];

numbers.splice(1, 0, 20);

console.log(numbers); // [10, 20, 30, 40]
```

**Replace elements**

```typescript
const languages = [
    "JavaScript",
    "Python",
    "PHP"
];

languages.splice(1, 1, "TypeScript");

console.log(languages);
```

The original array is modified. Use `toSpliced()` when an immutable alternative is preferred.

# 🗁 Slice Method

The `slice()` method returns a shallow copy of a portion of an array without modifying the original.

Syntax:

```typescript
array.slice(start, end);
```

The ending index is excluded.

```typescript
const numbers = [10, 20, 30, 40, 50];

const selected = numbers.slice(1, 4);

console.log(selected); // [20, 30, 40]
console.log(numbers);  // [10, 20, 30, 40, 50]
```

Copy an entire array:

```typescript
const copy = numbers.slice();
```

Use negative indexes to count from the end:

```typescript
const lastTwo = numbers.slice(-2);

console.log(lastTwo); // [40, 50]
```

# 🗁 Concat Method

The `concat()` method combines arrays and returns a new array.

```typescript
const frontend = [
    "HTML",
    "CSS",
    "JavaScript"
];

const backend = [
    "Node.js",
    "PHP"
];

const skills = frontend.concat(backend);

console.log(skills);
```

The original arrays remain unchanged.

The spread operator provides another common way to combine arrays:

```typescript
const skills = [
    ...frontend,
    ...backend
];
```

# 🗁 Spread Syntax with Arrays

The spread operator expands an iterable into individual elements.

**Copy an array**

```typescript
const original = [10, 20, 30];

const copy = [...original];
```

**Combine arrays**

```typescript
const first = [10, 20];
const second = [30, 40];

const combined = [
    ...first,
    ...second
];
```

**Add elements while copying**

```typescript
const numbers = [20, 30];

const updated = [
    10,
    ...numbers,
    40
];
```

Spread syntax creates a shallow copy. Nested objects remain shared references.

# 🗁 Array Destructuring

Array destructuring extracts elements into variables.

```typescript
const languages = [
    "JavaScript",
    "TypeScript",
    "Python"
];

const [first, second, third] = languages;

console.log(first);
console.log(second);
console.log(third);
```

Skip elements:

```typescript
const [first, , third] = languages;
```

Use default values:

```typescript
const [frontend = "HTML", backend = "Node.js"] = [
    "JavaScript"
];
```

Swap variables:

```typescript
let first = "JavaScript";
let second = "TypeScript";

[first, second] = [second, first];
```

Destructuring is useful when extracting values from known array positions.

# 🗁 for Loop with Arrays

A traditional `for` loop provides access to the index and element.

```typescript
const languages: string[] = [
    "JavaScript",
    "TypeScript",
    "Python"
];

for (let index = 0; index < languages.length; index++) {
    console.log(languages[index]);
}
```

Use this approach when the index is required or when iteration needs custom control.

# 🗁 for...of Loop

The `for...of` loop iterates over array values.

```typescript
const languages = [
    "JavaScript",
    "TypeScript",
    "Python"
];

for (const language of languages) {
    console.log(language);
}
```

It provides direct access to each element without manually managing an index.

# 🗁 forEach Method

The `forEach()` method executes a callback for each array element.

```typescript
const numbers = [10, 20, 30];

numbers.forEach((number) => {
    console.log(number);
});
```

The callback can receive the element, index, and original array.

```typescript
numbers.forEach((number, index, array) => {
    console.log({
        number,
        index,
        totalElements: array.length
    });
});
```

`forEach()` returns `undefined` and does not create a transformed array.

It is not suitable when an operation needs to stop early using `break` or return a value from the iteration.

# 🗁 map Method

The `map()` method transforms every array element and returns a new array.

```typescript
const numbers = [1, 2, 3, 4];

const doubled = numbers.map((number) => number * 2);

console.log(doubled); // [2, 4, 6, 8]
```

The original array remains unchanged.

Transform objects:

```typescript
interface User {
    id: number;
    name: string;
}

const users: User[] = [
    { id: 1, name: "Muhammad" },
    { id: 2, name: "Ali" }
];

const names = users.map((user) => user.name);

console.log(names); // ["Muhammad", "Ali"]
```

Create new objects:

```typescript
const userSummaries = users.map((user) => ({
    userId: user.id,
    displayName: user.name
}));
```

Use `map()` when each input element should produce a corresponding output element.

# 🗁 filter Method

The `filter()` method returns a new array containing elements that satisfy a condition.

```typescript
const numbers = [10, 15, 20, 25, 30];

const evenNumbers = numbers.filter(
    (number) => number % 2 === 0
);

console.log(evenNumbers); // [10, 20, 30]
```

Filter objects:

```typescript
interface User {
    id: number;
    name: string;
    active: boolean;
}

const users: User[] = [
    { id: 1, name: "Muhammad", active: true },
    { id: 2, name: "Ali", active: false },
    { id: 3, name: "Hasan", active: true }
];

const activeUsers = users.filter(
    (user) => user.active
);
```

The original array is not modified.

# 🗁 reduce Method

The `reduce()` method processes an array and accumulates its elements into a single result.

Syntax:

```typescript
array.reduce((accumulator, currentValue) => {
    return updatedAccumulator;
}, initialValue);
```

**Calculate a sum**

```typescript
const numbers = [10, 20, 30, 40];

const total = numbers.reduce(
    (sum, number) => sum + number,
    0
);

console.log(total); // 100
```

**Calculate a product**

```typescript
const numbers = [2, 3, 4];

const product = numbers.reduce(
    (result, number) => result * number,
    1
);
```

**Count occurrences**

```typescript
const fruits = [
    "apple",
    "banana",
    "apple",
    "orange",
    "banana",
    "apple"
];

const counts = fruits.reduce<Record<string, number>>(
    (result, fruit) => {
        result[fruit] = (result[fruit] ?? 0) + 1;
        return result;
    },
    {}
);

console.log(counts);
```

The initial value is important because it defines the starting accumulator and helps determine the result type.

# 🗁 find Method

The `find()` method returns the first element that satisfies a condition.

```typescript
const numbers = [10, 20, 30, 40];

const result = numbers.find(
    (number) => number > 20
);

console.log(result); // 30
```

If no element matches, it returns `undefined`.

For objects:

```typescript
interface User {
    id: number;
    name: string;
}

const users: User[] = [
    { id: 1, name: "Muhammad" },
    { id: 2, name: "Ali" }
];

const user = users.find(
    (item) => item.id === 2
);
```

The result has the type `User | undefined`.

# 🗁 findIndex Method

The `findIndex()` method returns the index of the first matching element.

```typescript
const numbers = [10, 20, 30, 40];

const index = numbers.findIndex(
    (number) => number === 30
);

console.log(index); // 2
```

It returns `-1` when no matching element exists.

# 🗁 some Method

The `some()` method checks whether at least one element satisfies a condition.

```typescript
const numbers = [10, 20, 30, 40];

const hasLargeNumber = numbers.some(
    (number) => number > 30
);

console.log(hasLargeNumber); // true
```

It returns a boolean.

# 🗁 every Method

The `every()` method checks whether all elements satisfy a condition.

```typescript
const numbers = [10, 20, 30];

const allPositive = numbers.every(
    (number) => number > 0
);

console.log(allPositive); // true
```

If any element fails the condition, the result is `false`.

An empty array returns `true` because there is no element that violates the condition.

# 🗁 includes Method

The `includes()` method checks whether an array contains a particular value.

```typescript
const languages = [
    "JavaScript",
    "TypeScript",
    "Python"
];

console.log(languages.includes("TypeScript")); // true
console.log(languages.includes("Java"));       // false
```

It uses SameValueZero comparison semantics, which means it can also find `NaN`.

```typescript
const values = [10, NaN, 30];

console.log(values.includes(NaN)); // true
```

For object values, `includes()` compares references rather than deeply comparing object properties.

# 🗁 indexOf and lastIndexOf Methods

The `indexOf()` method returns the first index of a matching value.

```typescript
const numbers = [10, 20, 30, 20];

console.log(numbers.indexOf(20)); // 1
console.log(numbers.indexOf(50)); // -1
```

The `lastIndexOf()` method returns the last matching index.

```typescript
console.log(numbers.lastIndexOf(20)); // 3
```

Both methods return `-1` when the value is not found.

# 🗁 Sorting Arrays

The `sort()` method sorts array elements in place.

By default, it sorts elements as strings according to their UTF-16 code units.

```typescript
const names = [
    "Hasan",
    "Ali",
    "Muhammad"
];

names.sort();

console.log(names);
```

For numeric sorting, provide a comparison function.

**Ascending order**

```typescript
const numbers = [40, 10, 100, 20];

numbers.sort((a, b) => a - b);

console.log(numbers); // [10, 20, 40, 100]
```

**Descending order**

```typescript
numbers.sort((a, b) => b - a);
```

**Sorting objects**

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

products.sort((a, b) => a.price - b.price);
```

Use `toSorted()` when a new sorted array is preferred.

```typescript
const original = [40, 10, 100, 20];

const sorted = original.toSorted(
    (a, b) => a - b
);
```

# 🗁 Reversing Arrays

The `reverse()` method reverses an array in place.

```typescript
const numbers = [10, 20, 30, 40];

numbers.reverse();

console.log(numbers); // [40, 30, 20, 10]
```

Use `toReversed()` to create a reversed copy without modifying the original.

```typescript
const original = [10, 20, 30];

const reversed = original.toReversed();

console.log(original);  // [10, 20, 30]
console.log(reversed); // [30, 20, 10]
```

# 🗁 Flat Method

The `flat()` method creates a new array with nested arrays flattened to a specified depth.

```typescript
const numbers = [
    1,
    [2, 3],
    [4, 5]
];

const flattened = numbers.flat();

console.log(flattened); // [1, 2, 3, 4, 5]
```

Flatten multiple levels:

```typescript
const values = [
    1,
    [2, [3, [4]]]
];

const result = values.flat(2);

console.log(result); // [1, 2, 3, [4]]
```

Flatten all nested levels:

```typescript
const result = values.flat(Infinity);
```

The original array is not modified.

# 🗁 flatMap Method

The `flatMap()` method maps each element and flattens the result by one level.

```typescript
const numbers = [1, 2, 3];

const result = numbers.flatMap(
    (number) => [number, number * 2]
);

console.log(result); // [1, 2, 2, 4, 3, 6]
```

It is useful when one input element can produce zero or more output elements.

```typescript
const sentences = [
    "TypeScript is useful",
    "JavaScript is popular"
];

const words = sentences.flatMap(
    (sentence) => sentence.split(" ")
);
```

# 🗁 join Method

The `join()` method combines array elements into a string.

```typescript
const languages = [
    "JavaScript",
    "TypeScript",
    "Python"
];

const result = languages.join(", ");

console.log(result);
// JavaScript, TypeScript, Python
```

Without an argument, the default separator is a comma.

```typescript
const numbers = [10, 20, 30];

console.log(numbers.join());    // 10,20,30
console.log(numbers.join("-")); // 10-20-30
console.log(numbers.join(""));  // 102030
```

# 🗁 toString Method

The `toString()` method converts an array into a comma-separated string.

```typescript
const languages = [
    "JavaScript",
    "TypeScript",
    "Python"
];

console.log(languages.toString());
```

For custom separators, use `join()`.

# 🗁 Array.isArray

The `Array.isArray()` method checks whether a value is an array.

```typescript
const values: unknown = [10, 20, 30];

if (Array.isArray(values)) {
    console.log(values.length);
}
```

It returns `true` for arrays and `false` for non-array values.

```typescript
console.log(Array.isArray([]));        // true
console.log(Array.isArray({}));        // false
console.log(Array.isArray("hello"));   // false
```

This method is especially useful when validating unknown runtime data.

# 🗁 Array.from

`Array.from()` creates a new array from an iterable or array-like value.

```typescript
const text = "TypeScript";

const characters = Array.from(text);

console.log(characters);
```

Convert a `Set` into an array:

```typescript
const uniqueValues = new Set([10, 20, 20, 30]);

const numbers = Array.from(uniqueValues);

console.log(numbers); // [10, 20, 30]
```

Create an array with a mapping function:

```typescript
const squares = Array.from(
    { length: 5 },
    (_, index) => index * index
);

console.log(squares); // [0, 1, 4, 9, 16]
```

# 🗁 Array.of

`Array.of()` creates an array from its arguments.

```typescript
const numbers = Array.of(10, 20, 30);

console.log(numbers); // [10, 20, 30]
```

This differs from the `Array()` constructor when a single numeric argument is supplied.

```typescript
const first = Array(5);
const second = Array.of(5);

console.log(first.length);  // 5
console.log(second.length); // 1
```

`Array(5)` creates an array with five empty slots, while `Array.of(5)` creates an array containing the value `5`.

# 🗁 Array Fill

The `fill()` method replaces array elements with a specified value.

```typescript
const numbers = [1, 2, 3, 4, 5];

numbers.fill(0);

console.log(numbers); // [0, 0, 0, 0, 0]
```

Specify a start and end index:

```typescript
const numbers = [1, 2, 3, 4, 5];

numbers.fill(0, 1, 4);

console.log(numbers); // [1, 0, 0, 0, 5]
```

The end index is excluded, and the original array is modified.

Be careful when filling arrays with objects because every position receives the same object reference.

```typescript
const shared = { active: true };

const users = Array(3).fill(shared);

users[0].active = false;

// All elements refer to the same object.
console.log(users[1].active); // false
```

Create separate objects with `Array.from()` when independent references are required.

# 🗁 Array Copying and Immutability

Several array methods modify the original array:

* `push()`
* `pop()`
* `shift()`
* `unshift()`
* `splice()`
* `sort()`
* `reverse()`
* `fill()`

Other methods return new arrays:

* `map()`
* `filter()`
* `slice()`
* `concat()`
* `flat()`
* `flatMap()`
* `toSorted()`
* `toReversed()`
* `toSpliced()`

Use immutable operations when working with state management or when the original collection must remain unchanged.

Example:

```typescript
const numbers = [10, 20, 30];

// Mutable operation
numbers.push(40);

// Immutable update
const updated = [
    ...numbers,
    50
];
```

# 🗁 Readonly Arrays

The `readonly` array type prevents modification through the declared reference.

```typescript
const numbers: readonly number[] = [
    10,
    20,
    30
];
```

Reading elements is allowed:

```typescript
console.log(numbers[0]);
console.log(numbers.length);
```

Mutation is rejected:

```typescript
// Type errors
// numbers.push(40);
// numbers.pop();
// numbers[0] = 100;
```

Readonly arrays are useful for function parameters that should not be modified.

```typescript
function calculateTotal(
    prices: readonly number[]
): number {
    return prices.reduce(
        (total, price) => total + price,
        0
    );
}
```

The function can accept both mutable and readonly arrays.

# 🗁 ReadonlyArray Generic Type

TypeScript also provides the `ReadonlyArray<T>` generic type.

```typescript
const names: ReadonlyArray<string> = [
    "Muhammad",
    "Ali",
    "Hasan"
];
```

It is equivalent to:

```typescript
const names: readonly string[] = [
    "Muhammad",
    "Ali",
    "Hasan"
];
```

Both forms prevent modification through the readonly reference.

# 🗁 Readonly Tuples

A tuple represents an array with a fixed sequence of element types.

```typescript
type UserRecord = [
    number,
    string,
    boolean
];

const user: UserRecord = [
    101,
    "Muhammad",
    true
];
```

A readonly tuple prevents modification.

```typescript
type Coordinates = readonly [
    number,
    number
];

const position: Coordinates = [
    23.8103,
    90.4125
];
```

This is useful for coordinates, fixed configuration values, and structured return values.

# 🗁 Tuple Arrays

An array can contain multiple tuples.

```typescript
type ProductEntry = [
    id: number,
    name: string,
    price: number
];

const products: ProductEntry[] = [
    [1, "Keyboard", 1200],
    [2, "Mouse", 600],
    [3, "Monitor", 15000]
];
```

Access tuple values by their positions:

```typescript
console.log(products[0][1]); // Keyboard
console.log(products[1][2]); // 600
```

Tuple arrays are useful for compact records with a consistent structure, although named object properties are often easier to maintain.

# 🗁 Multidimensional Arrays

A multidimensional array contains other arrays as elements.

A two-dimensional number array:

```typescript
const matrix: number[][] = [
    [1, 2, 3],
    [4, 5, 6],
    [7, 8, 9]
];
```

Access nested values:

```typescript
console.log(matrix[0][0]); // 1
console.log(matrix[1][2]); // 6
```

A three-dimensional array:

```typescript
const cube: number[][][] = [
    [
        [1, 2],
        [3, 4]
    ],
    [
        [5, 6],
        [7, 8]
    ]
];
```

Nested arrays can represent matrices, grids, tables, and hierarchical collections.

# 🗁 Mixed Nested Arrays

Union types can describe nested arrays containing different valid element types.

```typescript
type Data = (string | number)[][];

const data: Data = [
    [1, 2, 3],
    ["HTML", "CSS"],
    [4, "TypeScript"]
];
```

Each inner array can contain strings or numbers.

For more complex structures, prefer explicit interfaces or tuple types.

# 🗁 Generic Array Functions

Generic functions can work with arrays of different element types.

```typescript
function getFirst<T>(items: T[]): T | undefined {
    return items[0];
}
```

Usage:

```typescript
const firstNumber = getFirst([10, 20, 30]);

const firstName = getFirst([
    "Muhammad",
    "Ali"
]);
```

TypeScript infers the generic type from the supplied array.

A readonly-compatible version:

```typescript
function getLast<T>(
    items: readonly T[]
): T | undefined {
    return items[items.length - 1];
}
```

Generic array functions are useful for reusable collection utilities.

# 🗁 Filtering with Type Predicates

A type predicate can narrow an array element type after filtering.

```typescript
const values: (string | number | null)[] = [
    "TypeScript",
    100,
    null,
    "JavaScript",
    200
];

const strings = values.filter(
    (value): value is string => typeof value === "string"
);
```

The resulting array has the type `string[]`.

Create a reusable type guard:

```typescript
function isString(value: unknown): value is string {
    return typeof value === "string";
}

const mixed: unknown[] = [
    "Hello",
    100,
    "TypeScript",
    true
];

const strings = mixed.filter(isString);
```

Type predicates are useful when filtering arrays containing union or unknown values.

# 🗁 Sorting Object Arrays by Multiple Properties

A comparison function can sort objects using multiple properties.

```typescript
interface Employee {
    id: number;
    name: string;
    department: string;
    salary: number;
}

const employees: Employee[] = [
    {
        id: 1,
        name: "Ali",
        department: "IT",
        salary: 50000
    },
    {
        id: 2,
        name: "Muhammad",
        department: "HR",
        salary: 60000
    },
    {
        id: 3,
        name: "Hasan",
        department: "IT",
        salary: 55000
    }
];
```

Sort by department, then salary:

```typescript
const sortedEmployees = employees.toSorted((a, b) => {
    const departmentComparison =
        a.department.localeCompare(b.department);

    if (departmentComparison !== 0) {
        return departmentComparison;
    }

    return a.salary - b.salary;
});
```

This pattern is useful for tables, reports, and administrative dashboards.

# 🗁 Grouping Array Elements

The `Object.groupBy()` method groups array elements according to a callback result.

```typescript
interface Employee {
    id: number;
    name: string;
    department: string;
}

const employees: Employee[] = [
    { id: 1, name: "Muhammad", department: "IT" },
    { id: 2, name: "Ali", department: "HR" },
    { id: 3, name: "Hasan", department: "IT" }
];

const grouped = Object.groupBy(
    employees,
    (employee) => employee.department
);
```

The resulting object contains groups such as `IT` and `HR`. Each group can be `undefined` when accessed through a key that does not exist.

`Object.groupBy()` is a JavaScript runtime feature. Ensure the runtime supports it and configure TypeScript's library definitions appropriately.

# 🗁 Array Type Inference

TypeScript infers array element types from their initial values.

```typescript
const numbers = [10, 20, 30];
// number[]

const names = ["Ali", "Hasan"];
// string[]

const flags = [true, false];
// boolean[]
```

For mixed values, TypeScript may infer a union.

```typescript
const values = [
    10,
    "TypeScript",
    true
];

// (string | number | boolean)[]
```

The inferred type determines which operations are permitted.

# 🗁 Const Assertions with Arrays

A `const` assertion preserves literal types and makes array elements readonly at the type level.

```typescript
const roles = [
    "admin",
    "editor",
    "user"
] as const;
```

The resulting type is a readonly tuple:

```typescript
readonly ["admin", "editor", "user"]
```

Extract the union of its element types:

```typescript
type Role = typeof roles[number];
```

Result:

```typescript
type Role = "admin" | "editor" | "user";
```

This is useful for defining fixed lists of supported values and deriving union types from them.

# 🗁 Array Element Type Extraction

The indexed access type `T[number]` extracts the element type of an array or tuple.

```typescript
type Numbers = number[];

type NumberElement = Numbers[number];
```

Result:

```typescript
type NumberElement = number;
```

For a tuple:

```typescript
type User = [
    number,
    string,
    boolean
];

type UserElement = User[number];
```

Result:

```typescript
type UserElement = number | string | boolean;
```

This technique is useful for deriving types from existing arrays.

# 🗁 Array Utility Types

TypeScript provides built-in utility types that can be used with array structures.

**Extract an array element type**

```typescript
type Product = {
    id: number;
    name: string;
};

type Products = Product[];

type ProductElement = Products[number];
```

**Make an array readonly**

```typescript
type ReadonlyProducts = Readonly<Products>;
```

**Extract a function return type**

```typescript
function getProducts(): Product[] {
    return [];
}

type ProductList = ReturnType<typeof getProducts>;
```

**Create a readonly array type**

```typescript
type ImmutableProducts = ReadonlyArray<Product>;
```

These techniques help derive reusable types without duplicating declarations.

# 🗁 Optional Chaining with Arrays

Optional chaining allows safe access to array elements and their properties.

```typescript
interface User {
    id: number;
    name: string;
}

const users: User[] = [];

const firstUser = users[0]?.name;
```

The result is `string | undefined`.

Optional chaining does not replace validation when the application requires an element to exist.

# 🗁 Nullish Coalescing with Arrays

The nullish coalescing operator provides a fallback when an expression evaluates to `null` or `undefined`.

```typescript
const users: string[] = [];

const firstUser = users[0] ?? "Guest";

console.log(firstUser); // Guest
```

Unlike the logical OR operator, `??` preserves valid falsy values such as `0`, `false`, and an empty string.

# 🗁 Array Bounds and noUncheckedIndexedAccess

By default, TypeScript generally assumes that indexed array access returns the declared element type.

```typescript
const numbers: number[] = [10, 20, 30];

const value = numbers[10];
```

At runtime, `value` is `undefined`.

Enable `noUncheckedIndexedAccess` in `tsconfig.json` to make TypeScript account for potentially missing array elements.

```json
{
    "compilerOptions": {
        "strict": true,
        "noUncheckedIndexedAccess": true
    }
}
```

With this option enabled, an indexed array access has the type `number | undefined`.

Handle the possibility explicitly:

```typescript
const value = numbers[10];

if (value !== undefined) {
    console.log(value.toFixed(2));
}
```

This compiler option improves safety when accessing arrays and index-signature properties.

# 🗁 Array Performance Considerations

Array operations have different performance characteristics.

* Accessing an element by index is generally constant time.
* Appending with `push()` is generally amortized constant time.
* Removing the last element with `pop()` is generally constant time.
* Adding or removing elements at the beginning can require shifting other elements.
* Searching with `find()` or `includes()` is generally linear time.
* Filtering and mapping visit each element and are generally linear time.
* Sorting is generally more expensive than simple traversal.

For large collections:

* Avoid repeatedly searching the same array when a `Map` or `Set` is more appropriate.
* Avoid unnecessary copies of large arrays.
* Prefer a single transformation when several operations can be combined clearly.
* Use efficient lookup structures when frequent access by identifier is required.
* Measure performance before introducing complex optimizations.

# 🗁 Practical Example: User Management

The following example demonstrates common array operations with a typed user collection.

```typescript
interface User {
    id: number;
    name: string;
    email: string;
    active: boolean;
}

const users: User[] = [
    {
        id: 1,
        name: "Muhammad",
        email: "muhammad@example.com",
        active: true
    },
    {
        id: 2,
        name: "Ali",
        email: "ali@example.com",
        active: false
    },
    {
        id: 3,
        name: "Hasan",
        email: "hasan@example.com",
        active: true
    }
];

// Get all user names
const names = users.map((user) => user.name);

// Get active users
const activeUsers = users.filter((user) => user.active);

// Find a user
const selectedUser = users.find((user) => user.id === 2);

// Check whether an active user exists
const hasActiveUser = users.some((user) => user.active);

// Count all users
const totalUsers = users.length;

console.log(names);
console.log(activeUsers);
console.log(selectedUser);
console.log(hasActiveUser);
console.log(totalUsers);
```

This pattern is common in frontend applications, backend services, and API data processing.

# 🗁 Practical Example: Shopping Cart

```typescript
interface CartItem {
    id: number;
    name: string;
    price: number;
    quantity: number;
}

const cart: CartItem[] = [
    {
        id: 1,
        name: "Keyboard",
        price: 1200,
        quantity: 2
    },
    {
        id: 2,
        name: "Mouse",
        price: 600,
        quantity: 1
    },
    {
        id: 3,
        name: "Monitor",
        price: 15000,
        quantity: 1
    }
];

const subtotal = cart.reduce(
    (total, item) => total + item.price * item.quantity,
    0
);

const totalItems = cart.reduce(
    (total, item) => total + item.quantity,
    0
);

const updatedCart = cart.map((item) =>
    item.id === 2
        ? { ...item, quantity: 3 }
        : item
);

const cartWithoutMonitor = cart.filter(
    (item) => item.id !== 3
);

console.log(subtotal);
console.log(totalItems);
console.log(updatedCart);
console.log(cartWithoutMonitor);
```

This example demonstrates aggregation, immutable updates, and filtering.

# 🗁 Practical Example: API Response Processing

```typescript
interface Product {
    id: number;
    name: string;
    price: number;
    category: string;
}

interface ApiResponse<T> {
    success: boolean;
    data: T;
    message: string;
}

const response: ApiResponse<Product[]> = {
    success: true,
    message: "Products loaded successfully",
    data: [
        {
            id: 1,
            name: "Keyboard",
            price: 1200,
            category: "Accessories"
        },
        {
            id: 2,
            name: "Mouse",
            price: 600,
            category: "Accessories"
        },
        {
            id: 3,
            name: "Monitor",
            price: 15000,
            category: "Displays"
        }
    ]
};

const affordableProducts = response.data.filter(
    (product) => product.price < 5000
);

const productNames = response.data.map(
    (product) => product.name
);

const totalValue = response.data.reduce(
    (total, product) => total + product.price,
    0
);

console.log(affordableProducts);
console.log(productNames);
console.log(totalValue);
```

The example demonstrates how generic API response types work with typed arrays.

# 🗁 Common Array Mistakes

**Using the wrong array type**

```typescript
const numbers: number[] = [10, 20, 30];

// Type error
// numbers.push("40");
```

Declare the correct element type or use a union when multiple types are intentionally supported.

**Confusing union arrays with arrays of unions**

```typescript
type MixedArray = (string | number)[];

type SeparateValues = string | number[];
```

These types describe different structures.

**Assuming sort performs numeric sorting by default**

```typescript
const numbers = [100, 20, 3];

numbers.sort();
```

Default sorting is string-based. Use a numeric comparison function.

**Using map for side effects**

```typescript
const numbers = [10, 20, 30];

// Avoid using map when no transformed array is needed.
numbers.map((number) => {
    console.log(number);
});
```

Use `forEach()` or a loop for side effects.

**Forgetting that find may return undefined**

```typescript
const user = users.find((item) => item.id === 100);

// Check whether the result exists before accessing it.
if (user) {
    console.log(user.name);
}
```

**Assuming slice modifies the original array**

`slice()` returns a new array. Use `splice()` when intentionally modifying the original.

**Assuming spread performs a deep copy**

Spread syntax copies only the outer array structure. Nested objects remain shared references.

**Using mutable methods on readonly arrays**

Readonly arrays cannot be modified through their declared type. Use methods that return new arrays when immutable transformations are needed.

**Ignoring empty-array inference**

Provide an explicit type when initializing an empty array that will receive values later.

**Ignoring possible out-of-range access**

Use `noUncheckedIndexedAccess` and appropriate runtime checks when array indexes may not exist.

# 🗁 Array Best Practices

* Declare array element types explicitly when inference is unclear.
* Use `T[]` for simple array types.
* Use `Array<T>` when generic syntax improves readability.
* Use interfaces or type aliases for arrays of structured objects.
* Use union types only when multiple element types are valid.
* Prefer `map()` for transformations.
* Prefer `filter()` for selecting elements.
* Use `reduce()` for aggregation when it improves clarity.
* Use `find()` when only the first matching element is needed.
* Use `some()` and `every()` for condition checks.
* Use `readonly` when a function should not modify its input array.
* Prefer immutable methods when working with application state.
* Use `toSorted()`, `toReversed()`, and `toSpliced()` when non-mutating alternatives are appropriate.
* Use `Array.isArray()` when validating unknown runtime values.
* Enable `noUncheckedIndexedAccess` for safer indexed access.
* Avoid unnecessary array copies and repeated traversals.
* Validate external data before treating it as a trusted typed array.
* Choose `Map` or `Set` when their lookup and uniqueness semantics better fit the problem.

# 🗁 Quick Reference

| Feature | Syntax | Purpose |
|---|---|---|
| Number array | `number[]` | Stores numbers |
| String array | `string[]` | Stores strings |
| Generic array | `Array<T>` | Declares a generic array |
| Union array | `(string \| number)[]` | Stores multiple allowed types |
| Object array | `User[]` | Stores typed objects |
| Readonly array | `readonly number[]` | Prevents mutation through the reference |
| Array length | `array.length` | Gets the number of elements |
| Add to end | `push()` | Appends elements |
| Remove from end | `pop()` | Removes the last element |
| Add to beginning | `unshift()` | Prepends elements |
| Remove from beginning | `shift()` | Removes the first element |
| Insert or remove | `splice()` | Modifies array contents |
| Copy a portion | `slice()` | Returns a shallow copy |
| Combine arrays | `concat()` | Creates a combined array |
| Copy and expand | `[...array]` | Uses spread syntax |
| Destructure | `const [a, b] = array` | Extracts elements |
| Iterate | `for...of` | Iterates over values |
| Execute callback | `forEach()` | Runs a callback for each element |
| Transform | `map()` | Creates a transformed array |
| Filter | `filter()` | Selects matching elements |
| Accumulate | `reduce()` | Produces an accumulated result |
| Find element | `find()` | Returns the first matching element |
| Find index | `findIndex()` | Returns the first matching index |
| Check any | `some()` | Checks whether at least one matches |
| Check all | `every()` | Checks whether all match |
| Check value | `includes()` | Tests whether a value exists |
| Find position | `indexOf()` | Returns the first matching index |
| Sort | `sort()` | Sorts the original array |
| Non-mutating sort | `toSorted()` | Returns a sorted copy |
| Reverse | `reverse()` | Reverses the original array |
| Non-mutating reverse | `toReversed()` | Returns a reversed copy |
| Flatten | `flat()` | Flattens nested arrays |
| Map and flatten | `flatMap()` | Maps and flattens one level |
| Join | `join()` | Converts elements into a string |
| Array validation | `Array.isArray()` | Checks whether a value is an array |
| Create from iterable | `Array.from()` | Creates an array from iterable or array-like data |
| Create from values | `Array.of()` | Creates an array from arguments |
| Fill elements | `fill()` | Replaces elements with a value |
| Group elements | `Object.groupBy()` | Groups elements by a callback result |
| Element type | `T[number]` | Extracts an array element type |

# 🗁 Official Documentation

* [TypeScript Handbook: Everyday Types](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html)
* [TypeScript Handbook: Object Types](https://www.typescriptlang.org/docs/handbook/2/objects.html)
* [TypeScript Handbook: Generics](https://www.typescriptlang.org/docs/handbook/2/generics.html)
* [TypeScript Handbook: Type Manipulation](https://www.typescriptlang.org/docs/handbook/2/types-from-types.html)
* [TypeScript Compiler Options](https://www.typescriptlang.org/tsconfig/)
* [MDN: JavaScript Arrays](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)
* [MDN: Array Methods](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array#instance_methods)
* [MDN: Array.isArray()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/isArray)
* [MDN: Object.groupBy()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/groupBy)

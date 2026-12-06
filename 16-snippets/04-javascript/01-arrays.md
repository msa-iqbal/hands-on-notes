# JavaScript Arrays

Arrays are ordered collections used to store multiple values in a single variable. JavaScript arrays can contain values of different data types, including numbers, strings, objects, other arrays, and functions.

Arrays are zero-indexed, meaning the first element is at index `0`. They are dynamic, so elements can be added, removed, and modified after creation.

This document provides practical JavaScript array examples for common development tasks.

# 🗁 Creating Arrays

Create an array using array literal syntax:

```javascript
const fruits = ["Apple", "Banana", "Orange"];

const numbers = [10, 20, 30, 40];

const mixed = ["Hello", 25, true, null];

const empty = [];
```

Create an array using the `Array` constructor:

```javascript
const numbers = new Array(10, 20, 30);

console.log(numbers);
// [10, 20, 30]
```

Be careful when passing a single number to the constructor:

```javascript
const array = new Array(5);

console.log(array.length);
// 5

console.log(array);
// [empty × 5]
```

For a clearer way to create an array containing a specific number of elements, use `Array.from()`:

```javascript
const numbers = Array.from({ length: 5 });

console.log(numbers);
// [undefined, undefined, undefined, undefined, undefined]
```

Create an array with generated values:

```javascript
const numbers = Array.from(
  { length: 5 },
  (_, index) => index + 1
);

console.log(numbers);
// [1, 2, 3, 4, 5]
```

# 🗁 Accessing Array Elements

Access elements using their indexes:

```javascript
const fruits = ["Apple", "Banana", "Orange"];

console.log(fruits[0]);
// Apple

console.log(fruits[1]);
// Banana

console.log(fruits[2]);
// Orange
```

Access the first element:

```javascript
const first = fruits[0];

console.log(first);
// Apple
```

Access the last element:

```javascript
const last = fruits[fruits.length - 1];

console.log(last);
// Orange
```

Use `at()` to access elements from either direction:

```javascript
const fruits = ["Apple", "Banana", "Orange"];

console.log(fruits.at(0));
// Apple

console.log(fruits.at(-1));
// Orange

console.log(fruits.at(-2));
// Banana
```

Check whether an index exists:

```javascript
const fruits = ["Apple", "Banana"];

const index = 1;

if (index in fruits) {
  console.log(fruits[index]);
}
```

An index can exist even when its value is `undefined`, so use `index in array` when checking whether an actual array slot exists.

# 🗁 Updating Array Elements

Update an element by assigning a new value to its index:

```javascript
const fruits = ["Apple", "Banana", "Orange"];

fruits[1] = "Mango";

console.log(fruits);
// ["Apple", "Mango", "Orange"]
```

Update the first element:

```javascript
fruits[0] = "Grapes";
```

Update the last element:

```javascript
fruits[fruits.length - 1] = "Pineapple";
```

Replace multiple elements using `splice()`:

```javascript
const fruits = ["Apple", "Banana", "Orange"];

fruits.splice(1, 2, "Mango", "Grapes");

console.log(fruits);
// ["Apple", "Mango", "Grapes"]
```

`splice()` modifies the original array.

# 🗁 Getting Array Length

Use the `length` property to get the number of elements:

```javascript
const fruits = ["Apple", "Banana", "Orange"];

console.log(fruits.length);
// 3
```

Check whether an array is empty:

```javascript
const items = [];

if (items.length === 0) {
  console.log("Array is empty");
}
```

Check whether an array contains elements:

```javascript
const items = ["Laptop", "Keyboard"];

if (items.length > 0) {
  console.log("Array contains elements");
}
```

# 🗁 Adding Elements

Use `push()` to add elements to the end:

```javascript
const fruits = ["Apple", "Banana"];

fruits.push("Orange");

console.log(fruits);
// ["Apple", "Banana", "Orange"]
```

Add multiple elements:

```javascript
fruits.push("Mango", "Grapes");
```

Use `unshift()` to add elements to the beginning:

```javascript
const fruits = ["Banana", "Orange"];

fruits.unshift("Apple");

console.log(fruits);
// ["Apple", "Banana", "Orange"]
```

Add multiple elements at the beginning:

```javascript
fruits.unshift("Mango", "Grapes");
```

Use `concat()` to create a new array by combining arrays:

```javascript
const first = [1, 2, 3];
const second = [4, 5, 6];

const combined = first.concat(second);

console.log(combined);
// [1, 2, 3, 4, 5, 6]
```

Alternatively, use the spread operator:

```javascript
const combined = [...first, ...second];

console.log(combined);
// [1, 2, 3, 4, 5, 6]
```

# 🗁 Removing Elements

Use `pop()` to remove the last element:

```javascript
const fruits = ["Apple", "Banana", "Orange"];

const removed = fruits.pop();

console.log(removed);
// Orange

console.log(fruits);
// ["Apple", "Banana"]
```

Use `shift()` to remove the first element:

```javascript
const fruits = ["Apple", "Banana", "Orange"];

const removed = fruits.shift();

console.log(removed);
// Apple

console.log(fruits);
// ["Banana", "Orange"]
```

Use `splice()` to remove elements from a specific position:

```javascript
const fruits = ["Apple", "Banana", "Orange", "Mango"];

fruits.splice(1, 2);

console.log(fruits);
// ["Apple", "Mango"]
```

The first argument specifies the starting index. The second argument specifies how many elements to remove.

Use `slice()` to create a portion of an array without modifying the original:

```javascript
const fruits = ["Apple", "Banana", "Orange", "Mango"];

const selected = fruits.slice(1, 3);

console.log(selected);
// ["Banana", "Orange"]

console.log(fruits);
// ["Apple", "Banana", "Orange", "Mango"]
```

# 🗁 Iterating Through Arrays

Use a traditional `for` loop:

```javascript
const fruits = ["Apple", "Banana", "Orange"];

for (let index = 0; index < fruits.length; index++) {
  console.log(fruits[index]);
}
```

Use `for...of` to iterate over values:

```javascript
for (const fruit of fruits) {
  console.log(fruit);
}
```

Use `forEach()` to execute a callback for each element:

```javascript
fruits.forEach((fruit) => {
  console.log(fruit);
});
```

Access both values and indexes:

```javascript
fruits.forEach((fruit, index) => {
  console.log(`${index}: ${fruit}`);
});
```

Use `entries()` to iterate over index-value pairs:

```javascript
for (const [index, fruit] of fruits.entries()) {
  console.log(index, fruit);
}
```

Use `keys()` to iterate over indexes:

```javascript
for (const index of fruits.keys()) {
  console.log(index);
}
```

Use `values()` to iterate over values:

```javascript
for (const fruit of fruits.values()) {
  console.log(fruit);
}
```

# 🗁 Searching Arrays

Use `includes()` to check whether a value exists:

```javascript
const fruits = ["Apple", "Banana", "Orange"];

console.log(fruits.includes("Banana"));
// true

console.log(fruits.includes("Mango"));
// false
```

Use `indexOf()` to find the first matching index:

```javascript
const numbers = [10, 20, 30, 20];

console.log(numbers.indexOf(20));
// 1

console.log(numbers.indexOf(50));
// -1
```

Use `lastIndexOf()` to find the last matching index:

```javascript
const numbers = [10, 20, 30, 20];

console.log(numbers.lastIndexOf(20));
// 3
```

Use `find()` to return the first matching element:

```javascript
const numbers = [10, 20, 30, 40];

const result = numbers.find((number) => number > 20);

console.log(result);
// 30
```

Use `findIndex()` to return the index of the first matching element:

```javascript
const numbers = [10, 20, 30, 40];

const index = numbers.findIndex((number) => number > 20);

console.log(index);
// 2
```

Use `findLast()` to return the last matching element:

```javascript
const numbers = [10, 20, 30, 40, 50];

const result = numbers.findLast((number) => number > 20);

console.log(result);
// 50
```

Use `findLastIndex()` to return the index of the last matching element:

```javascript
const numbers = [10, 20, 30, 40, 50];

const index = numbers.findLastIndex((number) => number > 20);

console.log(index);
// 4
```

These methods support callback-based searching, which is particularly useful for arrays of objects:

```javascript
const users = [
  { id: 1, name: "Alice" },
  { id: 2, name: "Bob" },
  { id: 3, name: "Charlie" }
];

const user = users.find((item) => item.id === 2);

console.log(user);
// { id: 2, name: "Bob" }
```

# 🗁 Filtering Arrays

Use `filter()` to create a new array containing elements that satisfy a condition:

```javascript
const numbers = [10, 15, 20, 25, 30];

const evenNumbers = numbers.filter((number) => number % 2 === 0);

console.log(evenNumbers);
// [10, 20, 30]
```

Filter numbers greater than a value:

```javascript
const numbers = [10, 20, 30, 40, 50];

const result = numbers.filter((number) => number > 25);

console.log(result);
// [30, 40, 50]
```

Filter strings by length:

```javascript
const names = ["John", "Alexander", "David", "Christopher"];

const result = names.filter((name) => name.length > 5);

console.log(result);
// ["Alexander", "Christopher"]
```

Filter objects by property:

```javascript
const users = [
  { name: "Alice", active: true },
  { name: "Bob", active: false },
  { name: "Charlie", active: true }
];

const activeUsers = users.filter((user) => user.active);

console.log(activeUsers);
```

# 🗁 Transforming Arrays with map()

Use `map()` to create a new array by transforming each element:

```javascript
const numbers = [1, 2, 3, 4, 5];

const doubled = numbers.map((number) => number * 2);

console.log(doubled);
// [2, 4, 6, 8, 10]
```

Convert strings to uppercase:

```javascript
const names = ["alice", "bob", "charlie"];

const result = names.map((name) => name.toUpperCase());

console.log(result);
// ["ALICE", "BOB", "CHARLIE"]
```

Extract a property from objects:

```javascript
const users = [
  { id: 1, name: "Alice" },
  { id: 2, name: "Bob" },
  { id: 3, name: "Charlie" }
];

const names = users.map((user) => user.name);

console.log(names);
// ["Alice", "Bob", "Charlie"]
```

Transform objects into new objects:

```javascript
const products = [
  { name: "Laptop", price: 1000 },
  { name: "Phone", price: 500 }
];

const updatedProducts = products.map((product) => ({
  ...product,
  priceWithTax: product.price * 1.1
}));

console.log(updatedProducts);
```

# 🗁 Reducing Arrays

Use `reduce()` to process array elements and produce a single accumulated result:

```javascript
const numbers = [10, 20, 30, 40];

const total = numbers.reduce((sum, number) => {
  return sum + number;
}, 0);

console.log(total);
// 100
```

Calculate the product of all numbers:

```javascript
const numbers = [2, 3, 4];

const product = numbers.reduce((result, number) => {
  return result * number;
}, 1);

console.log(product);
// 24
```

Calculate the average:

```javascript
const numbers = [10, 20, 30, 40];

const average = numbers.reduce((sum, number) => {
  return sum + number;
}, 0) / numbers.length;

console.log(average);
// 25
```

Count occurrences of each value:

```javascript
const fruits = [
  "Apple",
  "Banana",
  "Apple",
  "Orange",
  "Banana",
  "Apple"
];

const counts = fruits.reduce((result, fruit) => {
  result[fruit] = (result[fruit] || 0) + 1;

  return result;
}, {});

console.log(counts);
// { Apple: 3, Banana: 2, Orange: 1 }
```

Group objects by a property:

```javascript
const users = [
  { name: "Alice", role: "Admin" },
  { name: "Bob", role: "User" },
  { name: "Charlie", role: "Admin" }
];

const grouped = users.reduce((result, user) => {
  const role = user.role;

  if (!result[role]) {
    result[role] = [];
  }

  result[role].push(user);

  return result;
}, {});

console.log(grouped);
```

# 🗁 Checking Array Conditions

Use `some()` to determine whether at least one element satisfies a condition:

```javascript
const numbers = [1, 3, 5, 8, 9];

const hasEvenNumber = numbers.some((number) => number % 2 === 0);

console.log(hasEvenNumber);
// true
```

Use `every()` to determine whether all elements satisfy a condition:

```javascript
const numbers = [2, 4, 6, 8];

const allEven = numbers.every((number) => number % 2 === 0);

console.log(allEven);
// true
```

Check whether all users are active:

```javascript
const users = [
  { name: "Alice", active: true },
  { name: "Bob", active: true }
];

const allActive = users.every((user) => user.active);

console.log(allActive);
// true
```

# 🗁 Sorting Arrays

Use `sort()` to sort strings alphabetically:

```javascript
const fruits = ["Orange", "Apple", "Banana"];

fruits.sort();

console.log(fruits);
// ["Apple", "Banana", "Orange"]
```

Sort strings in reverse alphabetical order:

```javascript
const fruits = ["Orange", "Apple", "Banana"];

fruits.sort().reverse();

console.log(fruits);
// ["Orange", "Banana", "Apple"]
```

Sort numbers in ascending order:

```javascript
const numbers = [40, 10, 100, 5, 25];

numbers.sort((a, b) => a - b);

console.log(numbers);
// [5, 10, 25, 40, 100]
```

Sort numbers in descending order:

```javascript
const numbers = [40, 10, 100, 5, 25];

numbers.sort((a, b) => b - a);

console.log(numbers);
// [100, 40, 25, 10, 5]
```

Sort objects by a numeric property:

```javascript
const products = [
  { name: "Laptop", price: 1000 },
  { name: "Phone", price: 500 },
  { name: "Tablet", price: 700 }
];

products.sort((a, b) => a.price - b.price);

console.log(products);
```

Sort strings using locale-aware comparison:

```javascript
const names = ["Zara", "Alice", "Bob"];

names.sort((a, b) => a.localeCompare(b));

console.log(names);
// ["Alice", "Bob", "Zara"]
```

Use `toSorted()` to return a sorted copy without modifying the original array:

```javascript
const numbers = [40, 10, 100, 5, 25];

const sorted = numbers.toSorted((a, b) => a - b);

console.log(sorted);
// [5, 10, 25, 40, 100]

console.log(numbers);
// [40, 10, 100, 5, 25]
```

`sort()` and `reverse()` mutate the original array. Use `toSorted()` and `toReversed()` when an immutable result is required.

# 🗁 Reversing Arrays

Use `reverse()` to reverse an array in place:

```javascript
const numbers = [1, 2, 3, 4, 5];

numbers.reverse();

console.log(numbers);
// [5, 4, 3, 2, 1]
```

Use `toReversed()` to create a reversed copy:

```javascript
const numbers = [1, 2, 3, 4, 5];

const reversed = numbers.toReversed();

console.log(reversed);
// [5, 4, 3, 2, 1]

console.log(numbers);
// [1, 2, 3, 4, 5]
```

# 🗁 Copying Arrays

Copy an array using the spread operator:

```javascript
const original = [1, 2, 3];

const copy = [...original];

console.log(copy);
// [1, 2, 3]
```

Copy an array using `slice()`:

```javascript
const original = [1, 2, 3];

const copy = original.slice();
```

Copy an array using `Array.from()`:

```javascript
const original = [1, 2, 3];

const copy = Array.from(original);
```

These methods create shallow copies. Nested objects and arrays are still shared by reference.

Example:

```javascript
const original = [
  { name: "Alice" },
  { name: "Bob" }
];

const copy = [...original];

copy[0].name = "Charlie";

console.log(original[0].name);
// Charlie
```

For supported structured data, create a deep copy using `structuredClone()`:

```javascript
const original = {
  user: {
    name: "Alice"
  },
  roles: ["Admin", "Editor"]
};

const copy = structuredClone(original);

copy.user.name = "Bob";
copy.roles.push("Viewer");

console.log(original.user.name);
// Alice

console.log(original.roles);
// ["Admin", "Editor"]
```

`structuredClone()` supports many built-in data types but cannot clone every possible JavaScript value, such as functions.

# 🗁 Merging Arrays

Merge arrays using the spread operator:

```javascript
const first = [1, 2, 3];
const second = [4, 5, 6];

const merged = [...first, ...second];

console.log(merged);
// [1, 2, 3, 4, 5, 6]
```

Merge multiple arrays:

```javascript
const first = [1, 2];
const second = [3, 4];
const third = [5, 6];

const merged = [...first, ...second, ...third];
```

Merge arrays using `concat()`:

```javascript
const first = ["Apple", "Banana"];
const second = ["Orange", "Mango"];

const merged = first.concat(second);
```

# 🗁 Removing Duplicate Values

Use `Set` to remove duplicate primitive values:

```javascript
const numbers = [1, 2, 2, 3, 3, 4, 4, 5];

const unique = [...new Set(numbers)];

console.log(unique);
// [1, 2, 3, 4, 5]
```

Remove duplicate strings:

```javascript
const names = ["Alice", "Bob", "Alice", "Charlie", "Bob"];

const uniqueNames = [...new Set(names)];

console.log(uniqueNames);
// ["Alice", "Bob", "Charlie"]
```

Remove duplicate values while preserving the first occurrence:

```javascript
const values = [10, 20, 10, 30, 20];

const unique = values.filter((value, index, array) => {
  return array.indexOf(value) === index;
});

console.log(unique);
// [10, 20, 30]
```

Remove duplicate objects based on an ID:

```javascript
const users = [
  { id: 1, name: "Alice" },
  { id: 2, name: "Bob" },
  { id: 1, name: "Alice Updated" }
];

const uniqueUsers = [
  ...new Map(users.map((user) => [user.id, user])).values()
];

console.log(uniqueUsers);
// Keeps the last object for each ID.
```

`Set` and `Map` compare objects by reference, not by their property values. Use a property such as `id` when deduplicating objects by logical identity.

# 🗁 Flattening Nested Arrays

Use `flat()` to flatten nested arrays:

```javascript
const numbers = [1, [2, 3], [4, 5]];

const flattened = numbers.flat();

console.log(flattened);
// [1, 2, 3, 4, 5]
```

Flatten multiple levels:

```javascript
const numbers = [1, [2, [3, [4]]]];

const flattened = numbers.flat(2);

console.log(flattened);
// [1, 2, 3, [4]]
```

Flatten all nesting levels:

```javascript
const numbers = [1, [2, [3, [4, [5]]]]];

const flattened = numbers.flat(Infinity);

console.log(flattened);
// [1, 2, 3, 4, 5]
```

Use `flatMap()` to map and flatten one level:

```javascript
const numbers = [1, 2, 3];

const result = numbers.flatMap((number) => [number, number * 2]);

console.log(result);
// [1, 2, 2, 4, 3, 6]
```

# 🗁 Joining Array Elements

Use `join()` to convert array elements into a string:

```javascript
const fruits = ["Apple", "Banana", "Orange"];

console.log(fruits.join());
// Apple,Banana,Orange
```

Specify a separator:

```javascript
const fruits = ["Apple", "Banana", "Orange"];

console.log(fruits.join(", "));
// Apple, Banana, Orange

console.log(fruits.join(" | "));
// Apple | Banana | Orange

console.log(fruits.join(""));
// AppleBananaOrange
```

Create a comma-separated list:

```javascript
const skills = ["JavaScript", "TypeScript", "React"];

const result = skills.join(", ");

console.log(result);
// JavaScript, TypeScript, React
```

# 🗁 Converting Strings to Arrays

Use `split()` to convert a string into an array:

```javascript
const text = "Apple,Banana,Orange";

const fruits = text.split(",");

console.log(fruits);
// ["Apple", "Banana", "Orange"]
```

Split a sentence into words:

```javascript
const sentence = "JavaScript is a programming language";

const words = sentence.split(" ");

console.log(words);
```

Convert a string into individual characters:

```javascript
const text = "Hello";

const characters = text.split("");

console.log(characters);
// ["H", "e", "l", "l", "o"]
```

For Unicode-aware character iteration, use the spread operator:

```javascript
const text = "Hello";

const characters = [...text];
```

The spread operator handles Unicode code points more reliably than `split("")`, although complex emoji sequences may contain multiple code points. Use `Intl.Segmenter` when grapheme-level segmentation is required.

# 🗁 Destructuring Arrays

Extract elements into variables:

```javascript
const fruits = ["Apple", "Banana", "Orange"];

const [first, second, third] = fruits;

console.log(first);
// Apple

console.log(second);
// Banana
```

Skip elements:

```javascript
const numbers = [10, 20, 30, 40];

const [first, , third] = numbers;

console.log(first, third);
// 10 30
```

Set default values:

```javascript
const numbers = [10];

const [first, second = 20] = numbers;

console.log(first, second);
// 10 20
```

Collect remaining elements using rest syntax:

```javascript
const numbers = [10, 20, 30, 40, 50];

const [first, ...remaining] = numbers;

console.log(first);
// 10

console.log(remaining);
// [20, 30, 40, 50]
```

Swap variables using array destructuring:

```javascript
let first = "Apple";
let second = "Banana";

[first, second] = [second, first];

console.log(first, second);
// Banana Apple
```

# 🗁 Checking Array Types

Use `Array.isArray()` to determine whether a value is an array:

```javascript
const fruits = ["Apple", "Banana"];

console.log(Array.isArray(fruits));
// true

console.log(Array.isArray("Apple"));
// false

console.log(Array.isArray({ name: "Alice" }));
// false
```

Avoid relying on `typeof` for array detection:

```javascript
console.log(typeof []);
// object
```

# 🗁 Filling Arrays

Use `fill()` to replace elements with a specified value:

```javascript
const numbers = [1, 2, 3, 4, 5];

numbers.fill(0);

console.log(numbers);
// [0, 0, 0, 0, 0]
```

Fill a specific range:

```javascript
const numbers = [1, 2, 3, 4, 5];

numbers.fill(0, 1, 4);

console.log(numbers);
// [1, 0, 0, 0, 5]
```

Create an array initialized with the same value:

```javascript
const zeros = new Array(5).fill(0);

console.log(zeros);
// [0, 0, 0, 0, 0]
```

Be careful when filling arrays with objects because every position receives the same object reference:

```javascript
const items = new Array(3).fill({ active: true });

items[0].active = false;

console.log(items);
// All three elements reference the same object.
```

Create separate objects using `Array.from()`:

```javascript
const items = Array.from(
  { length: 3 },
  () => ({ active: true })
);

items[0].active = false;

console.log(items);
// [{ active: false }, { active: true }, { active: true }]
```

# 🗁 Creating Arrays from Other Data

Create an array from an iterable or array-like object using `Array.from()`:

```javascript
const text = "Hello";

const characters = Array.from(text);

console.log(characters);
// ["H", "e", "l", "l", "o"]
```

Create an array from a `Set`:

```javascript
const values = new Set([1, 2, 2, 3]);

const numbers = Array.from(values);

console.log(numbers);
// [1, 2, 3]
```

Create an array from a `Map`:

```javascript
const userMap = new Map([
  ["name", "Alice"],
  ["role", "Admin"]
]);

const entries = Array.from(userMap);

console.log(entries);
// [["name", "Alice"], ["role", "Admin"]]
```

Create an array from a NodeList in the browser:

```javascript
const elements = Array.from(
  document.querySelectorAll(".item")
);

console.log(elements);
```

# 🗁 Multidimensional Arrays

Create a two-dimensional array:

```javascript
const matrix = [
  [1, 2, 3],
  [4, 5, 6],
  [7, 8, 9]
];

console.log(matrix[0][0]);
// 1

console.log(matrix[1][2]);
// 6
```

Iterate through a two-dimensional array:

```javascript
const matrix = [
  [1, 2, 3],
  [4, 5, 6],
  [7, 8, 9]
];

for (const row of matrix) {
  for (const value of row) {
    console.log(value);
  }
}
```

Create a matrix dynamically:

```javascript
const rows = 3;
const columns = 4;

const matrix = Array.from(
  { length: rows },
  () => Array(columns).fill(0)
);

console.log(matrix);
```

Avoid using `Array(columns).fill([])` for multidimensional arrays because every row would reference the same inner array.

# 🗁 Combining Array Methods

Filter and transform data:

```javascript
const numbers = [1, 2, 3, 4, 5, 6];

const result = numbers
  .filter((number) => number % 2 === 0)
  .map((number) => number * 10);

console.log(result);
// [20, 40, 60]
```

Calculate the total price of products:

```javascript
const products = [
  { name: "Laptop", price: 1000 },
  { name: "Phone", price: 500 },
  { name: "Tablet", price: 700 }
];

const total = products
  .filter((product) => product.price >= 600)
  .reduce((sum, product) => sum + product.price, 0);

console.log(total);
// 1700
```

Find active users and extract their names:

```javascript
const users = [
  { name: "Alice", active: true },
  { name: "Bob", active: false },
  { name: "Charlie", active: true }
];

const activeNames = users
  .filter((user) => user.active)
  .map((user) => user.name);

console.log(activeNames);
// ["Alice", "Charlie"]
```

Sort filtered results:

```javascript
const products = [
  { name: "Laptop", price: 1000 },
  { name: "Phone", price: 500 },
  { name: "Tablet", price: 700 },
  { name: "Monitor", price: 300 }
];

const result = products
  .filter((product) => product.price >= 500)
  .toSorted((a, b) => a.price - b.price);

console.log(result);
```

# 🗁 Immutable Array Operations

Immutable operations create new arrays instead of modifying the original.

Add an element:

```javascript
const numbers = [1, 2, 3];

const updated = [...numbers, 4];

console.log(updated);
// [1, 2, 3, 4]
```

Remove an element by index:

```javascript
const numbers = [10, 20, 30, 40];

const indexToRemove = 2;

const updated = numbers.filter(
  (_, index) => index !== indexToRemove
);

console.log(updated);
// [10, 20, 40]
```

Update an element by index:

```javascript
const numbers = [10, 20, 30, 40];

const indexToUpdate = 1;

const updated = numbers.map((number, index) => {
  return index === indexToUpdate ? 99 : number;
});

console.log(updated);
// [10, 99, 30, 40]
```

Insert an element at a specific index:

```javascript
const numbers = [10, 20, 40, 50];

const index = 2;
const value = 30;

const updated = [
  ...numbers.slice(0, index),
  value,
  ...numbers.slice(index)
];

console.log(updated);
// [10, 20, 30, 40, 50]
```

Replace an element using `with()`:

```javascript
const numbers = [10, 20, 30, 40];

const updated = numbers.with(1, 99);

console.log(updated);
// [10, 99, 30, 40]

console.log(numbers);
// [10, 20, 30, 40]
```

`with()` returns a new array and does not modify the original.

# 🗁 Useful Array Methods Reference

| Method | Purpose | Modifies Original |
|---|---|---|
| `push()` | Add elements to the end | Yes |
| `pop()` | Remove the last element | Yes |
| `unshift()` | Add elements to the beginning | Yes |
| `shift()` | Remove the first element | Yes |
| `splice()` | Insert, remove, or replace elements | Yes |
| `slice()` | Extract a portion of an array | No |
| `concat()` | Combine arrays | No |
| `includes()` | Check whether a value exists | No |
| `indexOf()` | Find the first matching index | No |
| `lastIndexOf()` | Find the last matching index | No |
| `find()` | Find the first matching element | No |
| `findIndex()` | Find the first matching index | No |
| `findLast()` | Find the last matching element | No |
| `findLastIndex()` | Find the last matching index | No |
| `filter()` | Select matching elements | No |
| `map()` | Transform elements | No |
| `reduce()` | Accumulate a result | No |
| `some()` | Check whether any element matches | No |
| `every()` | Check whether all elements match | No |
| `forEach()` | Execute a callback for each element | No |
| `sort()` | Sort elements | Yes |
| `toSorted()` | Return a sorted copy | No |
| `reverse()` | Reverse elements | Yes |
| `toReversed()` | Return a reversed copy | No |
| `flat()` | Flatten nested arrays | No |
| `flatMap()` | Map and flatten one level | No |
| `join()` | Convert elements into a string | No |
| `fill()` | Fill elements with a value | Yes |
| `copyWithin()` | Copy elements within the same array | Yes |
| `at()` | Access an element by index | No |
| `with()` | Return a copy with one element replaced | No |

# 🗁 Common Array Mistakes

**Using `sort()` without a comparison function**

```javascript
const numbers = [1, 20, 3, 100, 5];

numbers.sort();

console.log(numbers);
// [1, 100, 20, 3, 5]
```

By default, `sort()` compares string representations. Use a numeric comparator:

```javascript
numbers.sort((a, b) => a - b);
```

**Assuming `map()` modifies the original array**

```javascript
const numbers = [1, 2, 3];

const doubled = numbers.map((number) => number * 2);

console.log(numbers);
// [1, 2, 3]
```

`map()` returns a new array. Assign or use the returned value.

**Forgetting to return from a callback**

```javascript
const numbers = [1, 2, 3];

const result = numbers.map((number) => {
  number * 2;
});

console.log(result);
// [undefined, undefined, undefined]
```

Correct version:

```javascript
const result = numbers.map((number) => {
  return number * 2;
});
```

**Using `forEach()` when a transformed array is needed**

```javascript
const numbers = [1, 2, 3];

const result = numbers.forEach((number) => number * 2);

console.log(result);
// undefined
```

Use `map()` when you need a new transformed array.

**Comparing arrays directly**

```javascript
console.log([1, 2] === [1, 2]);
// false
```

Arrays are objects and are compared by reference. Compare their contents explicitly when value-based equality is required.

**Assuming array copies are always deep copies**

```javascript
const original = [{ name: "Alice" }];
const copy = [...original];

copy[0].name = "Bob";

console.log(original[0].name);
// Bob
```

The spread operator creates a shallow copy, not a deep copy.

# 🗁 Performance and Best Practices

* Use `map()` for transformations, `filter()` for selection, and `reduce()` for accumulation.
* Use `find()` when only the first matching element is needed.
* Use `some()` and `every()` for condition checks instead of manually iterating.
* Prefer `Set` for efficient membership checks and removing duplicate primitive values.
* Use `Map` when working with key-value collections that require arbitrary key types.
* Avoid unnecessary array copying in performance-critical code.
* Avoid mutating shared arrays when working with React state or other immutable data patterns.
* Use `toSorted()`, `toReversed()`, and `with()` when non-mutating alternatives are appropriate.
* Avoid deeply nested loops when a `Map` or `Set` can simplify lookups.
* Choose methods based on readability and the actual requirements of the operation.

# 🗁 Useful Official References

* [MDN: JavaScript Arrays](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)
* [MDN: Array Methods](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array#instance_methods)
* [MDN: Array.isArray()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/isArray)
* [MDN: Array.from()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/from)
* [MDN: Array.of()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/of)
* [ECMAScript Specification: Array Objects](https://tc39.es/ecma262/#sec-array-objects)

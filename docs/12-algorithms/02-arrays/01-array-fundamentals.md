# Array Fundamentals

Arrays are foundational data structures that store collections of elements in an ordered sequence.

They provide a systematic way to organize data, access elements using indexes, update values, and perform operations such as searching, traversal, insertion, and deletion.

Understanding array fundamentals is essential for implementing efficient algorithms and solving common programming problems.

# 🗁 What Is an Array?

An array is a data structure that represents an indexed collection of elements.

Each element occupies a logical position identified by an integer index.

Consider the following array:

```typescript
const numbers: number[] = [10, 20, 30, 40, 50];
```

Its elements and indexes are:

```text
Index:    0    1    2    3    4
        +----+----+----+----+----+
Array:  | 10 | 20 | 30 | 40 | 50 |
        +----+----+----+----+----+
```

The first element has index `0`, and the last element has index `n - 1`.

# 🗁 Characteristics of Arrays

Arrays have several important characteristics:

* **Ordered:** Elements maintain a defined sequence.
* **Indexed:** Elements can be accessed using their positions.
* **Traversable:** Elements can be processed sequentially.
* **Mutable:** Ordinary arrays allow elements to be updated.
* **Dynamic in TypeScript:** Arrays can grow or shrink through operations such as `push()` and `pop()`.
* **Iterable:** Arrays support iteration protocols such as `for...of`.
* **Collection-oriented:** They provide convenient methods for filtering, mapping, searching, and transforming elements.

These characteristics make arrays suitable for many general-purpose programming tasks.

# 🗁 Declaring Arrays in TypeScript

TypeScript supports multiple ways to declare arrays.

**Using array type syntax**

```typescript
const numbers: number[] = [10, 20, 30];

const names: string[] = [
  "Alice",
  "Bob",
  "Charlie"
];
```

**Using generic array syntax**

```typescript
const numbers: Array<number> = [10, 20, 30];

const names: Array<string> = [
  "Alice",
  "Bob",
  "Charlie"
];
```

Both syntaxes are equivalent for these examples.

**Using an array of objects**

```typescript
interface User {
  id: number;
  name: string;
  active: boolean;
}

const users: User[] = [
  {
    id: 1,
    name: "Alice",
    active: true
  },
  {
    id: 2,
    name: "Bob",
    active: false
  }
];
```

This approach is useful when working with structured application data.

# 🗁 Array Indexing

Array indexing identifies the position of an element.

```typescript
const colors: string[] = [
  "Red",
  "Green",
  "Blue",
  "Yellow"
];

console.log(colors[0]); // Red
console.log(colors[1]); // Green
console.log(colors[2]); // Blue
console.log(colors[3]); // Yellow
```

The general indexing relationship is:

$$
0 \leq i < n
$$

Where:

* \(i\) is the index.
* \(n\) is the array length.

An index outside this range does not identify an existing array element.

In JavaScript and TypeScript, accessing an ordinary array index that has no element returns `undefined`.

```typescript
const numbers: number[] = [10, 20, 30];

console.log(numbers[10]); // undefined
console.log(numbers[-1]); // undefined
```

Negative indexes do not access elements from the end when using bracket notation.

# 🗁 Accessing the Last Element

The last valid index of a nonempty array is:

$$
\text{lastIndex} = n - 1
$$

Example:

```typescript
const numbers: number[] = [10, 20, 30, 40];

const lastElement = numbers[numbers.length - 1];

console.log(lastElement); // 40
```

Modern JavaScript also provides the `at()` method.

```typescript
const numbers: number[] = [10, 20, 30, 40];

console.log(numbers.at(-1)); // 40
console.log(numbers.at(-2)); // 30
```

Unlike bracket notation, `at()` supports negative indexes relative to the end.

For an empty array, both approaches produce `undefined` when accessing the last element.

# 🗁 Array Length

The `length` property represents the number of elements in an ordinary dense array.

```typescript
const numbers: number[] = [10, 20, 30, 40];

console.log(numbers.length); // 4
```

For an empty array:

```typescript
const items: number[] = [];

console.log(items.length); // 0
```

The length property is writable in JavaScript.

Reducing it can remove elements from the end:

```typescript
const numbers: number[] = [10, 20, 30, 40, 50];

numbers.length = 3;

console.log(numbers); // [10, 20, 30]
```

Increasing it creates empty slots rather than initializing those positions with actual values.

```typescript
const numbers: number[] = [10, 20];

numbers.length = 5;

console.log(numbers.length); // 5
console.log(numbers[2]); // undefined
```

This behavior is important when reasoning about sparse arrays.

# 🗁 Updating Array Elements

Array elements can be modified using their indexes.

```typescript
const numbers: number[] = [10, 20, 30];

numbers[1] = 99;

console.log(numbers); // [10, 99, 30]
```

Updating an existing element normally takes constant time:

$$
T(n) \in \Theta(1)
$$

This assumes ordinary indexed access without additional application-level work.

# 🗁 Adding Elements

TypeScript arrays provide several methods for adding elements.

**Append with `push()`**

Adds one or more elements to the end.

```typescript
const numbers: number[] = [10, 20, 30];

numbers.push(40);

console.log(numbers); // [10, 20, 30, 40]
```

Appending is generally amortized constant time:

$$
T(n) \in O(1)
$$

Occasional resizing can make an individual append more expensive.

**Prepend with `unshift()`**

Adds elements to the beginning.

```typescript
const numbers: number[] = [20, 30, 40];

numbers.unshift(10);

console.log(numbers); // [10, 20, 30, 40]
```

Existing elements may need to shift to new indexes.

Typical complexity:

$$
T(n) \in O(n)
$$

**Insert with `splice()`**

Adds elements at a specified position.

```typescript
const numbers: number[] = [10, 20, 40];

numbers.splice(2, 0, 30);

console.log(numbers); // [10, 20, 30, 40]
```

Insertion may require shifting subsequent elements.

Typical complexity:

$$
T(n) \in O(n)
$$

# 🗁 Removing Elements

Arrays also provide several element-removal operations.

**Remove the last element with `pop()`**

```typescript
const numbers: number[] = [10, 20, 30];

const removed = numbers.pop();

console.log(removed); // 30
console.log(numbers); // [10, 20]
```

Removing the final element is generally constant time:

$$
T(n) \in O(1)
$$

**Remove the first element with `shift()`**

```typescript
const numbers: number[] = [10, 20, 30];

const removed = numbers.shift();

console.log(removed); // 10
console.log(numbers); // [20, 30]
```

Remaining elements may need to shift.

Typical complexity:

$$
T(n) \in O(n)
$$

**Remove an element using `splice()`**

```typescript
const numbers: number[] = [10, 20, 30, 40];

numbers.splice(1, 1);

console.log(numbers); // [10, 30, 40]
```

Removing an element from an arbitrary position can require shifting subsequent elements.

Typical complexity:

$$
T(n) \in O(n)
$$

# 🗁 Traversing an Array

Traversal means visiting array elements systematically.

**Using a traditional `for` loop**

```typescript
const numbers: number[] = [10, 20, 30, 40];

for (let i = 0; i < numbers.length; i++) {
  console.log(numbers[i]);
}
```

**Using `for...of`**

```typescript
for (const number of numbers) {
  console.log(number);
}
```

**Using `forEach()`**

```typescript
numbers.forEach((number, index) => {
  console.log(index, number);
});
```

A complete traversal visits all \(n\) elements.

$$
T(n) \in \Theta(n)
$$

# 🗁 Searching an Array

Searching means locating an element that satisfies a specified condition.

**Using `includes()`**

```typescript
const numbers: number[] = [10, 20, 30, 40];

console.log(numbers.includes(30)); // true
console.log(numbers.includes(50)); // false
```

**Using `indexOf()`**

```typescript
const numbers: number[] = [10, 20, 30, 40];

console.log(numbers.indexOf(30)); // 2
console.log(numbers.indexOf(50)); // -1
```

**Using `find()`**

```typescript
interface Product {
  id: number;
  name: string;
  price: number;
}

const products: Product[] = [
  { id: 1, name: "Keyboard", price: 50 },
  { id: 2, name: "Mouse", price: 25 },
  { id: 3, name: "Monitor", price: 200 }
];

const product = products.find(
  item => item.price > 100
);

console.log(product);
```

These methods may inspect multiple elements before finding a match.

Their worst-case time complexity is generally:

$$
T(n) \in O(n)
$$

# 🗁 Copying Arrays

Arrays are reference types in JavaScript and TypeScript.

Assigning an existing array to another variable copies its reference, not its contents.

```typescript
const original: number[] = [10, 20, 30];

const reference = original;

reference[0] = 99;

console.log(original); // [99, 20, 30]
```

Both variables refer to the same array.

**Copy using `slice()`**

```typescript
const original: number[] = [10, 20, 30];

const copied = original.slice();

copied[0] = 99;

console.log(original); // [10, 20, 30]
console.log(copied);   // [99, 20, 30]
```

**Copy using the spread operator**

```typescript
const original: number[] = [10, 20, 30];

const copied = [...original];
```

Both `slice()` and spread create shallow copies.

Their time and additional space requirements are:

$$
T(n) \in \Theta(n)
$$

$$
S(n) \in \Theta(n)
$$

Nested objects and arrays remain shared references after a shallow copy.

# 🗁 Shallow Copy Versus Deep Copy

A shallow copy duplicates the outer array but retains references to nested objects.

```typescript
interface User {
  name: string;
  address: {
    city: string;
  };
}

const original: User[] = [
  {
    name: "Alice",
    address: {
      city: "Dhaka"
    }
  }
];

const copied = [...original];

copied[0].address.city = "Sylhet";

console.log(original[0].address.city); // Sylhet
```

Both arrays refer to the same nested address object.

A deep copy creates independent copies of nested data.

For structured-clone-compatible values, JavaScript provides `structuredClone()`:

```typescript
const deepCopied = structuredClone(original);

deepCopied[0].address.city = "Chattogram";

console.log(original[0].address.city); // Sylhet
console.log(deepCopied[0].address.city); // Chattogram
```

Deep copying may require substantially more time and memory than shallow copying.

The exact cost depends on the size and structure of the object graph.

# 🗁 Iteration Direction

Arrays can be traversed from beginning to end or from end to beginning.

**Forward traversal**

```typescript
const numbers: number[] = [10, 20, 30, 40];

for (let i = 0; i < numbers.length; i++) {
  console.log(numbers[i]);
}
```

**Reverse traversal**

```typescript
for (let i = numbers.length - 1; i >= 0; i--) {
  console.log(numbers[i]);
}
```

Both traversals have linear time complexity:

$$
T(n) \in \Theta(n)
$$

The traversal direction depends on the algorithm's requirements.

# 🗁 Multidimensional Arrays

An array can contain other arrays, creating multidimensional structures.

**Two-dimensional array**

```typescript
const matrix: number[][] = [
  [1, 2, 3],
  [4, 5, 6],
  [7, 8, 9]
];
```

Elements can be accessed using row and column indexes.

```typescript
console.log(matrix[0][0]); // 1
console.log(matrix[1][2]); // 6
console.log(matrix[2][1]); // 8
```

**Traversing a matrix**

```typescript
function printMatrix(matrix: number[][]): void {
  for (let row = 0; row < matrix.length; row++) {
    for (let column = 0; column < matrix[row].length; column++) {
      console.log(matrix[row][column]);
    }
  }
}
```

For a matrix with \(r\) rows and \(c\) columns:

$$
T(r,c) \in \Theta(r \times c)
$$

For a square matrix of dimension \(n \times n\):

$$
T(n) \in \Theta(n^2)
$$

# 🗁 Sparse Arrays

A sparse array contains empty slots between indexed elements.

```typescript
const items: number[] = [];

items[0] = 10;
items[3] = 40;

console.log(items.length); // 4
console.log(items[1]); // undefined
console.log(items[2]); // undefined
```

The array has a length of four, but only two indexes contain assigned elements.

An empty slot is not exactly the same as an element explicitly assigned the value `undefined`.

```typescript
const sparse = new Array(3);

const explicit = [undefined, undefined, undefined];

console.log(0 in sparse); // false
console.log(0 in explicit); // true
```

Some iteration methods skip empty slots, while others process array positions differently.

Sparse arrays should be considered carefully when writing algorithms that assume every index contains a value.

# 🗁 Array Destructuring

Destructuring allows elements to be assigned to variables based on their positions.

```typescript
const numbers: number[] = [10, 20, 30];

const [first, second, third] = numbers;

console.log(first);  // 10
console.log(second); // 20
console.log(third);  // 30
```

The rest operator can capture remaining elements:

```typescript
const [head, ...tail] = numbers;

console.log(head); // 10
console.log(tail); // [20, 30]
```

Rest destructuring creates a new array containing the remaining elements.

Its additional time and space usage is proportional to the number of copied elements.

# 🗁 Array Immutability

Ordinary arrays are mutable, meaning their contents can be changed.

However, application architectures sometimes require immutable updates.

Instead of modifying an existing array:

```typescript
const numbers: number[] = [10, 20, 30];

numbers.push(40);
```

Create a new array:

```typescript
const updatedNumbers = [...numbers, 40];
```

For updating an element:

```typescript
const updated = numbers.map((value, index) =>
  index === 1 ? 99 : value
);
```

For removing an element:

```typescript
const filtered = numbers.filter(
  (_, index) => index !== 1
);
```

These operations create new arrays and generally require linear time and additional memory.

Immutable update patterns are useful in React state management and other systems that rely on reference changes to detect updates.

# 🗁 Array Operation Complexity Summary

The following table summarizes typical operation costs for ordinary dense JavaScript arrays.

| Operation | Time complexity | Additional space |
|---|---|---|
| Access by index | \(O(1)\) | \(O(1)\) |
| Update by index | \(O(1)\) | \(O(1)\) |
| Traverse all elements | \(O(n)\) | \(O(1)\) |
| Linear search | \(O(n)\) | \(O(1)\) |
| Append with `push()` | Amortized \(O(1)\) | Usually \(O(1)\), occasional resize |
| Remove last with `pop()` | \(O(1)\) | \(O(1)\) |
| Insert at beginning | \(O(n)\) | Depends on implementation |
| Remove from beginning | \(O(n)\) | Depends on implementation |
| Copy with `slice()` | \(O(n)\) | \(O(n)\) |
| Map all elements | \(O(n)\) | \(O(n)\) |
| Filter all elements | \(O(n)\) | Up to \(O(n)\) |

These are typical algorithmic bounds, not guarantees about every JavaScript engine's internal implementation.

# 🗁 Common Mistakes When Working with Arrays

**Accessing an invalid index**

```typescript
const numbers = [10, 20, 30];

console.log(numbers[5]); // undefined
```

Check the index before accessing it when necessary.

**Confusing array references with copies**

```typescript
const first = [1, 2, 3];
const second = first;

second.push(4);

console.log(first); // [1, 2, 3, 4]
```

Use an appropriate copying strategy when independent arrays are required.

**Using `splice()` when mutation is undesirable**

`splice()` modifies the original array. Use `slice()`, `filter()`, or another suitable method when the original must remain unchanged.

**Ignoring the cost of repeated front insertion**

Repeated `unshift()` operations can produce quadratic total work.

**Assuming shallow copies duplicate nested objects**

Methods such as spread syntax and `slice()` only copy the outer array.

**Using array methods without understanding their return values**

For example, `push()` returns the new length, while `pop()` returns the removed element.

# 🗁 Practical Example: Array Statistics

The following example combines fundamental array operations to calculate basic statistics.

```typescript
interface Statistics {
  count: number;
  sum: number;
  average: number;
  minimum: number;
  maximum: number;
}

function calculateStatistics(
  numbers: number[]
): Statistics {
  if (numbers.length === 0) {
    throw new Error("Cannot calculate statistics for an empty array");
  }

  let sum = 0;
  let minimum = numbers[0];
  let maximum = numbers[0];

  for (const number of numbers) {
    sum += number;

    if (number < minimum) {
      minimum = number;
    }

    if (number > maximum) {
      maximum = number;
    }
  }

  return {
    count: numbers.length,
    sum,
    average: sum / numbers.length,
    minimum,
    maximum
  };
}

const values = [10, 20, 30, 40, 50];

console.log(calculateStatistics(values));
```

Expected output:

```typescript
{
  count: 5,
  sum: 150,
  average: 30,
  minimum: 10,
  maximum: 50
}
```

Time complexity:

$$
T(n) \in \Theta(n)
$$

Auxiliary space complexity:

$$
S(n) \in \Theta(1)
$$

The function calculates all statistics in a single traversal.

# 🗁 Key Takeaways

* Arrays store ordered collections of elements.
* Indexing starts at zero.
* The `length` property represents the array's current length.
* Accessing and updating an existing index are typically constant-time operations.
* Traversal and linear searching require linear time.
* Inserting or deleting near the beginning or middle can require shifting elements.
* JavaScript and TypeScript arrays are dynamic objects.
* Assigning an array to another variable copies its reference.
* Spread syntax and `slice()` create shallow copies.
* Deep copying requires handling nested objects and supported data types.
* Multidimensional arrays are useful for representing matrices and grids.
* Understanding array operation costs is essential for designing efficient algorithms.

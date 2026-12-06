# JavaScript Functions

Functions are reusable blocks of code designed to perform specific tasks. They help organize application logic, reduce code duplication, improve maintainability, and make programs easier to test.

JavaScript functions can accept parameters, process data, return values, and interact with other parts of an application.

Functions are first-class objects in JavaScript. They can be assigned to variables, passed as arguments, returned from other functions, and stored in objects or arrays.

# 🗁 Defining a Function

A function declaration defines a reusable function using the `function` keyword.

```javascript
function greet() {
  console.log("Hello, JavaScript!");
}

greet();
```

The function can be called multiple times.

```javascript
function greet() {
  console.log("Hello!");
}

greet();
greet();
greet();
```

A function definition does not execute its body. The function runs when it is called.

# 🗁 Function Parameters and Arguments

Parameters are variables declared in a function definition. Arguments are the actual values passed when the function is called.

```javascript
function greet(name) {
  console.log(`Hello, ${name}!`);
}

greet("Muhammad");
greet("Rahim");
```

In this example:

* `name` is a parameter.
* `"Muhammad"` and `"Rahim"` are arguments.

**Multiple parameters**

```javascript
function add(a, b) {
  return a + b;
}

console.log(add(10, 20));
```

**Parameters with different data types**

```javascript
function describeUser(name, age, isActive) {
  return `${name} is ${age} years old. Active: ${isActive}`;
}

console.log(describeUser("Muhammad", 30, true));
```

JavaScript does not require explicit parameter type declarations in ordinary JavaScript functions.

# 🗁 Returning Values

Use the `return` statement to send a value back to the caller.

```javascript
function add(a, b) {
  return a + b;
}

const result = add(10, 20);

console.log(result);
```

A function can return any JavaScript value, including strings, numbers, booleans, arrays, objects, and other functions.

**Returning a string**

```javascript
function getMessage() {
  return "Welcome to JavaScript!";
}

console.log(getMessage());
```

**Returning an object**

```javascript
function createUser(name, age) {
  return {
    name,
    age,
    isActive: true
  };
}

const user = createUser("Muhammad", 30);

console.log(user);
```

**Returning an array**

```javascript
function getSkills() {
  return ["JavaScript", "TypeScript", "Node.js"];
}

console.log(getSkills());
```

**Function without an explicit return**

A function that does not return a value explicitly returns `undefined`.

```javascript
function greet() {
  console.log("Hello!");
}

const result = greet();

console.log(result); // undefined
```

**Return stops function execution**

When JavaScript encounters `return`, it immediately exits the current function.

```javascript
function checkAge(age) {
  if (age < 18) {
    return "Not eligible";
  }

  return "Eligible";
}

console.log(checkAge(16));
console.log(checkAge(25));
```

Code after an executed `return` statement is not reached.

# 🗁 Function Declaration

A function declaration defines a named function using the `function` keyword.

```javascript
function calculateTotal(price, quantity) {
  return price * quantity;
}

console.log(calculateTotal(1500, 3));
```

Function declarations are hoisted, so they can be called before their declaration in the same scope.

```javascript
greet();

function greet() {
  console.log("Hello!");
}
```

This behavior is known as function declaration hoisting.

# 🗁 Function Expression

A function expression creates a function and assigns it to a variable.

```javascript
const greet = function () {
  console.log("Hello, JavaScript!");
};

greet();
```

Function expressions can be named or anonymous.

**Anonymous function expression**

```javascript
const add = function (a, b) {
  return a + b;
};

console.log(add(10, 20));
```

**Named function expression**

```javascript
const factorial = function calculateFactorial(number) {
  if (number <= 1) {
    return 1;
  }

  return number * calculateFactorial(number - 1);
};

console.log(factorial(5));
```

The internal name `calculateFactorial` is available inside the function body, while the function is called externally through `factorial`.

Unlike function declarations, function expressions are not usable before their variable initialization.

```javascript
// greet(); // ReferenceError

const greet = function () {
  console.log("Hello!");
};
```

# 🗁 Arrow Functions

Arrow functions provide a shorter syntax for writing function expressions.

```javascript
const greet = () => {
  console.log("Hello, JavaScript!");
};

greet();
```

**Single parameter**

Parentheses can be omitted when an arrow function has exactly one parameter.

```javascript
const greet = name => {
  console.log(`Hello, ${name}!`);
};

greet("Muhammad");
```

**Multiple parameters**

Parentheses are required when there are multiple parameters.

```javascript
const add = (a, b) => {
  return a + b;
};

console.log(add(10, 20));
```

**Implicit return**

When an arrow function contains a single expression without a block body, the expression is returned automatically.

```javascript
const add = (a, b) => a + b;

console.log(add(10, 20));
```

**Returning an object literal**

Wrap an object literal in parentheses when returning it implicitly.

```javascript
const createUser = (name, age) => ({
  name,
  age
});

console.log(createUser("Muhammad", 30));
```

**Arrow function with multiple statements**

Use curly braces and an explicit `return` when the function contains multiple statements.

```javascript
const calculateTotal = (price, quantity) => {
  const subtotal = price * quantity;
  const tax = subtotal * 0.05;

  return subtotal + tax;
};

console.log(calculateTotal(1000, 2));
```

# 🗁 Default Parameters

Default parameters provide fallback values when an argument is omitted or explicitly passed as `undefined`.

```javascript
function greet(name = "Guest") {
  return `Hello, ${name}!`;
}

console.log(greet("Muhammad"));
console.log(greet());
```

An explicit `undefined` also activates the default value.

```javascript
function createUser(name = "Guest") {
  return {
    name
  };
}

console.log(createUser(undefined));
```

An explicit `null` does not activate a default parameter.

```javascript
function greet(name = "Guest") {
  return `Hello, ${name}!`;
}

console.log(greet(null)); // Hello, null!
```

**Multiple default parameters**

```javascript
function calculateTotal(price = 100, quantity = 1) {
  return price * quantity;
}

console.log(calculateTotal());
console.log(calculateTotal(200));
console.log(calculateTotal(200, 3));
```

**Default parameters using expressions**

```javascript
function createOrder(price, quantity = 1, discount = 0) {
  const total = price * quantity;

  return total - discount;
}

console.log(createOrder(1000, 2, 100));
```

# 🗁 Rest Parameters

Rest parameters collect multiple arguments into a single array.

The rest parameter uses three dots (`...`) and must be the final parameter in the function definition.

```javascript
function sum(...numbers) {
  return numbers.reduce((total, number) => total + number, 0);
}

console.log(sum(10, 20));
console.log(sum(10, 20, 30, 40));
```

**Combining regular and rest parameters**

```javascript
function calculateTotal(discount, ...prices) {
  const subtotal = prices.reduce(
    (total, price) => total + price,
    0
  );

  return subtotal - discount;
}

console.log(calculateTotal(100, 500, 300, 200));
```

**Rest parameters with arrow functions**

```javascript
const multiply = (...numbers) => {
  return numbers.reduce((result, number) => result * number, 1);
};

console.log(multiply(2, 3, 4));
```

Rest parameters are different from the legacy `arguments` object. Rest parameters are real arrays and are available in both regular and arrow functions.

# 🗁 The Arguments Object

Regular functions have access to an `arguments` object containing the arguments passed to the function.

```javascript
function showArguments() {
  console.log(arguments);
}

showArguments("Muhammad", 30, "Developer");
```

It can be used to access arguments by index.

```javascript
function sum() {
  let total = 0;

  for (let i = 0; i < arguments.length; i++) {
    total += arguments[i];
  }

  return total;
}

console.log(sum(10, 20, 30));
```

Important characteristics:

* `arguments` is array-like but is not a real array.
* It is available in regular functions.
* Arrow functions do not have their own `arguments` object.
* Rest parameters are generally preferred for collecting variable numbers of arguments.

# 🗁 Spread Syntax in Function Calls

Spread syntax expands an iterable into individual arguments when calling a function.

```javascript
function add(a, b, c) {
  return a + b + c;
}

const numbers = [10, 20, 30];

console.log(add(...numbers));
```

It can also be used with strings and other iterables.

```javascript
function displayCharacters(a, b, c) {
  console.log(a, b, c);
}

displayCharacters(..."ABC");
```

Spread syntax is especially useful when passing array elements to functions.

```javascript
const numbers = [10, 20, 30, 40];

console.log(Math.max(...numbers));
console.log(Math.min(...numbers));
```

# 🗁 Callback Functions

A callback is a function passed as an argument to another function so that it can be executed later.

```javascript
function greet(name, callback) {
  console.log(`Hello, ${name}!`);

  callback();
}

function showMessage() {
  console.log("Welcome!");
}

greet("Muhammad", showMessage);
```

Callbacks are widely used in event handling, array methods, asynchronous operations, and APIs.

**Anonymous callback**

```javascript
function processUser(name, callback) {
  callback(name);
}

processUser("Muhammad", function (name) {
  console.log(`Processing ${name}`);
});
```

**Arrow function callback**

```javascript
function processUser(name, callback) {
  callback(name);
}

processUser("Muhammad", (name) => {
  console.log(`Welcome, ${name}!`);
});
```

**Callback with array methods**

```javascript
const numbers = [1, 2, 3, 4, 5];

const doubled = numbers.map((number) => number * 2);

console.log(doubled);
```

The function passed to `map()` is a callback. It runs for each element.

# 🗁 Higher-Order Functions

A higher-order function is a function that accepts another function as an argument, returns a function, or does both.

**Accepting a function as an argument**

```javascript
function calculate(a, b, operation) {
  return operation(a, b);
}

const add = (a, b) => a + b;
const multiply = (a, b) => a * b;

console.log(calculate(10, 5, add));
console.log(calculate(10, 5, multiply));
```

**Returning a function**

```javascript
function createMultiplier(multiplier) {
  return function (number) {
    return number * multiplier;
  };
}

const double = createMultiplier(2);
const triple = createMultiplier(3);

console.log(double(10));
console.log(triple(10));
```

Higher-order functions help create reusable and composable logic.

# 🗁 Immediately Invoked Function Expressions

An Immediately Invoked Function Expression (IIFE) is a function expression that executes immediately after it is defined.

```javascript
(function () {
  console.log("IIFE executed!");
})();
```

An IIFE can also be written using an arrow function.

```javascript
(() => {
  console.log("Arrow IIFE executed!");
})();
```

**IIFE with parameters**

```javascript
(function (name) {
  console.log(`Hello, ${name}!`);
})("Muhammad");
```

**IIFE with a return value**

```javascript
const result = (function (a, b) {
  return a + b;
})(10, 20);

console.log(result);
```

IIFEs were historically used to create private scopes before JavaScript introduced modern module systems and block-scoped declarations.

# 🗁 Anonymous Functions

An anonymous function is a function without an explicit name.

```javascript
const greet = function () {
  console.log("Hello!");
};

greet();
```

Anonymous functions are commonly used as callbacks.

```javascript
setTimeout(function () {
  console.log("Executed after one second");
}, 1000);
```

Arrow functions are also commonly used for anonymous callbacks.

```javascript
setTimeout(() => {
  console.log("Executed after one second");
}, 1000);
```

# 🗁 Named Functions

Named functions have an explicit name that can improve debugging, stack traces, and recursive calls.

```javascript
function calculateTotal(price, quantity) {
  return price * quantity;
}

console.log(calculateTotal(1000, 2));
```

A named function expression can be useful when a function needs to refer to itself.

```javascript
const factorial = function calculateFactorial(number) {
  if (number <= 1) {
    return 1;
  }

  return number * calculateFactorial(number - 1);
};

console.log(factorial(5));
```

# 🗁 Recursive Functions

A recursive function calls itself to solve a problem by breaking it into smaller subproblems.

Every recursive function should have a base case that stops further recursive calls.

**Factorial**

```javascript
function factorial(number) {
  if (number <= 1) {
    return 1;
  }

  return number * factorial(number - 1);
}

console.log(factorial(5)); // 120
```

The calculation follows this structure:

```text
factorial(5)
  5 * factorial(4)
      4 * factorial(3)
          3 * factorial(2)
              2 * factorial(1)
                  1
```

**Fibonacci sequence**

```javascript
function fibonacci(number) {
  if (number <= 1) {
    return number;
  }

  return fibonacci(number - 1) + fibonacci(number - 2);
}

console.log(fibonacci(6));
```

This simple recursive implementation repeats calculations and becomes inefficient for larger inputs.

**Sum of array values**

```javascript
function sumArray(numbers) {
  if (numbers.length === 0) {
    return 0;
  }

  return numbers[0] + sumArray(numbers.slice(1));
}

console.log(sumArray([10, 20, 30, 40]));
```

Recursive solutions can be elegant, but excessive recursion may cause a stack overflow. Iterative approaches are often more efficient for large inputs.

# 🗁 Function Scope

Scope determines where variables and functions can be accessed.

JavaScript has global scope, function scope, and block scope.

**Global scope**

A variable declared outside functions and blocks may be accessible throughout its containing global scope.

```javascript
const appName = "My Application";

function showAppName() {
  console.log(appName);
}

showAppName();
```

**Function scope**

Variables declared inside a function are available within that function and its nested scopes.

```javascript
function greet() {
  const message = "Hello!";

  console.log(message);
}

greet();

// console.log(message); // ReferenceError
```

**Block scope**

Variables declared with `let` and `const` are restricted to their enclosing block.

```javascript
function checkAge(age) {
  if (age >= 18) {
    const status = "Adult";

    console.log(status);
  }

  // console.log(status); // ReferenceError
}

checkAge(25);
```

The `var` keyword does not provide block scope.

```javascript
function example() {
  if (true) {
    var message = "Hello";
  }

  console.log(message);
}

example();
```

Prefer `const` and `let` for predictable variable scoping.

# 🗁 Lexical Scope

Lexical scope means that a function can access variables from the scope in which it was defined.

```javascript
const message = "Hello";

function outer() {
  const name = "Muhammad";

  function inner() {
    console.log(message);
    console.log(name);
  }

  inner();
}

outer();
```

The inner function can access variables from its own scope and the surrounding lexical scopes.

This behavior is the foundation of closures.

# 🗁 Closures

A closure occurs when a function retains access to variables from its lexical scope even after the outer function has finished executing.

```javascript
function createCounter() {
  let count = 0;

  return function () {
    count++;

    return count;
  };
}

const counter = createCounter();

console.log(counter());
console.log(counter());
console.log(counter());
```

The returned function retains access to the `count` variable.

**Multiple independent closures**

```javascript
function createCounter() {
  let count = 0;

  return function () {
    return ++count;
  };
}

const firstCounter = createCounter();
const secondCounter = createCounter();

console.log(firstCounter());  // 1
console.log(firstCounter());  // 2

console.log(secondCounter()); // 1
console.log(secondCounter()); // 2
```

Each call to `createCounter()` creates a separate lexical environment.

**Private variables using closures**

```javascript
function createBankAccount(initialBalance) {
  let balance = initialBalance;

  return {
    deposit(amount) {
      balance += amount;

      return balance;
    },

    withdraw(amount) {
      if (amount > balance) {
        return "Insufficient balance";
      }

      balance -= amount;

      return balance;
    },

    getBalance() {
      return balance;
    }
  };
}

const account = createBankAccount(1000);

console.log(account.deposit(500));
console.log(account.withdraw(200));
console.log(account.getBalance());
```

The `balance` variable cannot be accessed directly from outside the closure.

Closures are useful for private state, function factories, event handlers, and maintaining state between function calls.

# 🗁 The this Keyword in Functions

The value of `this` depends on how a function is called.

**Global context**

In a classic browser script, a regular function called without an explicit receiver may have `this` referring to the global object in non-strict mode. In strict mode, it is `undefined`.

```javascript
function showThis() {
  console.log(this);
}

showThis();
```

The exact behavior depends on the execution environment and strict-mode context.

**Object method**

When a regular function is called as an object method, `this` refers to the object used for the call.

```javascript
const user = {
  name: "Muhammad",

  greet() {
    console.log(`Hello, ${this.name}!`);
  }
};

user.greet();
```

**Arrow function**

Arrow functions do not have their own `this`. They capture it lexically from the surrounding scope.

```javascript
const user = {
  name: "Muhammad",

  greet() {
    const showName = () => {
      console.log(this.name);
    };

    showName();
  }
};

user.greet();
```

# 🗁 call(), apply(), and bind()

These methods allow explicit control over the `this` value of regular functions.

**call()**

`call()` invokes a function with a specified `this` value and individual arguments.

```javascript
function greet(message) {
  console.log(`${message}, ${this.name}!`);
}

const user = {
  name: "Muhammad"
};

greet.call(user, "Hello");
```

**apply()**

`apply()` works similarly to `call()`, but accepts arguments as an array or array-like value.

```javascript
function introduce(role, country) {
  console.log(
    `${this.name} is a ${role} from ${country}.`
  );
}

const user = {
  name: "Muhammad"
};

introduce.apply(user, ["Software Engineer", "Bangladesh"]);
```

**bind()**

`bind()` returns a new function with a permanently bound `this` value.

```javascript
function greet() {
  console.log(`Hello, ${this.name}!`);
}

const user = {
  name: "Muhammad"
};

const greetUser = greet.bind(user);

greetUser();
```

**Comparison**

| Method | Behavior | Arguments |
|---|---|---|
| `call()` | Invokes the function immediately | Individual arguments |
| `apply()` | Invokes the function immediately | Array or array-like arguments |
| `bind()` | Returns a new bound function | Individual arguments, optionally partially applied |

These methods do not change the behavior of an arrow function's lexical `this`.

# 🗁 Function Hoisting

Function declarations are hoisted, allowing them to be called before their declaration.

```javascript
greet();

function greet() {
  console.log("Hello!");
}
```

Function expressions behave differently because the variable declaration and function initialization are separate.

```javascript
// greet(); // TypeError or ReferenceError depending on declaration

const greet = function () {
  console.log("Hello!");
};
```

With `var`, the variable declaration is hoisted and initialized with `undefined`, but the assigned function expression is not initialized until execution reaches the assignment.

```javascript
console.log(typeof greet); // undefined

var greet = function () {
  console.log("Hello!");
};
```

With `let` and `const`, accessing the variable before initialization causes a `ReferenceError` because of the temporal dead zone.

```javascript
// console.log(greet); // ReferenceError

const greet = () => {
  console.log("Hello!");
};
```

# 🗁 Pure Functions

A pure function always produces the same output for the same input and does not cause observable side effects.

```javascript
function add(a, b) {
  return a + b;
}

console.log(add(10, 20));
console.log(add(10, 20));
```

The function depends only on its arguments and does not modify external state.

**Impure function**

```javascript
let total = 0;

function addToTotal(value) {
  total += value;

  return total;
}

console.log(addToTotal(10));
console.log(addToTotal(10));
```

The output depends on external mutable state.

**Pure function with arrays**

```javascript
function addItem(items, item) {
  return [...items, item];
}

const original = ["JavaScript", "TypeScript"];

const updated = addItem(original, "Node.js");

console.log(original);
console.log(updated);
```

Pure functions improve predictability, testing, debugging, and code reuse.

# 🗁 Function Composition

Function composition combines smaller functions to create a larger operation.

```javascript
const double = (number) => number * 2;

const addFive = (number) => number + 5;

const result = addFive(double(10));

console.log(result);
```

The output of `double()` becomes the input of `addFive()`.

**Reusable composition function**

```javascript
const compose = (f, g) => (value) => f(g(value));

const double = (number) => number * 2;
const addFive = (number) => number + 5;

const transform = compose(addFive, double);

console.log(transform(10));
```

Function composition helps create reusable transformations from small functions.

# 🗁 Currying

Currying transforms a function that accepts multiple arguments into a sequence of functions, each accepting one argument.

**Regular function**

```javascript
function add(a, b, c) {
  return a + b + c;
}

console.log(add(10, 20, 30));
```

**Curried function**

```javascript
function add(a) {
  return function (b) {
    return function (c) {
      return a + b + c;
    };
  };
}

console.log(add(10)(20)(30));
```

**Arrow function currying**

```javascript
const multiply = (a) => (b) => a * b;

const double = multiply(2);

console.log(double(10));
console.log(double(20));
```

Currying is useful for partial application, reusable configuration, and functional programming.

# 🗁 Partial Application

Partial application creates a new function by fixing some of the arguments of an existing function.

```javascript
function multiply(a, b) {
  return a * b;
}

function double(number) {
  return multiply(2, number);
}

console.log(double(10));
```

A reusable helper can create partially applied functions.

```javascript
function partial(fn, ...fixedArgs) {
  return (...remainingArgs) => {
    return fn(...fixedArgs, ...remainingArgs);
  };
}

function calculateTotal(price, quantity, discount) {
  return price * quantity - discount;
}

const calculateWithDiscount = partial(calculateTotal, 1000, 2);

console.log(calculateWithDiscount(200));
```

# 🗁 Generator Functions

Generator functions can pause execution and resume later. They are defined using the `function*` syntax and use `yield` to produce values.

```javascript
function* generateNumbers() {
  yield 1;
  yield 2;
  yield 3;
}

const numbers = generateNumbers();

console.log(numbers.next());
console.log(numbers.next());
console.log(numbers.next());
console.log(numbers.next());
```

Each call to `next()` resumes execution until the next `yield` or the function completes.

A generator returns an iterator. Each result contains:

* `value`: The yielded value.
* `done`: Whether the generator has completed.

**Iterating over a generator**

```javascript
function* generateNumbers() {
  yield 10;
  yield 20;
  yield 30;
}

for (const number of generateNumbers()) {
  console.log(number);
}
```

**Generator with parameters**

```javascript
function* generateSequence(start, end) {
  for (let number = start; number <= end; number++) {
    yield number;
  }
}

console.log([...generateSequence(1, 5)]);
```

Generators are useful for lazy iteration, custom iterators, and processing sequences without creating an entire array in advance.

# 🗁 Async Functions

An async function always returns a Promise.

```javascript
async function greet() {
  return "Hello, JavaScript!";
}

greet().then((message) => {
  console.log(message);
});
```

Even when an async function returns a normal value, JavaScript wraps the result in a fulfilled Promise.

**Using await**

The `await` keyword pauses execution inside an async function until a Promise settles.

```javascript
function getData() {
  return Promise.resolve("Data loaded");
}

async function displayData() {
  const result = await getData();

  console.log(result);
}

displayData();
```

**Handling errors**

Use `try...catch` to handle rejected Promises and errors inside async functions.

```javascript
async function getUser() {
  try {
    const response = await fetch("https://jsonplaceholder.typicode.com/users/1");

    if (!response.ok) {
      throw new Error(`HTTP error: ${response.status}`);
    }

    const user = await response.json();

    console.log(user);
  } catch (error) {
    console.error("Request failed:", error.message);
  }
}

getUser();
```

# 🗁 Function Parameters with Destructuring

Function parameters can use object or array destructuring.

**Object destructuring**

```javascript
function displayUser({ name, age, role }) {
  console.log(`${name} is ${age} years old.`);
  console.log(`Role: ${role}`);
}

const user = {
  name: "Muhammad",
  age: 30,
  role: "Software Engineer"
};

displayUser(user);
```

**Object destructuring with defaults**

```javascript
function createUser({
  name = "Guest",
  role = "User",
  isActive = true
} = {}) {
  return {
    name,
    role,
    isActive
  };
}

console.log(createUser());
console.log(createUser({ name: "Muhammad" }));
```

The default empty object allows the function to be called without an argument.

**Array destructuring**

```javascript
function displayCoordinates([x, y]) {
  console.log(`X: ${x}, Y: ${y}`);
}

displayCoordinates([10, 20]);
```

# 🗁 Function Validation

Functions can validate input before performing an operation.

```javascript
function calculateAge(birthYear) {
  if (!Number.isInteger(birthYear)) {
    throw new TypeError("Birth year must be an integer");
  }

  if (birthYear <= 0) {
    throw new RangeError("Birth year must be positive");
  }

  const currentYear = new Date().getFullYear();

  if (birthYear > currentYear) {
    throw new RangeError("Birth year cannot be in the future");
  }

  return currentYear - birthYear;
}

console.log(calculateAge(1995));
```

**Returning validation results**

```javascript
function validateEmail(email) {
  if (typeof email !== "string") {
    return {
      valid: false,
      message: "Email must be a string"
    };
  }

  const normalizedEmail = email.trim();

  if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(normalizedEmail)) {
    return {
      valid: false,
      message: "Invalid email format"
    };
  }

  return {
    valid: true,
    message: "Valid email format"
  };
}

console.log(validateEmail("user@example.com"));
```

This regular expression provides a basic format check, not complete email-address validation.

# 🗁 Functions as Object Methods

Functions can be stored as properties of objects.

```javascript
const calculator = {
  add(a, b) {
    return a + b;
  },

  subtract(a, b) {
    return a - b;
  },

  multiply(a, b) {
    return a * b;
  },

  divide(a, b) {
    if (b === 0) {
      throw new Error("Cannot divide by zero");
    }

    return a / b;
  }
};

console.log(calculator.add(10, 5));
console.log(calculator.subtract(10, 5));
console.log(calculator.multiply(10, 5));
console.log(calculator.divide(10, 5));
```

Methods are useful for grouping related operations with the data they operate on.

# 🗁 Functions Inside Arrays

Functions can be stored in arrays and called through their indexes.

```javascript
const operations = [
  (a, b) => a + b,
  (a, b) => a - b,
  (a, b) => a * b
];

console.log(operations[0](10, 5));
console.log(operations[1](10, 5));
console.log(operations[2](10, 5));
```

**Selecting a function dynamically**

```javascript
const operations = {
  add: (a, b) => a + b,
  subtract: (a, b) => a - b,
  multiply: (a, b) => a * b
};

function calculate(operation, a, b) {
  const selectedOperation = operations[operation];

  if (typeof selectedOperation !== "function") {
    throw new Error("Unsupported operation");
  }

  return selectedOperation(a, b);
}

console.log(calculate("add", 10, 5));
console.log(calculate("multiply", 10, 5));
```

# 🗁 Function Properties and Methods

Functions are objects and can have properties and methods.

**name property**

The `name` property returns the function's inferred or declared name.

```javascript
function greet() {
  console.log("Hello!");
}

const welcome = function () {};

console.log(greet.name);
console.log(welcome.name);
```

**length property**

The `length` property returns the number of parameters before the first rest parameter, excluding parameters after the first parameter with a default value.

```javascript
function calculate(a, b, c = 0, ...rest) {}

console.log(calculate.length); // 2
```

**toString()**

The `toString()` method returns a source-code representation of the function.

```javascript
function greet() {
  return "Hello!";
}

console.log(greet.toString());
```

Its output is intended for inspection, not as a reliable way to serialize or recreate functions.

# 🗁 Function Types Comparison

| Function type | Syntax | Key characteristics |
|---|---|---|
| Function declaration | `function greet() {}` | Named declaration and hoisted |
| Function expression | `const greet = function () {}` | Assigned to a variable |
| Named function expression | `const greet = function named() {}` | Internal function name |
| Arrow function | `const greet = () => {}` | Lexical `this`, concise syntax |
| Anonymous function | `function () {}` | No explicit function name |
| IIFE | `(function () {})()` | Executes immediately |
| Generator function | `function* generate() {}` | Produces values through `yield` |
| Async function | `async function getData() {}` | Always returns a Promise |
| Method | `greet() {}` | Function defined as an object method |

# 🗁 Common Function Mistakes

* Forgetting to call a function using parentheses.
* Confusing parameters with arguments.
* Forgetting to return a value when one is expected.
* Using `console.log()` instead of `return` when a function's result must be reused.
* Calling a function expression before its initialization.
* Forgetting that arrow functions do not have their own `this`.
* Using `arguments` inside an arrow function.
* Placing a rest parameter before another parameter.
* Forgetting the base case in a recursive function.
* Accidentally creating infinite recursion.
* Modifying external variables when a pure function is expected.
* Forgetting that closures retain references to variables in their lexical environment.
* Assuming `bind()` immediately executes a function.
* Forgetting that async functions always return Promises.
* Forgetting to handle rejected Promises.
* Returning an object literal from an arrow function without parentheses.
* Using a callback's result before an asynchronous callback has completed.

# 🗁 Best Practices

* Keep functions focused on a single responsibility.
* Use descriptive function names that communicate their purpose.
* Prefer `const` for function expressions that are not reassigned.
* Use function declarations for reusable named operations when appropriate.
* Prefer arrow functions for concise callbacks and functions that need lexical `this`.
* Use regular functions for object methods that need their own `this`.
* Prefer default parameters over manual fallback checks when appropriate.
* Use rest parameters instead of the legacy `arguments` object.
* Return values instead of relying unnecessarily on global variables.
* Validate function inputs when they affect correctness.
* Avoid excessive parameters; use an options object for complex configurations.
* Keep recursive functions protected by clear base cases.
* Prefer pure functions for predictable business logic.
* Handle asynchronous errors explicitly.
* Avoid deeply nested callbacks when Promises or async/await provide clearer control flow.
* Avoid unnecessary side effects and hidden dependencies.
* Write small functions that are easy to test and reuse.

# 🗁 Quick Reference

| Operation | Syntax |
|---|---|
| Declare a function | `function greet() {}` |
| Function expression | `const greet = function () {}` |
| Arrow function | `const greet = () => {}` |
| Call a function | `greet()` |
| Return a value | `return value` |
| Default parameter | `function greet(name = "Guest") {}` |
| Rest parameter | `function sum(...numbers) {}` |
| Spread arguments | `sum(...numbers)` |
| Callback | `setTimeout(() => {}, 1000)` |
| IIFE | `(function () {})()` |
| Recursive function | `function factorial(n) {}` |
| Closure | `function outer() { return function inner() {} }` |
| Async function | `async function getData() {}` |
| Await a Promise | `const result = await getData()` |
| Bind `this` | `greet.bind(user)` |
| Call with `this` | `greet.call(user)` |
| Apply with `this` | `greet.apply(user, args)` |
| Generator function | `function* generate() {}` |
| Yield a value | `yield value` |
| Function name | `greet.name` |
| Parameter count | `greet.length` |

# 🗁 Further Reading

* [MDN: Functions](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Functions)
* [MDN: Function](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function)
* [MDN: Function Expressions](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/function)
* [MDN: Arrow Functions](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/Arrow_functions)
* [MDN: Default Parameters](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/Default_parameters)
* [MDN: Rest Parameters](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/rest_parameters)
* [MDN: Closures](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Closures)
* [MDN: Callbacks](https://developer.mozilla.org/en-US/docs/Glossary/Callback_function)
* [MDN: Recursion](https://developer.mozilla.org/en-US/docs/Glossary/Recursion)
* [MDN: Generator Functions](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/function*)
* [MDN: Async Functions](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/async_function)
* [MDN: Function.prototype.call()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function/call)
* [MDN: Function.prototype.apply()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function/apply)
* [MDN: Function.prototype.bind()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function/bind)

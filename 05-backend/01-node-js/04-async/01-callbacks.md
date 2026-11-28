# Node.js Callbacks

Callbacks are one of the fundamental mechanisms for handling asynchronous operations in JavaScript and Node.js.

A callback is a function passed as an argument to another function so that it can be executed later.

Node.js uses callbacks extensively for asynchronous operations such as:

* Reading and writing files.
* Handling network requests.
* Executing database queries.
* Processing events.
* Performing background operations.
* Handling timers.
* Communicating with external services.

Understanding callbacks is essential before learning Promises and async/await.

# 🗁 What Is a Callback?

A callback is a function that is passed to another function as an argument.

The receiving function decides when to execute it.

Example:

```javascript
function greet(name, callback) {
  console.log(`Hello, ${name}`);

  callback();
}

function sayGoodbye() {
  console.log("Goodbye!");
}

greet("John", sayGoodbye);
```

Output:

```text
Hello, John
Goodbye!
```

Here:

* `greet()` receives two arguments.
* `name` contains the user's name.
* `callback` references the `sayGoodbye()` function.
* `greet()` executes the callback after printing the greeting.

The callback does not execute when it is passed. It executes when the receiving function calls it.

# 🗁 Why Callbacks Are Important

JavaScript executes synchronous code sequentially.

However, many operations take time to complete.

Examples include:

* Reading files from disk.
* Waiting for a network response.
* Querying a database.
* Waiting for a timer.
* Receiving data from a socket.

Blocking the application while waiting for these operations would reduce its ability to handle other work.

Node.js uses asynchronous APIs and callbacks to notify applications when operations complete.

Example:

```javascript
import { readFile } from "node:fs";

readFile("message.txt", "utf8", (error, data) => {
  if (error) {
    console.error(error);
    return;
  }

  console.log(data);
});

console.log("File reading started");
```

Possible output:

```text
File reading started
Contents of message.txt
```

The file-reading operation is asynchronous.

Node.js can continue executing other JavaScript code while the filesystem operation is in progress.

When the operation completes, its callback is scheduled for execution.

# 🗁 Synchronous Callbacks

A synchronous callback executes immediately during the execution of the function that receives it.

Example:

```javascript
function processUser(callback) {
  console.log("Processing user");

  callback();

  console.log("Processing completed");
}

processUser(() => {
  console.log("User processed");
});
```

Output:

```text
Processing user
User processed
Processing completed
```

The callback executes before `processUser()` returns.

Common examples of synchronous callback execution include:

* `Array.prototype.map()`
* `Array.prototype.filter()`
* `Array.prototype.forEach()`
* `Array.prototype.reduce()`

Example:

```javascript
const numbers = [1, 2, 3];

const doubled = numbers.map((number) => {
  return number * 2;
});

console.log(doubled);
```

Output:

```text
[2, 4, 6]
```

The callback passed to `map()` executes synchronously for each array element.

# 🗁 Asynchronous Callbacks

An asynchronous callback executes later, after an asynchronous operation completes or an event occurs.

Example:

```javascript
console.log("Start");

setTimeout(() => {
  console.log("Callback executed");
}, 1000);

console.log("End");
```

Output:

```text
Start
End
Callback executed
```

The timer callback executes after the specified delay has elapsed and the event loop can schedule it.

The delay is a minimum scheduling threshold, not a guarantee that the callback executes at exactly that time.

# 🗁 Callback Functions in Node.js

Node.js provides many asynchronous APIs that accept callbacks.

For example:

**Filesystem**

```javascript
import { readFile } from "node:fs";

readFile("message.txt", "utf8", (error, data) => {
  if (error) {
    console.error(error.message);
    return;
  }

  console.log(data);
});
```

**Timers**

```javascript
setTimeout(() => {
  console.log("Timer completed");
}, 1000);
```

**HTTP Server**

```javascript
import http from "node:http";

const server = http.createServer((request, response) => {
  response.end("Hello from Node.js");
});

server.listen(3000);
```

The callback passed to `createServer()` executes whenever the server receives a request.

# 🗁 Error-First Callbacks

Node.js traditionally uses a callback convention called the error-first callback pattern.

The first callback argument represents an error.

The second argument usually contains the successful result.

General structure:

```javascript
function operation(callback) {
  // Perform operation

  callback(error, result);
}
```

The convention is:

* If the operation fails, provide an error as the first argument.
* If the operation succeeds, provide `null` as the first argument and the result as the second argument.

Example:

```javascript
function divide(a, b, callback) {
  if (b === 0) {
    callback(new Error("Division by zero"));
    return;
  }

  callback(null, a / b);
}

divide(10, 2, (error, result) => {
  if (error) {
    console.error(error.message);
    return;
  }

  console.log(result);
});
```

Output:

```text
5
```

Error-first callbacks make error handling consistent across many Node.js APIs.

# 🗁 Handling Callback Errors

Always check the error argument before accessing the result.

Example:

```javascript
import { readFile } from "node:fs";

readFile("missing.txt", "utf8", (error, data) => {
  if (error) {
    console.error("Unable to read file:", error.message);
    return;
  }

  console.log(data);
});
```

If the file does not exist or cannot be read, the callback receives an error.

Returning after handling the error prevents the success path from executing.

A common mistake is ignoring the error argument.

Incorrect:

```javascript
readFile("message.txt", "utf8", (error, data) => {
  console.log(data);
});
```

Correct:

```javascript
readFile("message.txt", "utf8", (error, data) => {
  if (error) {
    console.error(error);
    return;
  }

  console.log(data);
});
```

# 🗁 Creating Custom Callback-Based Functions

You can design your own asynchronous functions that accept callbacks.

Example:

```javascript
function getUser(userId, callback) {
  setTimeout(() => {
    const user = {
      id: userId,
      name: "John",
    };

    callback(null, user);
  }, 1000);
}

getUser(1, (error, user) => {
  if (error) {
    console.error(error.message);
    return;
  }

  console.log(user);
});
```

Output after the timer completes:

```text
{
  id: 1,
  name: 'John'
}
```

The function simulates an asynchronous operation and invokes the callback when the result becomes available.

# 🗁 Asynchronous Operations with Multiple Callbacks

Some asynchronous APIs accept multiple callbacks for different events.

For example, a network operation may have separate callbacks for:

* Successful completion.
* Errors.
* Connection closure.
* Incoming data.

Example using a Node.js HTTP server:

```javascript
import http from "node:http";

const server = http.createServer((request, response) => {
  console.log("Request received");

  response.end("Request completed");
});

server.listen(3000, () => {
  console.log("Server listening on port 3000");
});
```

The first callback handles incoming requests.

The callback passed to `listen()` executes when the server starts listening.

Different callbacks represent different lifecycle events.

# 🗁 Callback Return Values

A callback's return value is not automatically returned by the function that invokes it.

Example:

```javascript
function calculate(callback) {
  callback();

  return 100;
}

const result = calculate(() => {
  return 50;
});

console.log(result);
```

Output:

```text
100
```

The callback returns `50`, but `calculate()` does not use that return value.

If the receiving function needs the callback's result, it must explicitly capture and return it.

Example:

```javascript
function calculate(callback) {
  return callback();
}

const result = calculate(() => {
  return 50;
});

console.log(result);
```

Output:

```text
50
```

For asynchronous callbacks, returning a value from the callback does not make it available to the surrounding synchronous code.

This is one reason Promises are useful for representing asynchronous results.

# 🗁 Callback Hell

Callback hell occurs when multiple asynchronous operations are nested inside one another.

This can make code difficult to read, maintain, and debug.

Example:

```javascript
getUser(1, (error, user) => {
  if (error) {
    console.error(error);
    return;
  }

  getOrders(user.id, (error, orders) => {
    if (error) {
      console.error(error);
      return;
    }

    getOrderDetails(orders[0].id, (error, details) => {
      if (error) {
        console.error(error);
        return;
      }

      console.log(details);
    });
  });
});
```

Each asynchronous operation depends on the result of the previous operation.

As the number of dependent operations increases, the nesting becomes harder to manage.

This is commonly called the pyramid of doom.

# 🗁 Problems with Callback Hell

Callback-heavy code can introduce several problems:

* Deeply nested functions.
* Difficult error propagation.
* Repeated error-handling logic.
* Complex control flow.
* Difficult testing.
* Difficult code reuse.
* Increased maintenance costs.

Callbacks themselves are not inherently bad.

The problem is poorly structured asynchronous control flow.

Small event handlers and straightforward asynchronous operations can still be expressed effectively with callbacks.

# 🗁 Avoiding Callback Hell

Several techniques can improve callback-based code.

**Extract Functions**

Move nested operations into separate named functions.

```javascript
function handleUser(error, user) {
  if (error) {
    console.error(error);
    return;
  }

  getOrders(user.id, handleOrders);
}

function handleOrders(error, orders) {
  if (error) {
    console.error(error);
    return;
  }

  getOrderDetails(orders[0].id, handleDetails);
}

function handleDetails(error, details) {
  if (error) {
    console.error(error);
    return;
  }

  console.log(details);
}

getUser(1, handleUser);
```

This reduces indentation and separates responsibilities.

**Use Early Returns**

Handle errors immediately instead of nesting success logic inside multiple conditional blocks.

```javascript
function handleResult(error, result) {
  if (error) {
    console.error(error);
    return;
  }

  console.log(result);
}
```

**Use Promises**

Promises provide a structured way to represent asynchronous completion and errors.

**Use async/await**

Async/await makes sequential asynchronous code easier to read.

Promises and async/await are covered in the upcoming sections.

# 🗁 Callback Functions and the Event Loop

Asynchronous callbacks are connected to the Node.js event loop.

Consider:

```javascript
console.log("Start");

setTimeout(() => {
  console.log("Timer callback");
}, 0);

console.log("End");
```

Output:

```text
Start
End
Timer callback
```

The timer callback does not interrupt the current synchronous execution.

It becomes eligible to execute after the timer threshold has passed and the event loop reaches an appropriate scheduling point.

The event loop coordinates the execution of callbacks associated with timers, I/O, and other asynchronous operations.

Understanding the event loop helps explain why asynchronous callbacks execute when they do.

# 🗁 Callback Queue and Microtasks

Not all callbacks use the same scheduling mechanism.

Node.js has different event-loop phases and scheduling queues.

Two important mechanisms are:

* The `process.nextTick()` queue.
* The Promise microtask queue.

Example:

```javascript
console.log("Start");

setTimeout(() => {
  console.log("Timer");
}, 0);

setImmediate(() => {
  console.log("Immediate");
});

process.nextTick(() => {
  console.log("Next tick");
});

Promise.resolve().then(() => {
  console.log("Promise");
});

console.log("End");
```

The synchronous output is:

```text
Start
End
```

The `process.nextTick()` callback and Promise reaction are processed before the event loop continues to the next phase.

The relative ordering of `setTimeout(..., 0)` and `setImmediate()` can depend on the execution context and event-loop timing.

Do not assume a universal ordering between those two callbacks.

# 🗁 Callback-Based File Operations

The filesystem module provides callback-based asynchronous operations.

Example:

```javascript
import { writeFile, readFile } from "node:fs";

writeFile(
  "message.txt",
  "Hello Node.js",
  (error) => {
    if (error) {
      console.error("Write failed:", error.message);
      return;
    }

    console.log("File written successfully");

    readFile("message.txt", "utf8", (error, data) => {
      if (error) {
        console.error("Read failed:", error.message);
        return;
      }

      console.log("File content:", data);
    });
  }
);
```

The second operation begins after the first operation completes successfully.

This example also demonstrates how nested callbacks can appear when operations depend on each other.

# 🗁 Callback-Based HTTP Operations

Node.js HTTP APIs use callbacks for request handling and lifecycle events.

Example:

```javascript
import http from "node:http";

const server = http.createServer((request, response) => {
  response.writeHead(200, {
    "Content-Type": "application/json",
  });

  response.end(
    JSON.stringify({
      message: "Hello from Node.js",
    })
  );
});

server.listen(3000, () => {
  console.log("Server started");
});
```

The request callback executes whenever an HTTP request arrives.

The `listen()` callback executes after the server starts listening.

# 🗁 Callback Composition

Callback composition means combining multiple callback-based operations into a reusable structure.

A simple example is creating a reusable function that accepts another callback.

```javascript
function processData(data, callback) {
  const result = data.toUpperCase();

  callback(null, result);
}

processData("node.js", (error, result) => {
  if (error) {
    console.error(error);
    return;
  }

  console.log(result);
});
```

Output:

```text
NODE.JS
```

For larger applications, callback composition can help separate data processing from asynchronous execution.

However, dependent asynchronous workflows are often easier to express using Promises.

# 🗁 One-Time Callbacks

Some callbacks should execute only once.

For example, an operation may produce either a successful result or an error.

The callback should not be invoked multiple times.

Example:

```javascript
function once(callback) {
  let called = false;

  return (...args) => {
    if (called) {
      return;
    }

    called = true;

    callback(...args);
  };
}

const complete = once((message) => {
  console.log(message);
});

complete("Completed");

complete("Completed again");
```

Output:

```text
Completed
```

This pattern can prevent accidental duplicate callback execution.

It is especially useful when coordinating multiple event sources that may attempt to complete the same operation.

# 🗁 Error Handling Limitations

A `try...catch` block around an asynchronous callback registration does not automatically catch errors thrown later inside the callback.

Example:

```javascript
try {
  setTimeout(() => {
    throw new Error("Something went wrong");
  }, 1000);
} catch (error) {
  console.error(error.message);
}
```

The `try...catch` block does not catch the error because the callback executes later, after the synchronous `try` block has finished.

Handle asynchronous callback errors within the callback's own execution context.

Example:

```javascript
setTimeout(() => {
  try {
    throw new Error("Something went wrong");
  } catch (error) {
    console.error(error.message);
  }
}, 1000);
```

For callback-based APIs, follow the error-handling contract of the specific API.

Do not assume that every callback uses the same error-first convention. Some APIs use event listeners, multiple arguments, or separate success and failure events.

# 🗁 When to Use Callbacks

Callbacks remain useful in several situations.

* Event listeners.
* Stream events.
* HTTP request handlers.
* Simple asynchronous operations.
* APIs designed around callback conventions.
* Array iteration methods.
* Timer functions.
* Integration with older Node.js libraries.

Callbacks are especially appropriate when the API naturally represents an event or a one-time notification.

# 🗁 Callbacks vs Promises

Callbacks and Promises both support asynchronous programming, but they represent asynchronous work differently.

| Feature | Callbacks | Promises |
| --- | --- | --- |
| Result delivery | Function invocation | Promise settlement |
| Error handling | Often error-first argument | `.catch()` |
| Chaining | Manual nesting or composition | `.then()` chaining |
| Sequential operations | Can become nested | Easier to compose |
| Multiple operations | Requires coordination | `Promise.all()` and related methods |
| Syntax | Callback functions | Promise methods |
| Async/await | Not directly supported | Natively supported |

Example using a callback:

```javascript
readFile("message.txt", "utf8", (error, data) => {
  if (error) {
    console.error(error);
    return;
  }

  console.log(data);
});
```

Example using a Promise-based filesystem API:

```javascript
import { readFile } from "node:fs/promises";

try {
  const data = await readFile("message.txt", "utf8");

  console.log(data);
} catch (error) {
  console.error(error.message);
}
```

Promises provide a more composable abstraction for asynchronous operations.

# 🗁 Best Practices

* Use descriptive callback names when logic becomes complex.
* Follow the error-first convention when designing Node.js-style callback APIs.
* Check errors before accessing results.
* Use early returns to reduce nesting.
* Avoid deeply nested callback structures.
* Extract reusable callback functions.
* Ensure one-time completion callbacks are not accidentally invoked multiple times.
* Understand whether an API invokes callbacks synchronously or asynchronously.
* Handle errors inside the callback's execution context.
* Prefer Promises for complex sequential asynchronous workflows.
* Use async/await when it improves readability.
* Follow the callback contract of the specific Node.js API or library.

# 🗁 Practical Exercises

* Create a function that accepts a callback.
* Execute a synchronous callback.
* Execute an asynchronous callback using `setTimeout()`.
* Create a custom error-first callback function.
* Implement a callback-based division operation.
* Read a file using `node:fs`.
* Write a file using `node:fs`.
* Handle filesystem errors correctly.
* Create an HTTP server with a request callback.
* Build a callback-based user lookup function.
* Chain two asynchronous operations.
* Refactor nested callbacks into named functions.
* Implement a one-time callback utility.
* Compare synchronous and asynchronous callback execution.
* Demonstrate why an outer `try...catch` cannot catch an error thrown later inside a callback.
* Convert a callback-based function into a Promise-based function.

# 🗁 Key Takeaways

* A callback is a function passed to another function for later execution.
* Callbacks can execute synchronously or asynchronously.
* Node.js uses callbacks extensively in its asynchronous APIs.
* Error-first callbacks conventionally receive an error as their first argument.
* Callback return values are not automatically returned by the receiving function.
* Callback hell occurs when asynchronous operations become deeply nested.
* Early returns and named functions improve callback readability.
* Asynchronous callbacks are coordinated through the event loop.
* Different callbacks may be scheduled through different event-loop mechanisms.
* Errors thrown asynchronously are not automatically caught by an earlier synchronous `try...catch`.
* Callbacks remain important for events, streams, and many Node.js APIs.
* Promises provide a more composable approach to complex asynchronous workflows.

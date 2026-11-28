# Node.js Async/Await

Async/await is modern JavaScript syntax for working with asynchronous operations.

It is built on top of Promises and provides a cleaner way to write asynchronous code.

Instead of chaining multiple `.then()` and `.catch()` calls, async/await allows asynchronous workflows to be written in a style that resembles synchronous code.

Node.js developers use async/await extensively when working with:

* Filesystem operations.
* HTTP requests.
* Database queries.
* Authentication and authorization.
* Background jobs.
* External APIs.
* Multiple concurrent operations.
* Application initialization and shutdown.

Understanding async/await is essential for building maintainable Node.js applications.

# 🗁 What Is Async/Await?

Async/await consists of two JavaScript keywords:

* `async`: Declares an asynchronous function.
* `await`: Pauses execution within an async function until a Promise settles.

Example:

```javascript
async function getData() {
  return "Hello Node.js";
}

const result = await getData();

console.log(result);
```

Output:

```text
Hello Node.js
```

Although the function returns a string in its source code, calling an async function always returns a Promise.

Conceptually, the function behaves like this:

```javascript
function getData() {
  return Promise.resolve("Hello Node.js");
}
```

Async/await does not replace Promises. It provides a more convenient syntax for consuming them.

# 🗁 Understanding async

The `async` keyword is used before a function declaration or function expression.

Example:

```javascript
async function getUser() {
  return {
    id: 1,
    name: "John",
  };
}
```

Calling this function returns a Promise.

```javascript
const result = getUser();

console.log(result);
```

The result is a Promise that fulfills with the returned user object.

To access the actual value, use `.then()` or `await`.

```javascript
const user = await getUser();

console.log(user);
```

# 🗁 Async Function Return Values

An async function automatically wraps its returned value in a fulfilled Promise.

Example:

```javascript
async function getMessage() {
  return "Operation completed";
}

getMessage().then((message) => {
  console.log(message);
});
```

Output:

```text
Operation completed
```

Returning a Promise from an async function causes the function's returned Promise to adopt that Promise's eventual state.

Example:

```javascript
async function getUser() {
  return Promise.resolve({
    id: 1,
    name: "John",
  });
}

const user = await getUser();

console.log(user);
```

The caller receives the resolved user object.

# 🗁 Async Function Expressions

Async functions can also be assigned to variables.

Example:

```javascript
const getProducts = async function () {
  return ["Laptop", "Keyboard", "Mouse"];
};

const products = await getProducts();

console.log(products);
```

# 🗁 Async Arrow Functions

Arrow functions can also be asynchronous.

Example:

```javascript
const getOrders = async () => {
  return [
    { id: 1, total: 100 },
    { id: 2, total: 200 },
  ];
};

const orders = await getOrders();

console.log(orders);
```

Async arrow functions are commonly used in route handlers, callbacks, and service methods.

# 🗁 Understanding await

The `await` keyword waits for a Promise to settle.

If the Promise fulfills, `await` evaluates to its fulfillment value.

Example:

```javascript
async function getUser() {
  return Promise.resolve({
    id: 1,
    name: "John",
  });
}

async function main() {
  const user = await getUser();

  console.log(user);
}

main();
```

Output:

```text
{
  id: 1,
  name: "John"
}
```

The function execution is suspended at the `await` expression until the Promise settles.

Other JavaScript work can continue while the function is waiting.

`await` does not block the entire Node.js event loop.

# 🗁 Where Can await Be Used?

`await` can be used inside async functions.

Example:

```javascript
async function main() {
  const result = await Promise.resolve("Success");

  console.log(result);
}
```

Modern JavaScript also supports top-level await in ECMAScript modules.

Example:

```javascript
// main.js

const result = await Promise.resolve("Success");

console.log(result);
```

Top-level await is supported in Node.js ES modules.

It is not available at the top level of a traditional CommonJS module.

# 🗁 Awaiting Non-Promise Values

`await` can also be used with ordinary values.

Example:

```javascript
async function main() {
  const result = await 100;

  console.log(result);
}

main();
```

Output:

```text
100
```

The value is treated as an already fulfilled result.

However, the continuation after `await` still occurs asynchronously.

This behavior is useful because functions can return either ordinary values or Promises without requiring different consumption syntax.

# 🗁 Sequential Asynchronous Operations

When one operation depends on the result of another, use sequential `await` expressions.

Example:

```javascript
async function getOrderDetails(userId) {
  const user = await getUser(userId);

  const orders = await getOrders(user.id);

  const details = await getOrderDetailsById(
    orders[0].id
  );

  return details;
}
```

Execution follows this sequence:

* Retrieve the user.
* Retrieve the user's orders.
* Retrieve details for the first order.
* Return the final result.

Each operation waits for the previous operation to finish.

This is appropriate when later operations require earlier results.

# 🗁 Concurrent Asynchronous Operations

When multiple operations are independent, start them before awaiting their results.

Example:

```javascript
async function getDashboardData(userId) {
  const userPromise = getUser(userId);

  const ordersPromise = getOrders(userId);

  const settingsPromise = getSettings(userId);

  const user = await userPromise;
  const orders = await ordersPromise;
  const settings = await settingsPromise;

  return {
    user,
    orders,
    settings,
  };
}
```

All three operations are started before the first `await`.

A more concise approach uses `Promise.all()`.

```javascript
async function getDashboardData(userId) {
  const [
    user,
    orders,
    settings,
  ] = await Promise.all([
    getUser(userId),
    getOrders(userId),
    getSettings(userId),
  ]);

  return {
    user,
    orders,
    settings,
  };
}
```

This is usually the preferred approach when all independent operations must succeed.

# 🗁 Sequential vs Concurrent Execution

Consider three independent operations, each taking approximately one second.

Sequential execution:

```javascript
async function loadData() {
  const user = await getUser();
  const orders = await getOrders();
  const products = await getProducts();

  return {
    user,
    orders,
    products,
  };
}
```

Approximate total waiting time: three seconds.

Concurrent execution:

```javascript
async function loadData() {
  const [
    user,
    orders,
    products,
  ] = await Promise.all([
    getUser(),
    getOrders(),
    getProducts(),
  ]);

  return {
    user,
    orders,
    products,
  };
}
```

Approximate total waiting time: one second, assuming the operations can progress concurrently and have similar durations.

| Sequential | Concurrent |
| --- | --- |
| One operation starts after another finishes | Independent operations start without waiting for one another |
| Useful for dependent operations | Useful for independent operations |
| Can increase total waiting time | Can reduce total waiting time |
| Uses sequential `await` | Often uses `Promise.all()` |

Concurrency is not the same as parallel execution of JavaScript CPU instructions. Node.js can overlap asynchronous I/O while executing JavaScript callbacks on its event loop.

# 🗁 Error Handling with try...catch

Async/await allows Promise rejections to be handled using ordinary `try...catch` syntax.

Example:

```javascript
async function getUser() {
  throw new Error("User not found");
}

async function main() {
  try {
    const user = await getUser();

    console.log(user);
  } catch (error) {
    console.error(error.message);
  }
}

main();
```

Output:

```text
User not found
```

When an awaited Promise rejects, the rejection is thrown at the `await` expression.

The surrounding `catch` block can handle it.

# 🗁 Handling Multiple Errors

A single `try...catch` can handle errors from multiple awaited operations.

Example:

```javascript
async function loadDashboard(userId) {
  try {
    const user = await getUser(userId);

    const orders = await getOrders(user.id);

    const settings = await getSettings(user.id);

    return {
      user,
      orders,
      settings,
    };
  } catch (error) {
    console.error(
      "Dashboard loading failed:",
      error.message
    );

    throw error;
  }
}
```

The error handler logs the failure and rethrows it.

Rethrowing preserves the rejected state so that the caller can decide how to handle the error.

# 🗁 Handling Errors Separately

Sometimes different operations require different error-handling strategies.

Example:

```javascript
async function loadUser(userId) {
  let user;

  try {
    user = await getUser(userId);
  } catch (error) {
    throw new Error(
      "Unable to load user",
      { cause: error }
    );
  }

  let settings;

  try {
    settings = await getSettings(userId);
  } catch (error) {
    settings = {
      theme: "default",
    };
  }

  return {
    user,
    settings,
  };
}
```

The user operation is mandatory, while settings are optional.

If settings fail, the function uses default settings.

# 🗁 Handling Errors with Promise.all()

When using `Promise.all()` inside an async function, its rejection can be handled with `try...catch`.

Example:

```javascript
async function getDashboard(userId) {
  try {
    const [
      user,
      orders,
      settings,
    ] = await Promise.all([
      getUser(userId),
      getOrders(userId),
      getSettings(userId),
    ]);

    return {
      user,
      orders,
      settings,
    };
  } catch (error) {
    console.error(error.message);

    throw error;
  }
}
```

If one input rejects, the aggregate Promise rejects.

Other operations are not automatically cancelled.

# 🗁 Handling Partial Failures with Promise.allSettled()

Sometimes an application should return successful results even when other operations fail.

Use `Promise.allSettled()`.

Example:

```javascript
async function loadDashboard(userId) {
  const results = await Promise.allSettled([
    getUser(userId),
    getOrders(userId),
    getSettings(userId),
  ]);

  const [
    userResult,
    ordersResult,
    settingsResult,
  ] = results;

  return {
    user:
      userResult.status === "fulfilled"
        ? userResult.value
        : null,

    orders:
      ordersResult.status === "fulfilled"
        ? ordersResult.value
        : [],

    settings:
      settingsResult.status === "fulfilled"
        ? settingsResult.value
        : null,
  };
}
```

Each operation is handled independently.

This pattern is useful for dashboards, reporting systems, and APIs that aggregate optional resources.

# 🗁 Using finally for Cleanup

The `finally` block executes whether an operation succeeds or fails.

Example:

```javascript
async function loadData() {
  try {
    const data = await fetchData();

    console.log(data);
  } catch (error) {
    console.error(error.message);
  } finally {
    console.log("Loading completed");
  }
}
```

A common use case is releasing resources or updating application state.

Example:

```javascript
async function loadUser() {
  setLoading(true);

  try {
    return await getUser();
  } catch (error) {
    console.error(error.message);

    throw error;
  } finally {
    setLoading(false);
  }
}
```

# 🗁 Error Handling with Local Recovery

An application does not always need to reject the entire workflow when one operation fails.

Example:

```javascript
async function getUserProfile(userId) {
  const user = await getUser(userId);

  let avatar = null;

  try {
    avatar = await getUserAvatar(userId);
  } catch {
    avatar = "/default-avatar.png";
  }

  return {
    user,
    avatar,
  };
}
```

The user record is required, but the avatar is optional.

This keeps failure handling close to the operation that needs it.

# 🗁 Understanding Async/Await and the Event Loop

Async/await works with the JavaScript event loop and Promise microtask queue.

Consider:

```javascript
console.log("Start");

async function main() {
  console.log("Inside function");

  await Promise.resolve();

  console.log("After await");
}

main();

console.log("End");
```

Output:

```text
Start
Inside function
End
After await
```

Explanation:

* `"Start"` executes synchronously.
* `main()` begins executing synchronously.
* `"Inside function"` executes before the first `await`.
* The function suspends at `await`.
* `"End"` executes synchronously.
* The continuation after `await` runs as a Promise microtask.

The important distinction is that calling an async function does not automatically defer its entire body. Execution proceeds synchronously until the function reaches an await that suspends it.

# 🗁 Async/Await with Node.js Filesystem

Node.js provides Promise-based filesystem operations through `node:fs/promises`.

Example:

```javascript
import {
  readFile,
  writeFile,
} from "node:fs/promises";

async function copyFileContent() {
  try {
    const content = await readFile(
      "source.txt",
      "utf8"
    );

    await writeFile(
      "destination.txt",
      content
    );

    console.log("File copied successfully");
  } catch (error) {
    console.error(
      "Filesystem operation failed:",
      error.message
    );
  }
}

await copyFileContent();
```

This example reads a file and writes its contents to another file.

The write operation starts only after the read operation succeeds.

# 🗁 Async/Await with Node.js Timers

Node.js provides Promise-based timer functions through `node:timers/promises`.

Example:

```javascript
import {
  setTimeout,
} from "node:timers/promises";

async function processTask() {
  console.log("Task started");

  await setTimeout(2000);

  console.log("Task completed");
}

await processTask();
```

This is useful for delays, retry intervals, and scheduled asynchronous workflows.

# 🗁 Async/Await with Fetch

Node.js supports the global `fetch()` API in modern releases.

Example:

```javascript
async function getUser(userId) {
  try {
    const response = await fetch(
      `https://jsonplaceholder.typicode.com/users/${userId}`
    );

    if (!response.ok) {
      throw new Error(
        `HTTP error: ${response.status}`
      );
    }

    const user = await response.json();

    return user;
  } catch (error) {
    console.error(
      "Unable to retrieve user:",
      error.message
    );

    throw error;
  }
}

const user = await getUser(1);

console.log(user);
```

Notice that there are two asynchronous operations:

* Waiting for the HTTP response.
* Reading and parsing the response body.

Both are handled with `await`.

An HTTP error status does not automatically reject the Promise returned by `fetch()`. Checking `response.ok` is important when an unsuccessful HTTP status should be treated as an error.

# 🗁 Async/Await with Database Operations

Database libraries commonly expose Promise-based query methods.

A generic example:

```javascript
async function findUser(userId) {
  try {
    const user = await database.user.findUnique({
      where: {
        id: userId,
      },
    });

    return user;
  } catch (error) {
    console.error(
      "Database query failed:",
      error.message
    );

    throw error;
  }
}
```

The database operation returns a Promise.

The async function waits for the query result before returning it.

The exact API depends on the database driver or ORM being used.

# 🗁 Async/Await in Express Controllers

Express route handlers can be asynchronous.

Example using Express 5:

```javascript
import express from "express";

const app = express();

app.get("/users/:id", async (req, res) => {
  const user = await getUser(req.params.id);

  if (!user) {
    return res.status(404).json({
      message: "User not found",
    });
  }

  res.json(user);
});

app.listen(3000);
```

Express 5 automatically forwards rejected Promises from route handlers and middleware to error-handling middleware.

In Express 4, rejected Promises generally need explicit forwarding or an async wrapper.

Example compatible with Express 4:

```javascript
app.get("/users/:id", async (req, res, next) => {
  try {
    const user = await getUser(req.params.id);

    if (!user) {
      return res.status(404).json({
        message: "User not found",
      });
    }

    res.json(user);
  } catch (error) {
    next(error);
  }
});
```

This distinction matters when maintaining applications built with different Express versions.

# 🗁 Async Iteration

JavaScript supports asynchronous iteration through `for await...of`.

It is useful when consuming asynchronous iterables, such as readable streams.

Example:

```javascript
async function processItems(items) {
  for await (const item of items) {
    console.log(item);
  }
}
```

The loop waits for each next item before continuing.

This is useful for processing streams and other asynchronous data sources.

It does not automatically execute loop iterations concurrently.

# 🗁 Using for...of with Sequential Operations

When each iteration must wait for an asynchronous operation, use `for...of` with `await`.

Example:

```javascript
async function processUsers(users) {
  for (const user of users) {
    await saveUser(user);
  }
}
```

Each user is saved before the next operation begins.

This is appropriate when order matters or operations depend on one another.

# 🗁 Why forEach() Does Not Wait for Async Callbacks

A common mistake is using `forEach()` with an async callback.

Incorrect:

```javascript
async function processUsers(users) {
  users.forEach(async (user) => {
    await saveUser(user);
  });

  console.log("All users processed");
}
```

The `forEach()` method does not wait for the Promises returned by its callback.

The completion message can appear before the asynchronous operations finish.

For sequential processing, use `for...of`.

For concurrent processing, use `Promise.all()` with `map()`.

```javascript
async function processUsers(users) {
  await Promise.all(
    users.map((user) => saveUser(user))
  );

  console.log("All users processed");
}
```

This starts all operations without waiting for each one individually.

For a large collection, unrestricted concurrency may overload a database or external service. Use a concurrency limiter or process items in batches when necessary.

# 🗁 Avoiding the Async Promise Executor Anti-Pattern

Avoid declaring an async executor inside the Promise constructor.

Incorrect:

```javascript
const promise = new Promise(async (resolve, reject) => {
  const data = await fetchData();

  resolve(data);
});
```

The Promise constructor does not use the Promise returned by the async executor.

If the executor rejects after an awaited operation, that rejection may not settle the outer Promise and can become unhandled.

Better:

```javascript
async function getData() {
  return await fetchData();
}
```

Even simpler:

```javascript
function getData() {
  return fetchData();
}
```

Use the Promise constructor when adapting callback-based or event-based APIs, not merely to wrap an existing Promise.

# 🗁 Async Function Error Propagation

If an async function throws an error, its returned Promise becomes rejected.

Example:

```javascript
async function getUser() {
  throw new Error("User not found");
}

getUser().catch((error) => {
  console.error(error.message);
});
```

This means async functions can propagate errors to their callers.

Example:

```javascript
async function loadProfile() {
  const user = await getUser();

  return {
    user,
  };
}

async function main() {
  try {
    const profile = await loadProfile();

    console.log(profile);
  } catch (error) {
    console.error(error.message);
  }
}

main();
```

The error propagates from `getUser()` through `loadProfile()` to `main()`.

# 🗁 Understanding Unhandled Rejections

An unhandled rejection occurs when a Promise rejects and the application does not attach an appropriate rejection handler.

Example:

```javascript
async function loadData() {
  throw new Error("Loading failed");
}

loadData();
```

The returned Promise rejects, but no handler is attached.

In modern Node.js, an unhandled rejection can cause the process to terminate under the default `throw` behavior.

Applications should handle failures at appropriate boundaries instead of relying on global unhandled-rejection handlers as their primary error-handling strategy.

# 🗁 Cancellation with AbortController

Promises do not have built-in cancellation.

Cancellation must be supported by the underlying operation.

Node.js provides `AbortController` and `AbortSignal` for coordinating cancellation with APIs that support them.

Example using fetch:

```javascript
async function getData() {
  const controller = new AbortController();

  const timer = setTimeout(() => {
    controller.abort();
  }, 5000);

  try {
    const response = await fetch(
      "https://example.com",
      {
        signal: controller.signal,
      }
    );

    if (!response.ok) {
      throw new Error(
        `HTTP error: ${response.status}`
      );
    }

    return await response.text();
  } finally {
    clearTimeout(timer);
  }
}
```

If the timeout expires, the request receives an abort signal.

The operation can then reject with an abort-related error.

Not every asynchronous API supports cancellation, so always check the API's documentation.

# 🗁 Async/Await Best Practices

* Use async/await when it improves readability.
* Remember that every async function returns a Promise.
* Await a Promise when its result is required before continuing.
* Use `Promise.all()` for independent operations that must all succeed.
* Use `Promise.allSettled()` when partial results are acceptable.
* Avoid unnecessary sequential awaits.
* Use `try...catch` at meaningful error-handling boundaries.
* Rethrow errors when callers need to handle them.
* Avoid swallowing errors silently.
* Avoid `forEach()` with asynchronous callbacks when completion must be awaited.
* Use `for...of` for sequential asynchronous iteration.
* Use concurrency limits for large workloads.
* Avoid async Promise executors.
* Use `finally` for cleanup.
* Use cancellation signals when supported and needed.
* Do not assume that `await` blocks the entire Node.js event loop.
* Avoid floating Promises whose failures are not handled.

# 🗁 Practical Exercises

* Create an async function that returns a string.
* Create an async arrow function that returns an object.
* Use `await` to retrieve a Promise's value.
* Use top-level await in an ES module.
* Build a Promise-based delay function.
* Read a file using `node:fs/promises`.
* Write data to a file using async/await.
* Fetch data from an HTTP API.
* Handle unsuccessful HTTP responses.
* Implement error handling with `try...catch`.
* Use `finally` to reset a loading state.
* Execute three dependent operations sequentially.
* Execute three independent operations concurrently.
* Compare sequential awaits with `Promise.all()`.
* Handle partial failures with `Promise.allSettled()`.
* Process an array using `for...of`.
* Process an array concurrently using `Promise.all()` and `map()`.
* Implement a timeout with `AbortController`.
* Create an Express asynchronous route handler.
* Build a dashboard endpoint that combines multiple data sources.

# 🗁 Key Takeaways

* Async/await is syntax built on top of Promises.
* `async` makes a function return a Promise.
* `await` waits for a Promise to settle within the current async function.
* Awaiting a fulfilled Promise produces its fulfillment value.
* Awaiting a rejected Promise throws its rejection reason.
* `try...catch` handles errors from awaited operations.
* Sequential awaits are appropriate for dependent operations.
* `Promise.all()` is useful for independent concurrent operations.
* `Promise.allSettled()` supports workflows that need every outcome.
* `for...of` supports sequential asynchronous iteration.
* `forEach()` does not wait for asynchronous callbacks.
* Async functions execute synchronously until they suspend at an await.
* Awaiting asynchronous work does not block the entire Node.js event loop.
* Promises do not provide automatic cancellation.
* Good async/await design requires deliberate concurrency and error handling.

# Node.js Promises

Promises are a fundamental part of modern JavaScript asynchronous programming.

A Promise represents the eventual completion or failure of an asynchronous operation and its resulting value.

Node.js uses Promises extensively for operations such as:

* Reading and writing files.
* Making HTTP requests.
* Connecting to databases.
* Executing asynchronous tasks.
* Handling concurrent operations.
* Coordinating multiple asynchronous workflows.

Promises provide a structured alternative to deeply nested callbacks.

They also serve as the foundation for `async` and `await`.

# 🗁 What Is a Promise?

A Promise is a JavaScript object that represents the eventual result of an asynchronous operation.

A Promise can be in one of three states:

| State | Description |
| --- | --- |
| Pending | The operation has not completed yet |
| Fulfilled | The operation completed successfully |
| Rejected | The operation failed |

A Promise starts in the pending state and eventually becomes fulfilled or rejected.

Once settled, its state cannot change again.

```text
             Promise
                |
                v
             Pending
              /   \
             /     \
            v       v
       Fulfilled  Rejected
        Success    Failure
```

A Promise is considered settled when it is either fulfilled or rejected.

# 🗁 Why Promises Are Important

Before Promises became widely adopted, asynchronous JavaScript relied heavily on callbacks.

When multiple asynchronous operations depended on each other, callback nesting could become difficult to maintain.

Example using callbacks:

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

Promises allow the same workflow to be expressed through chaining.

```javascript
getUser(1)
  .then((user) => getOrders(user.id))
  .then((orders) => getOrderDetails(orders[0].id))
  .then((details) => {
    console.log(details);
  })
  .catch((error) => {
    console.error(error);
  });
```

The Promise version provides:

* More readable asynchronous workflows.
* Centralized error handling.
* Easier composition.
* Better coordination of multiple operations.
* Compatibility with async/await.

# 🗁 Creating a Promise

You can create a Promise using the `Promise` constructor.

The constructor accepts an executor function.

The executor receives two functions:

* `resolve`: fulfills the Promise.
* `reject`: rejects the Promise.

Example:

```javascript
const promise = new Promise((resolve, reject) => {
  resolve("Operation successful");
});
```

The Promise is fulfilled with the value `"Operation successful"`.

A rejection example:

```javascript
const promise = new Promise((resolve, reject) => {
  reject(new Error("Operation failed"));
});
```

The Promise is rejected with an error.

The executor function runs synchronously when the Promise is constructed. Calling `resolve()` or `reject()` settles the Promise, but Promise reactions such as `.then()` execute asynchronously as microtasks.

# 🗁 Understanding resolve()

The `resolve()` function fulfills a Promise with a value.

Example:

```javascript
const promise = new Promise((resolve) => {
  resolve("Data loaded");
});

promise.then((result) => {
  console.log(result);
});
```

Output:

```text
Data loaded
```

The value passed to `resolve()` becomes the fulfillment value available to `.then()`.

An important detail: resolving a Promise with another Promise or thenable adopts its eventual state rather than immediately fulfilling with that object.

Example:

```javascript
const promise = new Promise((resolve) => {
  resolve(
    Promise.resolve("Nested result")
  );
});

promise.then((result) => {
  console.log(result);
});
```

Output:

```text
Nested result
```

# 🗁 Understanding reject()

The `reject()` function rejects a Promise with a reason.

Example:

```javascript
const promise = new Promise((resolve, reject) => {
  reject(new Error("Database connection failed"));
});

promise.catch((error) => {
  console.error(error.message);
});
```

Output:

```text
Database connection failed
```

Prefer rejecting with an `Error` object because it provides a message and stack trace.

# 🗁 Handling Promise Results with then()

The `.then()` method registers a fulfillment handler.

Example:

```javascript
const promise = Promise.resolve("Hello Node.js");

promise.then((result) => {
  console.log(result);
});
```

Output:

```text
Hello Node.js
```

The fulfillment handler receives the resolved value.

The `.then()` method returns a new Promise, allowing additional operations to be chained.

General syntax:

```javascript
promise.then(onFulfilled, onRejected);
```

The second argument is an optional rejection handler.

However, using `.catch()` for rejection handling often makes the workflow easier to read.

# 🗁 Handling Errors with catch()

The `.catch()` method registers a rejection handler.

Example:

```javascript
const promise = Promise.reject(
  new Error("Something went wrong")
);

promise.catch((error) => {
  console.error(error.message);
});
```

Output:

```text
Something went wrong
```

`.catch()` is effectively a convenient form of `.then(undefined, onRejected)`.

It also returns a new Promise.

This means errors can be handled, recovered from, or allowed to propagate further down the chain.

# 🗁 Executing Code with finally()

The `.finally()` method executes after a Promise settles, regardless of whether it was fulfilled or rejected.

Example:

```javascript
const promise = Promise.resolve("Success");

promise
  .then((result) => {
    console.log(result);
  })
  .catch((error) => {
    console.error(error.message);
  })
  .finally(() => {
    console.log("Operation finished");
  });
```

Output:

```text
Success
Operation finished
```

A common use case is cleanup.

Example:

```javascript
let loading = true;

fetchData()
  .then((data) => {
    console.log(data);
  })
  .catch((error) => {
    console.error(error);
  })
  .finally(() => {
    loading = false;
  });
```

`finally()` normally preserves the previous fulfillment value or rejection reason.

However, if the `finally()` callback throws an error or returns a rejected Promise, the resulting Promise becomes rejected with that new failure.

# 🗁 Promise Chaining

Promise chaining allows multiple asynchronous operations to execute in sequence.

Each `.then()` handler can return a value or another Promise.

Example:

```javascript
Promise.resolve(10)
  .then((value) => {
    console.log(value);

    return value * 2;
  })
  .then((value) => {
    console.log(value);

    return value + 5;
  })
  .then((value) => {
    console.log(value);
  });
```

Output:

```text
10
20
25
```

Each `.then()` receives the fulfillment value produced by the previous handler.

# 🗁 Returning Values from then()

A value returned from a `.then()` handler fulfills the next Promise with that value.

Example:

```javascript
Promise.resolve(5)
  .then((value) => {
    return value * 3;
  })
  .then((result) => {
    console.log(result);
  });
```

Output:

```text
15
```

If the handler returns nothing, the next Promise is fulfilled with `undefined`.

```javascript
Promise.resolve("Hello")
  .then((value) => {
    console.log(value);
  })
  .then((result) => {
    console.log(result);
  });
```

Output:

```text
Hello
undefined
```

# 🗁 Returning Another Promise

When a `.then()` handler returns another Promise, the next step waits for that Promise to settle.

Example:

```javascript
function getUser() {
  return new Promise((resolve) => {
    setTimeout(() => {
      resolve({
        id: 1,
        name: "John",
      });
    }, 1000);
  });
}

getUser()
  .then((user) => {
    console.log(user);

    return Promise.resolve(user.name);
  })
  .then((name) => {
    console.log(name);
  });
```

The second handler receives the resolved name rather than the Promise object itself.

This behavior allows multiple asynchronous operations to be composed into a single chain.

# 🗁 Promise Error Propagation

An error thrown inside a `.then()` handler rejects the Promise returned by that handler.

Example:

```javascript
Promise.resolve("Start")
  .then(() => {
    throw new Error("Processing failed");
  })
  .then((result) => {
    console.log(result);
  })
  .catch((error) => {
    console.error(error.message);
  });
```

Output:

```text
Processing failed
```

The rejected Promise skips subsequent fulfillment handlers until a rejection handler is encountered.

This makes centralized error handling possible.

# 🗁 Recovering from Errors

A `.catch()` handler can recover from an error by returning a normal value.

Example:

```javascript
Promise.reject(new Error("Request failed"))
  .catch((error) => {
    console.error(error.message);

    return "Fallback data";
  })
  .then((result) => {
    console.log(result);
  });
```

Output:

```text
Request failed
Fallback data
```

The `.catch()` handler returns a normal value, so the next Promise becomes fulfilled.

If the error handler throws another error or returns a rejected Promise, the chain remains rejected.

# 🗁 Promise.resolve()

`Promise.resolve()` creates a fulfilled Promise or adopts the state of a supplied Promise or thenable.

Example:

```javascript
const promise = Promise.resolve("Success");

promise.then((result) => {
  console.log(result);
});
```

It is useful when a function needs to return a Promise regardless of whether its result is already available.

Example:

```javascript
function getResult() {
  return Promise.resolve({
    status: "success",
    data: [1, 2, 3],
  });
}
```

`Promise.resolve()` is also useful when normalizing values and Promise-like objects into a standard Promise interface.

# 🗁 Promise.reject()

`Promise.reject()` creates a rejected Promise.

Example:

```javascript
const promise = Promise.reject(
  new Error("Request failed")
);

promise.catch((error) => {
  console.error(error.message);
});
```

It is useful for returning an asynchronous failure from a function.

Example:

```javascript
function getUser(userId) {
  if (!userId) {
    return Promise.reject(
      new Error("User ID is required")
    );
  }

  return Promise.resolve({
    id: userId,
    name: "John",
  });
}
```

# 🗁 Promise.all()

`Promise.all()` accepts an iterable of values and Promises.

It fulfills when all input values have been fulfilled.

It rejects as soon as one input rejects.

Example:

```javascript
const first = Promise.resolve("User");
const second = Promise.resolve("Orders");
const third = Promise.resolve("Payments");

Promise.all([
  first,
  second,
  third,
]).then((results) => {
  console.log(results);
});
```

Output:

```text
["User", "Orders", "Payments"]
```

The results preserve the order of the input iterable, not the order in which the operations complete.

# 🗁 Promise.all() with Asynchronous Operations

`Promise.all()` is useful when multiple independent operations can execute concurrently.

Example:

```javascript
function getUser() {
  return new Promise((resolve) => {
    setTimeout(() => {
      resolve("User loaded");
    }, 1000);
  });
}

function getOrders() {
  return new Promise((resolve) => {
    setTimeout(() => {
      resolve("Orders loaded");
    }, 1500);
  });
}

function getProducts() {
  return new Promise((resolve) => {
    setTimeout(() => {
      resolve("Products loaded");
    }, 500);
  });
}

const results = await Promise.all([
  getUser(),
  getOrders(),
  getProducts(),
]);

console.log(results);
```

The operations are started when the functions are called.

`Promise.all()` waits for all three results.

The total waiting time is approximately the duration of the slowest operation, assuming they can genuinely progress concurrently.

# 🗁 Promise.all() Failure Behavior

If any input Promise rejects, the Promise returned by `Promise.all()` rejects with that reason.

Example:

```javascript
const promises = [
  Promise.resolve("Success"),
  Promise.reject(new Error("Failed")),
  Promise.resolve("Another success"),
];

try {
  const results = await Promise.all(promises);

  console.log(results);
} catch (error) {
  console.error(error.message);
}
```

Output:

```text
Failed
```

`Promise.all()` does not automatically cancel the other operations when one rejects.

Those operations may continue running unless they support and receive explicit cancellation.

# 🗁 Promise.allSettled()

`Promise.allSettled()` waits until every input Promise settles.

It returns an array describing the outcome of each operation.

Example:

```javascript
const results = await Promise.allSettled([
  Promise.resolve("User loaded"),
  Promise.reject(new Error("Orders failed")),
  Promise.resolve("Products loaded"),
]);

console.log(results);
```

Example result:

```javascript
[
  {
    status: "fulfilled",
    value: "User loaded",
  },
  {
    status: "rejected",
    reason: Error("Orders failed"),
  },
  {
    status: "fulfilled",
    value: "Products loaded",
  },
]
```

Unlike `Promise.all()`, one rejection does not cause the aggregate Promise to reject.

Use `Promise.allSettled()` when every operation should be allowed to finish and every result matters.

# 🗁 Promise.race()

`Promise.race()` settles with the outcome of the first input Promise that settles.

The first settled Promise can be either fulfilled or rejected.

Example:

```javascript
const first = new Promise((resolve) => {
  setTimeout(() => {
    resolve("First completed");
  }, 1000);
});

const second = new Promise((resolve) => {
  setTimeout(() => {
    resolve("Second completed");
  }, 2000);
});

const result = await Promise.race([
  first,
  second,
]);

console.log(result);
```

Output:

```text
First completed
```

`Promise.race()` does not cancel the remaining operations.

# 🗁 Promise.race() for Timeouts

A common use case is implementing a timeout around an asynchronous operation.

Example:

```javascript
function timeout(milliseconds) {
  return new Promise((resolve, reject) => {
    setTimeout(() => {
      reject(new Error("Operation timed out"));
    }, milliseconds);
  });
}

const result = await Promise.race([
  fetch("https://example.com"),
  timeout(5000),
]);
```

This causes the aggregate Promise to reject if the timeout settles first.

However, the underlying fetch operation is not automatically cancelled.

A more complete solution uses `AbortController` to cancel the actual request.

```javascript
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

  console.log(response.status);
} catch (error) {
  console.error(error.message);
} finally {
  clearTimeout(timer);
}
```

This approach connects timeout handling with actual request cancellation.

# 🗁 Promise.any()

`Promise.any()` fulfills as soon as one input Promise fulfills.

It ignores rejected inputs while waiting for a successful result.

If every input Promise rejects, the returned Promise rejects with an `AggregateError`.

Example:

```javascript
const promises = [
  Promise.reject(new Error("Server A failed")),
  Promise.resolve("Server B succeeded"),
  Promise.resolve("Server C succeeded"),
];

const result = await Promise.any(promises);

console.log(result);
```

Output:

```text
Server B succeeded
```

The result is the first fulfilled value.

Unlike `Promise.race()`, an early rejection does not determine the result.

# 🗁 Promise Combinators Comparison

| Method | Fulfills When | Rejects When |
| --- | --- | --- |
| `Promise.all()` | All inputs fulfill | Any input rejects |
| `Promise.allSettled()` | All inputs settle | Normally does not reject because of input rejection |
| `Promise.race()` | First input fulfills | First input rejects |
| `Promise.any()` | First input fulfills | All inputs reject |

These methods are commonly called Promise combinators.

Choosing the correct combinator depends on the desired behavior.

# 🗁 Sequential Promise Execution

Sometimes operations depend on previous results and must execute sequentially.

Example:

```javascript
getUser()
  .then((user) => {
    return getOrders(user.id);
  })
  .then((orders) => {
    return getOrderDetails(orders[0].id);
  })
  .then((details) => {
    console.log(details);
  })
  .catch((error) => {
    console.error(error.message);
  });
```

Each operation starts only after the previous Promise fulfills.

This is different from `Promise.all()`, where independent operations can be started together.

# 🗁 Concurrent Promise Execution

When operations do not depend on each other, they can often be started before waiting for their results.

Example:

```javascript
const userPromise = getUser();
const settingsPromise = getSettings();
const productsPromise = getProducts();

const [
  user,
  settings,
  products,
] = await Promise.all([
  userPromise,
  settingsPromise,
  productsPromise,
]);
```

All three operations are initiated before the application waits for the aggregate result.

Concurrency allows independent asynchronous operations to make progress without unnecessary sequential waiting.

Concurrency does not necessarily mean that JavaScript executes multiple callbacks simultaneously on the same event loop.

# 🗁 Promise-Based Node.js APIs

Modern Node.js provides Promise-based APIs through several built-in modules.

The filesystem module provides a dedicated Promise API.

Example:

```javascript
import {
  readFile,
  writeFile,
} from "node:fs/promises";

const content = await readFile(
  "message.txt",
  "utf8"
);

await writeFile(
  "copy.txt",
  content
);

console.log("File copied");
```

This approach avoids callback nesting.

# 🗁 Using Promises with Timers

Node.js provides Promise-based timer APIs through `node:timers/promises`.

Example:

```javascript
import {
  setTimeout,
} from "node:timers/promises";

console.log("Waiting...");

await setTimeout(1000);

console.log("One second completed");
```

The Promise fulfills after the timer delay.

The module also provides Promise-based versions of other timer utilities.

# 🗁 Using Promises with HTTP Requests

Node.js provides the global `fetch()` API in modern releases.

It returns a Promise that fulfills with a `Response` object when the response becomes available.

Example:

```javascript
const response = await fetch(
  "https://jsonplaceholder.typicode.com/users/1"
);

if (!response.ok) {
  throw new Error(
    `HTTP error: ${response.status}`
  );
}

const user = await response.json();

console.log(user);
```

Important details:

* `fetch()` rejects for certain network-level failures.
* HTTP error responses such as `404` do not normally reject the Promise.
* Check `response.ok` or the status code.
* Reading the response body is another asynchronous operation.

# 🗁 Creating Reusable Promise-Based Functions

You can create functions that return Promises to encapsulate asynchronous operations.

Example:

```javascript
function delay(milliseconds) {
  return new Promise((resolve) => {
    setTimeout(resolve, milliseconds);
  });
}

await delay(1000);

console.log("Completed");
```

Another example:

```javascript
function getUser(userId) {
  return Promise.resolve({
    id: userId,
    name: "John",
  });
}

const user = await getUser(1);

console.log(user);
```

A Promise-based function should consistently return a Promise when its contract represents an asynchronous operation.

# 🗁 Promise Executors and Common Mistakes

The Promise constructor is useful for converting callback-based or event-based operations into Promises.

However, it is not necessary to wrap an API that already returns a Promise.

Unnecessary wrapping:

```javascript
function getData() {
  return new Promise((resolve, reject) => {
    fetch("https://example.com")
      .then(resolve)
      .catch(reject);
  });
}
```

Better:

```javascript
function getData() {
  return fetch("https://example.com");
}
```

The existing Promise can be returned directly.

# 🗁 Common Promise Mistakes

**Forgetting to Return a Promise**

Incorrect:

```javascript
getUser()
  .then((user) => {
    getOrders(user.id);
  })
  .then((orders) => {
    console.log(orders);
  });
```

The first handler does not return the Promise from `getOrders()`.

The next handler receives `undefined`.

Correct:

```javascript
getUser()
  .then((user) => {
    return getOrders(user.id);
  })
  .then((orders) => {
    console.log(orders);
  });
```

**Using Nested then() Calls Unnecessarily**

Incorrect:

```javascript
getUser().then((user) => {
  getOrders(user.id).then((orders) => {
    console.log(orders);
  });
});
```

Better:

```javascript
getUser()
  .then((user) => getOrders(user.id))
  .then((orders) => {
    console.log(orders);
  });
```

**Forgetting Error Handling**

A rejected Promise without an appropriate rejection handler can result in an unhandled rejection.

Attach `.catch()` or handle the rejection using `try...catch` with async/await.

**Assuming Promise.all() Cancels Operations**

It does not automatically cancel other input operations after one rejection.

Use explicit cancellation when required.

**Confusing Concurrency with Parallelism**

Promises coordinate asynchronous results. They do not automatically move CPU-intensive JavaScript work onto additional threads.

**Using Promise.race() Without Cleanup**

A timeout Promise can reject while the underlying operation continues running.

Use cancellation mechanisms when the underlying operation supports them.

**Creating Unnecessary Promises**

Avoid wrapping existing Promise-based APIs without a specific reason.

# 🗁 Promise Error Handling Best Practices

* Use `.catch()` for rejection handling in Promise chains.
* Use `try...catch` when working with async/await.
* Reject with `Error` objects.
* Return Promises from `.then()` handlers when chaining operations.
* Avoid swallowing errors unintentionally.
* Handle errors at appropriate application boundaries.
* Use `Promise.all()` for independent operations that all must succeed.
* Use `Promise.allSettled()` when every outcome matters.
* Use `Promise.race()` when the first settlement determines the result.
* Use `Promise.any()` when the first successful result is sufficient.
* Use cancellation mechanisms when operations should stop after a timeout or user action.

# 🗁 Practical Example: Loading Multiple Resources

Suppose a backend application needs user information, orders, and account settings.

These resources can be loaded concurrently.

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

The function waits for all three operations to complete successfully.

If one operation rejects, the returned Promise rejects.

This is useful when building dashboards and API endpoints that aggregate independent resources.

# 🗁 Practical Example: Handling Partial Failures

Sometimes one failed operation should not prevent other results from being returned.

Example:

```javascript
async function getDashboardData(userId) {
  const results = await Promise.allSettled([
    getUser(userId),
    getOrders(userId),
    getSettings(userId),
  ]);

  return {
    user: results[0],
    orders: results[1],
    settings: results[2],
  };
}
```

Each result describes whether its operation fulfilled or rejected.

The application can then decide how to handle missing resources.

# 🗁 Practical Exercises

* Create a Promise that fulfills with a string.
* Create a Promise that rejects with an Error.
* Handle fulfillment using `.then()`.
* Handle rejection using `.catch()`.
* Execute cleanup logic using `.finally()`.
* Build a Promise-based delay function.
* Chain multiple Promises.
* Return values from `.then()` handlers.
* Return another Promise from a `.then()` handler.
* Throw an error inside a Promise chain.
* Recover from a rejected Promise.
* Use `Promise.resolve()` and `Promise.reject()`.
* Execute independent operations using `Promise.all()`.
* Handle partial failures using `Promise.allSettled()`.
* Compare `Promise.race()` and `Promise.any()`.
* Implement a request timeout using `AbortController`.
* Read and write files using `node:fs/promises`.
* Use Promise-based timers.
* Fetch multiple resources concurrently.
* Build a dashboard data-loading function.

# 🗁 Key Takeaways

* A Promise represents the eventual result of an asynchronous operation.
* Promises have three states: pending, fulfilled, and rejected.
* `resolve()` fulfills a Promise, while `reject()` rejects it.
* `.then()` handles fulfillment and supports chaining.
* `.catch()` handles rejection.
* `.finally()` executes after settlement.
* Promise chains propagate returned values and errors.
* `Promise.all()` waits for all operations to fulfill.
* `Promise.allSettled()` waits for every operation to settle.
* `Promise.race()` follows the first settled operation.
* `Promise.any()` follows the first fulfilled operation.
* Promises make asynchronous workflows easier to compose.
* Node.js provides Promise-based APIs for many built-in modules.
* Promises coordinate asynchronous work but do not automatically provide parallel CPU execution.
* Async/await builds on Promises and provides a more synchronous-looking syntax.

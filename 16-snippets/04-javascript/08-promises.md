# JavaScript Promises

A Promise is a JavaScript object that represents the eventual completion or failure of an asynchronous operation.

Promises make asynchronous code easier to manage by providing a structured way to handle operations that do not complete immediately.

Common use cases include:

* Fetching data from APIs
* Reading files
* Performing database operations
* Making HTTP requests
* Executing asynchronous tasks
* Handling timers and delayed operations
* Coordinating multiple asynchronous operations

# 🗁 Understanding Asynchronous JavaScript

JavaScript executes synchronous code sequentially. An asynchronous operation allows the program to continue executing while waiting for an operation to complete.

**Synchronous example**

```javascript
console.log("Start");
console.log("Processing");
console.log("End");
```

Output:

```text
Start
Processing
End
```

**Asynchronous example**

```javascript
console.log("Start");

setTimeout(() => {
  console.log("Processing");
}, 1000);

console.log("End");
```

Output:

```text
Start
End
Processing
```

The timer schedules a callback for later execution. It does not block the remaining synchronous code.

Promises provide a consistent mechanism for representing and handling asynchronous results.

# 🗁 Promise States

A Promise has three possible states:

| State | Description |
|---|---|
| Pending | The asynchronous operation has not settled yet |
| Fulfilled | The operation completed successfully |
| Rejected | The operation failed |

A Promise is *settled* when it becomes fulfilled or rejected.

Once settled, its state and result cannot change.

```mermaid
flowchart TD
    A["Promise Created"] --> B["Pending"]
    B --> C["Fulfilled"]
    B --> D["Rejected"]
    C --> E["Settled"]
    D --> E
```

A Promise can transition from pending to fulfilled or rejected, but it cannot transition back to pending.

# 🗁 Creating a Promise

Use the `Promise` constructor to create a Promise.

The constructor accepts an executor function that receives two parameters:

* `resolve`: Fulfills the Promise.
* `reject`: Rejects the Promise.

```javascript
const promise = new Promise((resolve, reject) => {
  const success = true;

  if (success) {
    resolve("Operation completed successfully");
  } else {
    reject(new Error("Operation failed"));
  }
});

console.log(promise);
```

The executor function runs synchronously when the Promise is created.

**Basic Promise example**

```javascript
const promise = new Promise((resolve) => {
  resolve("Hello from Promise");
});

promise.then((result) => {
  console.log(result);
});
```

Output:

```text
Hello from Promise
```

**Promise with rejection**

```javascript
const promise = new Promise((resolve, reject) => {
  reject(new Error("Something went wrong"));
});

promise.catch((error) => {
  console.error(error.message);
});
```

# 🗁 The resolve() Function

`resolve()` fulfills a Promise with a value.

```javascript
const promise = new Promise((resolve) => {
  resolve("Data loaded successfully");
});

promise.then((result) => {
  console.log(result);
});
```

The fulfillment value becomes available through `.then()`.

**Resolving with an object**

```javascript
const promise = new Promise((resolve) => {
  resolve({
    id: 1,
    name: "Muhammad",
    role: "Developer"
  });
});

promise.then((user) => {
  console.log(user.name);
  console.log(user.role);
});
```

**Resolving with an array**

```javascript
const promise = new Promise((resolve) => {
  resolve(["JavaScript", "TypeScript", "Python"]);
});

promise.then((languages) => {
  console.log(languages);
});
```

**Resolving with another Promise**

When `resolve()` receives a Promise or another thenable, the outer Promise adopts its eventual state.

```javascript
const innerPromise = Promise.resolve("Completed");

const outerPromise = new Promise((resolve) => {
  resolve(innerPromise);
});

outerPromise.then((result) => {
  console.log(result);
});
```

# 🗁 The reject() Function

`reject()` rejects a Promise with a reason.

Use an `Error` object to represent failures.

```javascript
const promise = new Promise((resolve, reject) => {
  const success = false;

  if (success) {
    resolve("Success");
  } else {
    reject(new Error("Request failed"));
  }
});

promise.catch((error) => {
  console.error(error.message);
});
```

**Rejecting with different error messages**

```javascript
function validateAge(age) {
  return new Promise((resolve, reject) => {
    if (typeof age !== "number" || Number.isNaN(age)) {
      reject(new TypeError("Age must be a valid number"));
      return;
    }

    if (age < 18) {
      reject(new Error("User must be at least 18"));
      return;
    }

    resolve("Age verified");
  });
}

validateAge(25)
  .then(console.log)
  .catch((error) => console.error(error.message));
```

# 🗁 Promise.then()

The `.then()` method handles a fulfilled Promise.

It accepts up to two callback functions:

* Fulfillment handler
* Rejection handler

```javascript
const promise = Promise.resolve("Operation successful");

promise.then(
  (result) => {
    console.log(result);
  },
  (error) => {
    console.error(error);
  }
);
```

The second callback handles rejection, but `.catch()` is generally clearer for centralized error handling.

**Returning values from then()**

A `.then()` call returns a new Promise.

```javascript
Promise.resolve(10)
  .then((value) => {
    return value * 2;
  })
  .then((value) => {
    console.log(value);
  });
```

Output:

```text
20
```

Each `.then()` receives the fulfillment value returned by the previous handler.

**Returning an object**

```javascript
Promise.resolve("Muhammad")
  .then((name) => {
    return {
      name,
      role: "Software Engineer"
    };
  })
  .then((user) => {
    console.log(user.name);
    console.log(user.role);
  });
```

**Returning undefined**

If a handler does not explicitly return a value, the next Promise fulfills with `undefined`.

```javascript
Promise.resolve(10)
  .then((value) => {
    console.log(value);
  })
  .then((result) => {
    console.log(result);
  });
```

Output:

```text
10
undefined
```

# 🗁 Promise.catch()

The `.catch()` method handles a rejected Promise.

```javascript
Promise.reject(new Error("Network error"))
  .catch((error) => {
    console.error(error.message);
  });
```

It is equivalent to calling `.then(undefined, rejectionHandler)`.

**Handling errors in a chain**

```javascript
Promise.resolve(10)
  .then((value) => {
    if (value < 20) {
      throw new Error("Value is too small");
    }

    return value;
  })
  .catch((error) => {
    console.error(error.message);
  });
```

Throwing an error inside a `.then()` handler rejects the Promise returned by that handler.

**Recovering from an error**

A `.catch()` handler can return a normal value, allowing the chain to continue successfully.

```javascript
Promise.reject(new Error("Request failed"))
  .catch((error) => {
    console.error(error.message);

    return "Default data";
  })
  .then((result) => {
    console.log(result);
  });
```

Output:

```text
Request failed
Default data
```

# 🗁 Promise.finally()

The `.finally()` method executes after a Promise settles, regardless of whether it fulfills or rejects.

It is commonly used for cleanup operations.

```javascript
Promise.resolve("Data loaded")
  .then((result) => {
    console.log(result);
  })
  .catch((error) => {
    console.error(error.message);
  })
  .finally(() => {
    console.log("Operation completed");
  });
```

**Using finally() for loading indicators**

```javascript
function loadData() {
  showLoadingIndicator();

  return fetch("/api/users")
    .then((response) => {
      if (!response.ok) {
        throw new Error("Failed to load users");
      }

      return response.json();
    })
    .finally(() => {
      hideLoadingIndicator();
    });
}
```

`finally()` does not receive the fulfillment value or rejection reason as arguments.

A value returned from a `finally()` callback is normally ignored. However, if the callback throws an error or returns a rejected Promise, it can override the previous settlement.

# 🗁 Promise Chaining

Promise chaining allows multiple asynchronous operations to execute in sequence.

Each `.then()` returns a new Promise, making it possible to pass results between operations.

```javascript
Promise.resolve(5)
  .then((value) => {
    console.log("Initial value:", value);

    return value * 2;
  })
  .then((value) => {
    console.log("After multiplication:", value);

    return value + 10;
  })
  .then((value) => {
    console.log("Final value:", value);
  })
  .catch((error) => {
    console.error(error.message);
  });
```

Output:

```text
Initial value: 5
After multiplication: 10
Final value: 20
```

**Chaining asynchronous operations**

```javascript
function getUser() {
  return fetch("/api/user/1")
    .then((response) => {
      if (!response.ok) {
        throw new Error("Unable to fetch user");
      }

      return response.json();
    });
}

function getPosts(userId) {
  return fetch(`/api/users/${userId}/posts`)
    .then((response) => {
      if (!response.ok) {
        throw new Error("Unable to fetch posts");
      }

      return response.json();
    });
}

getUser()
  .then((user) => {
    console.log(user);

    return getPosts(user.id);
  })
  .then((posts) => {
    console.log(posts);
  })
  .catch((error) => {
    console.error(error.message);
  });
```

Each asynchronous operation begins after the previous operation provides the required result.

# 🗁 Promise Static Methods

JavaScript provides static methods on the `Promise` constructor for creating and coordinating Promises.

| Method | Description |
|---|---|
| `Promise.resolve()` | Creates a fulfilled Promise or adopts the state of a Promise-like value |
| `Promise.reject()` | Creates a rejected Promise |
| `Promise.all()` | Fulfills when all inputs fulfill; rejects when one rejects |
| `Promise.allSettled()` | Waits until every input settles |
| `Promise.race()` | Settles with the first input that settles |
| `Promise.any()` | Fulfills with the first fulfilled input; rejects if all reject |

# 🗁 Promise.resolve()

`Promise.resolve()` creates a fulfilled Promise.

```javascript
const promise = Promise.resolve("Success");

promise.then((result) => {
  console.log(result);
});
```

It can also accept objects, arrays, and other values.

```javascript
Promise.resolve({
  id: 1,
  name: "Muhammad"
}).then((user) => {
  console.log(user);
});
```

If a Promise is passed, the returned Promise adopts its state rather than wrapping it as a plain fulfillment value.

```javascript
const original = Promise.resolve("Completed");

const result = Promise.resolve(original);

result.then(console.log);
```

# 🗁 Promise.reject()

`Promise.reject()` creates an immediately rejected Promise.

```javascript
const promise = Promise.reject(
  new Error("Operation failed")
);

promise.catch((error) => {
  console.error(error.message);
});
```

This is useful when a function needs to return a rejected Promise without using the Promise constructor.

# 🗁 Promise.all()

`Promise.all()` runs multiple Promise operations concurrently and fulfills when all of them fulfill.

It returns an array of results in the same order as the input values, regardless of their completion order.

```javascript
const promise1 = Promise.resolve("User");
const promise2 = Promise.resolve("Posts");
const promise3 = Promise.resolve("Comments");

Promise.all([promise1, promise2, promise3])
  .then((results) => {
    console.log(results);
  });
```

Output:

```javascript
["User", "Posts", "Comments"]
```

**Fetching multiple resources**

```javascript
const userPromise = fetch("/api/user/1");
const postsPromise = fetch("/api/posts");
const settingsPromise = fetch("/api/settings");

Promise.all([
  userPromise,
  postsPromise,
  settingsPromise
])
  .then(async ([userResponse, postsResponse, settingsResponse]) => {
    const responses = [
      userResponse,
      postsResponse,
      settingsResponse
    ];

    for (const response of responses) {
      if (!response.ok) {
        throw new Error("A request failed");
      }
    }

    const [user, posts, settings] = await Promise.all(
      responses.map((response) => response.json())
    );

    console.log({ user, posts, settings });
  })
  .catch((error) => {
    console.error(error.message);
  });
```

**Important behavior**

* All input operations are started according to how they are created or supplied.
* Results preserve the input order.
* The returned Promise rejects as soon as one input rejects.
* Other operations are not automatically cancelled.
* Non-Promise values are treated as fulfilled values.

```javascript
Promise.all([
  Promise.resolve("JavaScript"),
  "TypeScript",
  100
]).then(console.log);
```

Output:

```javascript
["JavaScript", "TypeScript", 100]
```

# 🗁 Promise.allSettled()

`Promise.allSettled()` waits until every input Promise has settled.

It does not reject merely because one of the input Promises rejects.

```javascript
const promises = [
  Promise.resolve("Task completed"),
  Promise.reject(new Error("Task failed")),
  Promise.resolve("Another task completed")
];

Promise.allSettled(promises)
  .then((results) => {
    console.log(results);
  });
```

Each result has a `status` property.

Fulfilled results contain a `value` property, while rejected results contain a `reason` property.

**Processing results**

```javascript
Promise.allSettled([
  Promise.resolve("User loaded"),
  Promise.reject(new Error("Posts unavailable")),
  Promise.resolve("Settings loaded")
]).then((results) => {
  results.forEach((result) => {
    if (result.status === "fulfilled") {
      console.log("Success:", result.value);
    } else {
      console.error("Failure:", result.reason.message);
    }
  });
});
```

Use `Promise.allSettled()` when every operation should be allowed to finish and every outcome needs to be inspected.

# 🗁 Promise.race()

`Promise.race()` settles with the first input Promise that settles.

The first result can be either fulfilled or rejected.

```javascript
const promise1 = new Promise((resolve) => {
  setTimeout(() => resolve("First operation"), 1000);
});

const promise2 = new Promise((resolve) => {
  setTimeout(() => resolve("Second operation"), 500);
});

Promise.race([promise1, promise2])
  .then(console.log);
```

Output:

```text
Second operation
```

**Using race() for a timeout**

```javascript
function timeout(ms) {
  return new Promise((resolve, reject) => {
    setTimeout(() => {
      reject(new Error("Operation timed out"));
    }, ms);
  });
}

Promise.race([
  fetch("/api/users"),
  timeout(5000)
])
  .then((response) => {
    console.log(response);
  })
  .catch((error) => {
    console.error(error.message);
  });
```

The timeout Promise does not automatically cancel the fetch request. Use `AbortController` when the underlying operation should also be cancelled.

# 🗁 Promise.any()

`Promise.any()` fulfills when the first input Promise fulfills.

Rejected Promises are ignored unless every input Promise rejects.

```javascript
const promises = [
  Promise.reject(new Error("Server 1 failed")),
  Promise.resolve("Server 2 responded"),
  Promise.resolve("Server 3 responded")
];

Promise.any(promises)
  .then(console.log)
  .catch(console.error);
```

Output:

```text
Server 2 responded
```

**When all Promises reject**

```javascript
Promise.any([
  Promise.reject(new Error("First failed")),
  Promise.reject(new Error("Second failed"))
])
  .catch((error) => {
    console.log(error instanceof AggregateError);
    console.log(error.errors);
  });
```

If all inputs reject, `Promise.any()` rejects with an `AggregateError` containing the individual errors in its `errors` property.

# 🗁 Comparing Promise Static Methods

| Method | Settlement behavior | Typical use case |
|---|---|---|
| `Promise.all()` | Fulfills when all fulfill; rejects on the first rejection | All results are required |
| `Promise.allSettled()` | Waits for all inputs to settle | Every outcome matters |
| `Promise.race()` | Settles with the first settled input | Timeout or first-completion logic |
| `Promise.any()` | Fulfills with the first fulfilled input | Multiple alternative services |

```mermaid
flowchart TD
    A["Multiple Promises"] --> B["Promise.all()"]
    A --> C["Promise.allSettled()"]
    A --> D["Promise.race()"]
    A --> E["Promise.any()"]
    B --> F["All must fulfill"]
    C --> G["Wait for every outcome"]
    D --> H["First settled result"]
    E --> I["First fulfilled result"]
```

# 🗁 Async Functions

An `async` function always returns a Promise.

If the function returns a normal value, JavaScript wraps it in a fulfilled Promise.

```javascript
async function getMessage() {
  return "Hello JavaScript";
}

getMessage().then((message) => {
  console.log(message);
});
```

This is conceptually similar to:

```javascript
function getMessage() {
  return Promise.resolve("Hello JavaScript");
}
```

**Async function with an object**

```javascript
async function getUser() {
  return {
    id: 1,
    name: "Muhammad"
  };
}

getUser().then(console.log);
```

**Async function that throws an error**

```javascript
async function getData() {
  throw new Error("Unable to load data");
}

getData().catch((error) => {
  console.error(error.message);
});
```

An error thrown inside an async function causes its returned Promise to reject.

# 🗁 The await Keyword

The `await` keyword pauses the execution of the surrounding async function until the awaited Promise settles.

It does not block the JavaScript thread.

```javascript
async function getData() {
  const promise = Promise.resolve("Data loaded");

  const result = await promise;

  console.log(result);
}

getData();
```

**Sequential asynchronous operations**

```javascript
async function loadUser() {
  const userResponse = await fetch("/api/user/1");
  const user = await userResponse.json();

  const postsResponse = await fetch(`/api/users/${user.id}/posts`);
  const posts = await postsResponse.json();

  console.log(user);
  console.log(posts);
}

loadUser();
```

The second request starts after the user information is available.

**Awaiting a normal value**

`await` can also be used with non-Promise values.

```javascript
async function example() {
  const result = await 100;

  console.log(result);
}

example();
```

The value is treated as an already fulfilled result.

# 🗁 Error Handling with async and await

Use `try...catch` to handle errors in async functions.

```javascript
async function getUser() {
  try {
    const response = await fetch("/api/user/1");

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

**Using finally**

```javascript
async function loadUsers() {
  try {
    console.log("Loading users");

    const response = await fetch("/api/users");

    if (!response.ok) {
      throw new Error("Unable to fetch users");
    }

    const users = await response.json();

    console.log(users);
  } catch (error) {
    console.error(error.message);
  } finally {
    console.log("Loading process finished");
  }
}

loadUsers();
```

**Propagating errors**

If an error should be handled by the caller, rethrow it.

```javascript
async function getUser() {
  try {
    const response = await fetch("/api/user/1");

    if (!response.ok) {
      throw new Error("User request failed");
    }

    return await response.json();
  } catch (error) {
    console.error("Unable to load user");

    throw error;
  }
}

getUser()
  .then(console.log)
  .catch((error) => {
    console.error("Caller handled:", error.message);
  });
```

# 🗁 Sequential vs Concurrent Execution

Async operations can run sequentially or concurrently.

**Sequential execution**

Each operation waits for the previous operation to finish.

```javascript
async function loadData() {
  const user = await fetch("/api/user");
  const posts = await fetch("/api/posts");

  console.log(user, posts);
}

loadData();
```

The second request starts after the first request completes.

**Concurrent execution**

Start independent operations before awaiting their results.

```javascript
async function loadData() {
  const userPromise = fetch("/api/user");
  const postsPromise = fetch("/api/posts");

  const [user, posts] = await Promise.all([
    userPromise,
    postsPromise
  ]);

  console.log(user, posts);
}

loadData();
```

Both requests are initiated without waiting for one another.

**Execution flow**

```mermaid
flowchart TD
    A["Start"] --> B["Sequential execution"]
    B --> C["Start user request"]
    C --> D["Wait for user response"]
    D --> E["Start posts request"]
    E --> F["Wait for posts response"]
    F --> G["Finish"]
    H["Start"] --> I["Concurrent execution"]
    I --> J["Start user request"]
    I --> K["Start posts request"]
    J --> L["Wait for both results"]
    K --> L
    L --> M["Finish"]
```

Use sequential execution when operations depend on previous results. Use concurrent execution when operations are independent.

# 🗁 Top-Level await

Modern JavaScript modules support top-level `await`.

It allows a module to use `await` without wrapping the code in an async function.

```javascript
const response = await fetch("/api/users");

const users = await response.json();

console.log(users);
```

Top-level `await` is supported in JavaScript modules, not ordinary classic scripts.

A module that uses top-level `await` delays the evaluation of dependent modules until the awaited operation settles.

# 🗁 Creating Reusable Async Functions

Async functions are useful for building reusable API and data-access utilities.

**GET request**

```javascript
async function getJSON(url) {
  const response = await fetch(url);

  if (!response.ok) {
    throw new Error(`Request failed: ${response.status}`);
  }

  return response.json();
}

getJSON("/api/users")
  .then(console.log)
  .catch(console.error);
```

**POST request**

```javascript
async function postJSON(url, data) {
  const response = await fetch(url, {
    method: "POST",
    headers: {
      "Content-Type": "application/json"
    },
    body: JSON.stringify(data)
  });

  if (!response.ok) {
    throw new Error(`Request failed: ${response.status}`);
  }

  return response.json();
}

postJSON("/api/users", {
  name: "Muhammad",
  role: "Developer"
})
  .then(console.log)
  .catch(console.error);
```

**Reusable request utility**

```javascript
async function request(url, options = {}) {
  const response = await fetch(url, options);

  if (!response.ok) {
    throw new Error(
      `HTTP ${response.status}: ${response.statusText}`
    );
  }

  return response.json();
}

async function loadUsers() {
  try {
    const users = await request("/api/users");

    console.log(users);
  } catch (error) {
    console.error(error.message);
  }
}

loadUsers();
```

# 🗁 Promise with setTimeout()

Promises can be combined with timers to create delay utilities.

```javascript
function delay(ms) {
  return new Promise((resolve) => {
    setTimeout(resolve, ms);
  });
}

async function execute() {
  console.log("Start");

  await delay(2000);

  console.log("Completed after two seconds");
}

execute();
```

**Delay with a returned value**

```javascript
function delay(ms, value) {
  return new Promise((resolve) => {
    setTimeout(() => {
      resolve(value);
    }, ms);
  });
}

async function execute() {
  const result = await delay(1000, "Finished");

  console.log(result);
}

execute();
```

# 🗁 Promise with fetch()

The Fetch API returns a Promise that fulfills with a `Response` object when the request receives a response.

HTTP error status codes such as `404` and `500` do not automatically reject the Fetch Promise. Check `response.ok` to detect unsuccessful HTTP responses.

**GET request**

```javascript
fetch("/api/users")
  .then((response) => {
    if (!response.ok) {
      throw new Error(`HTTP error: ${response.status}`);
    }

    return response.json();
  })
  .then((users) => {
    console.log(users);
  })
  .catch((error) => {
    console.error(error.message);
  });
```

**POST request**

```javascript
fetch("/api/users", {
  method: "POST",
  headers: {
    "Content-Type": "application/json"
  },
  body: JSON.stringify({
    name: "Muhammad",
    email: "muhammad@example.com"
  })
})
  .then((response) => {
    if (!response.ok) {
      throw new Error(`HTTP error: ${response.status}`);
    }

    return response.json();
  })
  .then((user) => {
    console.log("Created:", user);
  })
  .catch((error) => {
    console.error("Request failed:", error.message);
  });
```

# 🗁 Handling Multiple API Requests

**Fetching independent resources**

```javascript
async function loadDashboard() {
  try {
    const [usersResponse, postsResponse, commentsResponse] =
      await Promise.all([
        fetch("/api/users"),
        fetch("/api/posts"),
        fetch("/api/comments")
      ]);

    const responses = [
      usersResponse,
      postsResponse,
      commentsResponse
    ];

    for (const response of responses) {
      if (!response.ok) {
        throw new Error(`HTTP error: ${response.status}`);
      }
    }

    const [users, posts, comments] = await Promise.all(
      responses.map((response) => response.json())
    );

    return {
      users,
      posts,
      comments
    };
  } catch (error) {
    console.error("Dashboard loading failed:", error.message);

    throw error;
  }
}

loadDashboard()
  .then(console.log)
  .catch(console.error);
```

**Fetching dependent resources**

```javascript
async function loadUserPosts(userId) {
  const userResponse = await fetch(`/api/users/${userId}`);

  if (!userResponse.ok) {
    throw new Error("User not found");
  }

  const user = await userResponse.json();

  const postsResponse = await fetch(`/api/users/${user.id}/posts`);

  if (!postsResponse.ok) {
    throw new Error("Unable to load user posts");
  }

  const posts = await postsResponse.json();

  return {
    user,
    posts
  };
}
```

# 🗁 Promise Cancellation with AbortController

Promises do not have a built-in general-purpose cancellation method.

For operations that support cancellation, such as Fetch requests, use `AbortController`.

```javascript
const controller = new AbortController();

fetch("/api/users", {
  signal: controller.signal
})
  .then((response) => response.json())
  .then(console.log)
  .catch((error) => {
    if (error.name === "AbortError") {
      console.log("Request cancelled");
    } else {
      console.error(error.message);
    }
  });

controller.abort();
```

Calling `abort()` signals the operation to stop. The Fetch Promise rejects with an abort-related error.

**Request timeout with cancellation**

```javascript
async function fetchWithTimeout(url, timeoutMs) {
  const controller = new AbortController();

  const timer = setTimeout(() => {
    controller.abort();
  }, timeoutMs);

  try {
    const response = await fetch(url, {
      signal: controller.signal
    });

    if (!response.ok) {
      throw new Error(`HTTP error: ${response.status}`);
    }

    return await response.json();
  } catch (error) {
    if (error.name === "AbortError") {
      throw new Error("Request timed out");
    }

    throw error;
  } finally {
    clearTimeout(timer);
  }
}

fetchWithTimeout("/api/users", 5000)
  .then(console.log)
  .catch(console.error);
```

# 🗁 Promise Error Propagation

Errors propagate through a Promise chain until a rejection handler handles them.

```javascript
Promise.resolve("Start")
  .then((value) => {
    console.log(value);

    throw new Error("Something failed");
  })
  .then((value) => {
    console.log("This handler is skipped:", value);
  })
  .catch((error) => {
    console.error(error.message);
  })
  .then(() => {
    console.log("Chain continues");
  });
```

A rejection handler can recover from an error by returning a normal value.

**Errors in nested asynchronous operations**

Always return or await nested Promises when their completion and errors must be part of the outer operation.

Incorrect:

```javascript
function loadData() {
  return fetch("/api/users")
    .then((response) => {
      response.json().then((users) => {
        console.log(users);
      });
    });
}
```

The outer Promise does not wait for the nested JSON-processing Promise.

Correct:

```javascript
function loadData() {
  return fetch("/api/users")
    .then((response) => {
      if (!response.ok) {
        throw new Error("Unable to load users");
      }

      return response.json();
    })
    .then((users) => {
      console.log(users);

      return users;
    });
}
```

Returning the nested Promise ensures the outer chain waits for its completion and propagates its rejection.

# 🗁 Promise Microtasks and Event Loop

Promise callbacks are scheduled as microtasks.

Microtasks run after the current synchronous execution completes and before the next task from the task queue is processed.

```javascript
console.log("Start");

setTimeout(() => {
  console.log("Timer");
}, 0);

Promise.resolve().then(() => {
  console.log("Promise");
});

console.log("End");
```

Output:

```text
Start
End
Promise
Timer
```

**Execution flow**

```mermaid
flowchart TD
    A["Execute synchronous code"] --> B["Call stack becomes empty"]
    B --> C["Process microtask queue"]
    C --> D{"More microtasks?"}
    D -->|Yes| C
    D -->|No| E["Process next task"]
    E --> F["Continue event loop"]
```

Promise handlers, `queueMicrotask()` callbacks, and other microtask-producing operations participate in the microtask queue.

Microtasks are processed until the queue is empty before the event loop proceeds to another task.

# 🗁 Promise Executor and Callback Timing

The Promise executor runs immediately and synchronously.

Promise handlers registered with `.then()`, `.catch()`, or `.finally()` execute asynchronously as microtasks after the current synchronous code completes.

```javascript
console.log("Before");

const promise = new Promise((resolve) => {
  console.log("Executor");

  resolve("Resolved");
});

promise.then((value) => {
  console.log(value);
});

console.log("After");
```

Output:

```text
Before
Executor
After
Resolved
```

This distinction is important when debugging asynchronous execution order.

# 🗁 Promise Composition

Promise composition means combining smaller asynchronous operations into larger workflows.

**Reusable Promise functions**

```javascript
function getUser(id) {
  return fetch(`/api/users/${id}`)
    .then((response) => {
      if (!response.ok) {
        throw new Error("User not found");
      }

      return response.json();
    });
}

function getPosts(userId) {
  return fetch(`/api/users/${userId}/posts`)
    .then((response) => {
      if (!response.ok) {
        throw new Error("Posts not found");
      }

      return response.json();
    });
}

function getUserWithPosts(id) {
  return getUser(id)
    .then((user) => {
      return getPosts(user.id)
        .then((posts) => ({
          user,
          posts
        }));
    });
}

getUserWithPosts(1)
  .then(console.log)
  .catch(console.error);
```

**Combining Promises with async and await**

```javascript
async function getUserWithPosts(id) {
  const user = await getUser(id);
  const posts = await getPosts(user.id);

  return {
    user,
    posts
  };
}
```

Both approaches are valid. Choose the style that makes the dependency structure easiest to understand.

# 🗁 Common Promise Mistakes

* Forgetting to return a Promise from a `.then()` handler.
* Creating unnecessary nested Promises.
* Forgetting to handle rejected Promises.
* Assuming `fetch()` rejects automatically for HTTP error status codes.
* Using `Promise.all()` when every result must be collected despite failures.
* Using `Promise.race()` when the requirement is the first successful result.
* Assuming `Promise.race()` automatically cancels losing operations.
* Assuming `Promise.any()` rejects when the first input rejects.
* Using `await` outside an async function or supported module context.
* Forgetting to await an asynchronous function.
* Using sequential `await` for independent operations unnecessarily.
* Using `Promise` constructors when `Promise.resolve()` or an async function is sufficient.
* Returning from a callback without considering the next Promise value.
* Swallowing errors unintentionally inside `.catch()`.
* Forgetting that Promise executors run synchronously.
* Assuming Promise handlers run immediately.
* Using `setTimeout()` as a substitute for proper asynchronous coordination.
* Forgetting to clear timers when they are no longer needed.

# 🗁 Best Practices

* Prefer `async` and `await` for readable asynchronous workflows.
* Use Promise chaining when it provides a clear and concise structure.
* Always return Promises from `.then()` handlers when the chain depends on them.
* Use `try...catch` for errors in async functions.
* Check `response.ok` when using Fetch.
* Use `Promise.all()` for independent operations when all results are required.
* Use `Promise.allSettled()` when every operation's outcome must be inspected.
* Use `Promise.race()` when the first settled result matters.
* Use `Promise.any()` when the first successful result matters.
* Use `AbortController` to cancel supported operations.
* Avoid unnecessary Promise constructors.
* Avoid deeply nested `.then()` chains.
* Propagate errors instead of silently ignoring failures.
* Use meaningful error messages and appropriate error types.
* Avoid unnecessary sequential waits for independent operations.
* Keep asynchronous functions focused on a single responsibility.

# 🗁 Quick Reference

| Syntax | Description |
|---|---|
| `new Promise((resolve, reject) => {})` | Create a Promise |
| `resolve(value)` | Fulfill a Promise |
| `reject(error)` | Reject a Promise |
| `.then(callback)` | Handle fulfillment |
| `.catch(callback)` | Handle rejection |
| `.finally(callback)` | Execute cleanup after settlement |
| `Promise.resolve(value)` | Create or adopt a fulfilled Promise |
| `Promise.reject(error)` | Create a rejected Promise |
| `Promise.all([...])` | Wait for all inputs to fulfill |
| `Promise.allSettled([...])` | Wait for all inputs to settle |
| `Promise.race([...])` | Return the first settled result |
| `Promise.any([...])` | Return the first fulfilled result |
| `async function` | Declare a function that returns a Promise |
| `await promise` | Wait for a Promise inside an async context |
| `AbortController` | Signal cancellation to supported operations |

# 🗁 Further Reading

* [MDN: Using Promises](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Using_promises)
* [MDN: Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)
* [MDN: Promise.then()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise/then)
* [MDN: Promise.catch()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise/catch)
* [MDN: Promise.finally()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise/finally)
* [MDN: Promise.all()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise/all)
* [MDN: Promise.allSettled()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise/allSettled)
* [MDN: Promise.race()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise/race)
* [MDN: Promise.any()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise/any)
* [MDN: async function](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/async_function)
* [MDN: await](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/await)
* [MDN: Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API)
* [MDN: AbortController](https://developer.mozilla.org/en-US/docs/Web/API/AbortController)
* [MDN: Event Loop](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Event_loop)

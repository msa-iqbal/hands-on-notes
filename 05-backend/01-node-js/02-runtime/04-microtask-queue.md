# Node.js Microtask Queue

The Microtask Queue is an important part of JavaScript's asynchronous execution model. It manages high-priority callbacks that need to execute after the current JavaScript operation finishes and before the Event Loop proceeds with subsequent tasks.

In Node.js, understanding the Microtask Queue is essential for working with Promises, `async/await`, `queueMicrotask()`, and `process.nextTick()`.

# 🗁 What Is the Microtask Queue?

The Microtask Queue is a scheduling mechanism that stores microtasks waiting to execute.

A microtask is a callback scheduled to run at a microtask checkpoint after the currently executing JavaScript operation completes.

Common microtask mechanisms include:

* Promise `.then()` callbacks.
* Promise `.catch()` callbacks.
* Promise `.finally()` callbacks.
* `queueMicrotask()`.

Node.js also provides `process.nextTick()`, which uses a separate queue with special scheduling priority.

Example:

```javascript
console.log("Start");

Promise.resolve().then(() => {
  console.log("Promise callback");
});

console.log("End");
```

Output:

```text
Start
End
Promise callback
```

The Promise callback does not interrupt synchronous execution. It runs after the current synchronous JavaScript execution completes.

# 🗁 Why Does Node.js Need a Microtask Queue?

JavaScript applications frequently perform asynchronous operations.

Promises provide a way to handle asynchronous results without blocking the main JavaScript thread.

The Microtask Queue ensures that Promise callbacks execute at defined scheduling points.

Example:

```javascript
console.log("First");

Promise.resolve().then(() => {
  console.log("Second");
});

console.log("Third");
```

Output:

```text
First
Third
Second
```

The synchronous statements execute first. The Promise callback executes afterward during microtask processing.

# 🗁 Microtasks vs Tasks

JavaScript uses different scheduling mechanisms for different types of callbacks.

A useful conceptual distinction is:

**Tasks**

Examples include:

* Timer callbacks.
* I/O callbacks.
* `setImmediate()` callbacks.

These are scheduled through Node.js Event Loop mechanisms.

**Microtasks**

Examples include:

* Promise handlers.
* `queueMicrotask()` callbacks.

These are processed at microtask checkpoints.

Node.js also has the separate `process.nextTick()` queue.

| Feature | Tasks | Microtasks |
| --- | --- | --- |
| Scheduling | Event Loop phases | Microtask checkpoints |
| Examples | Timers, I/O, `setImmediate()` | Promises, `queueMicrotask()` |
| Processing | According to Event Loop scheduling | Before subsequent Event Loop work |
| Typical priority | Phase-dependent | Processed at microtask checkpoints |

The term *macrotask* is commonly used when explaining JavaScript scheduling, but Node.js internally organizes many callbacks through Event Loop phases rather than one universal task queue.

# 🗁 Promise Microtasks

Promise handlers are scheduled as microtasks.

Example:

```javascript
console.log("Start");

Promise.resolve().then(() => {
  console.log("Promise resolved");
});

console.log("End");
```

Output:

```text
Start
End
Promise resolved
```

The `.then()` handler executes after the current synchronous execution finishes.

**Promise Catch**

The `.catch()` handler is also scheduled as a microtask when a rejection is handled.

```javascript
console.log("Start");

Promise.reject(new Error("Something went wrong"))
  .catch((error) => {
    console.log(error.message);
  });

console.log("End");
```

Output:

```text
Start
End
Something went wrong
```

**Promise Finally**

The `.finally()` handler also executes through Promise reaction scheduling.

```javascript
console.log("Start");

Promise.resolve("Success")
  .finally(() => {
    console.log("Cleanup");
  })
  .then((result) => {
    console.log(result);
  });

console.log("End");
```

Output:

```text
Start
End
Cleanup
Success
```

# 🗁 queueMicrotask()

`queueMicrotask()` schedules a callback directly as a microtask.

Example:

```javascript
console.log("Start");

queueMicrotask(() => {
  console.log("Microtask executed");
});

console.log("End");
```

Output:

```text
Start
End
Microtask executed
```

It is useful when you need to schedule work using the microtask mechanism without creating a Promise.

**queueMicrotask() vs Promise.then()**

```javascript
queueMicrotask(() => {
  console.log("Using queueMicrotask");
});

Promise.resolve().then(() => {
  console.log("Using Promise");
});
```

Output:

```text
Using queueMicrotask
Using Promise
```

The callbacks execute in the order they are scheduled because both use the same V8 microtask queue.

# 🗁 process.nextTick()

Node.js provides `process.nextTick()` to schedule a callback in a separate next-tick queue.

Example:

```javascript
console.log("Start");

process.nextTick(() => {
  console.log("Next tick callback");
});

console.log("End");
```

Output:

```text
Start
End
Next tick callback
```

The callback does not execute immediately. It executes after the current operation completes at a Node.js next-tick processing point.

**Important characteristics:**

* It uses a queue separate from the standard V8 microtask queue.
* Node.js processes it before Promise microtasks at relevant scheduling points.
* It is useful for deferring callbacks until the current operation completes.
* Excessive recursive scheduling can prevent the Event Loop from progressing.

# 🗁 process.nextTick() vs queueMicrotask()

Both APIs schedule callbacks to execute after the current synchronous operation, but they use different scheduling mechanisms.

| Feature | process.nextTick() | queueMicrotask() |
| --- | --- | --- |
| Runtime | Node.js | JavaScript standard API |
| Queue | Next-tick queue | V8 microtask queue |
| Scheduling | Node.js-specific | Standard microtask scheduling |
| Priority | Processed before V8 microtasks at relevant checkpoints | Processed through V8 microtask processing |
| Common use | Node.js callback scheduling | General microtask scheduling |

Example:

```javascript
console.log("Start");

process.nextTick(() => {
  console.log("Next tick");
});

queueMicrotask(() => {
  console.log("Microtask");
});

console.log("End");
```

Typical output:

```text
Start
End
Next tick
Microtask
```

For portable JavaScript scheduling, prefer `queueMicrotask()` when a microtask is what you need.

Use `process.nextTick()` when Node.js-specific scheduling behavior is intentionally required.

# 🗁 Microtask Execution Order

Consider the following example:

```javascript
console.log("Start");

Promise.resolve().then(() => {
  console.log("Promise One");
});

queueMicrotask(() => {
  console.log("Microtask One");
});

Promise.resolve().then(() => {
  console.log("Promise Two");
});

console.log("End");
```

Output:

```text
Start
End
Promise One
Microtask One
Promise Two
```

The microtask callbacks execute in the order they are added to the V8 microtask queue.

The synchronous statements execute before the microtasks.

# 🗁 Microtasks Inside Microtasks

A microtask can schedule another microtask.

Example:

```javascript
console.log("Start");

queueMicrotask(() => {
  console.log("Microtask One");

  queueMicrotask(() => {
    console.log("Microtask Two");
  });
});

queueMicrotask(() => {
  console.log("Microtask Three");
});

console.log("End");
```

Output:

```text
Start
End
Microtask One
Microtask Three
Microtask Two
```

Execution process:

* The first microtask is scheduled.
* The third microtask is scheduled.
* Synchronous execution completes.
* The first microtask executes.
* It schedules another microtask.
* The already queued third microtask executes.
* The newly scheduled second microtask executes.

The microtask queue continues processing newly scheduled microtasks until it becomes empty.

# 🗁 Microtasks and Timers

Microtasks are processed before the Event Loop proceeds to subsequent scheduled task callbacks at the relevant microtask checkpoint.

Example:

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

The Promise callback executes before the timer callback.

This is because Promise handlers are processed as microtasks after the current synchronous execution completes.

# 🗁 Microtasks and setImmediate()

Consider:

```javascript
console.log("Start");

setImmediate(() => {
  console.log("Immediate");
});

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
Immediate
```

The Promise microtask executes before the Event Loop proceeds to the Check phase callback.

# 🗁 Microtasks and async/await

The `async/await` syntax is built on top of Promises.

When an `async` function reaches an `await` expression, its continuation is scheduled through Promise reaction processing.

Example:

```javascript
async function execute() {
  console.log("Inside async function");

  await Promise.resolve();

  console.log("After await");
}

console.log("Start");

execute();

console.log("End");
```

Output:

```text
Start
Inside async function
End
After await
```

Execution process:

* The main script begins.
* `execute()` is called.
* The function executes synchronously until it reaches `await`.
* The continuation after `await` is scheduled.
* The function returns control to the caller.
* The main script continues.
* The main script finishes.
* The continuation executes as Promise-based microtask work.

# 🗁 Microtask Queue and Event Loop

The Event Loop and Microtask Queue work together.

A simplified execution model:

```text
           JavaScript Execution
                    |
                    v
              Call Stack
                    |
                    v
          Current Operation Ends
                    |
                    v
          process.nextTick Queue
                    |
                    v
           V8 Microtask Queue
                    |
                    v
          Microtasks Completed
                    |
                    v
           Event Loop Continues
                    |
                    v
           Next Scheduled Work
```

This diagram illustrates the common scheduling relationship, not every internal checkpoint.

Node.js processes next-tick callbacks and V8 microtasks at defined points. Their exact interaction depends on the current execution context.

# 🗁 Microtask Starvation

Microtask starvation occurs when microtasks continuously schedule more microtasks and prevent the Event Loop from progressing to other work.

Example:

```javascript
function scheduleMicrotask() {
  queueMicrotask(() => {
    console.log("Microtask executed");

    scheduleMicrotask();
  });
}

scheduleMicrotask();

setTimeout(() => {
  console.log("Timer executed");
}, 1000);
```

The microtask callback continuously schedules another microtask.

Because the microtask queue never becomes empty, the timer callback may never get an opportunity to execute.

This can cause:

* Delayed timers.
* Delayed I/O callbacks.
* Increased application latency.
* An unresponsive application.

**Preventing Microtask Starvation**

Avoid scheduling an unlimited chain of microtasks.

For cooperative scheduling, divide large workloads into smaller units and yield to the Event Loop when appropriate.

Example:

```javascript
function processItems(items) {
  let index = 0;

  function processBatch() {
    const end = Math.min(index + 100, items.length);

    while (index < end) {
      console.log(items[index]);
      index++;
    }

    if (index < items.length) {
      setImmediate(processBatch);
    }
  }

  processBatch();
}

processItems(Array.from({ length: 500 }, (_, index) => index));
```

This processes items in batches and allows other Event Loop work to run between batches.

# 🗁 Recursive process.nextTick()

Excessive recursive `process.nextTick()` scheduling can also starve the Event Loop.

Example:

```javascript
function scheduleNextTick() {
  process.nextTick(() => {
    console.log("Next tick executed");

    scheduleNextTick();
  });
}

scheduleNextTick();

setTimeout(() => {
  console.log("Timer executed");
}, 1000);
```

The next-tick queue continuously receives new callbacks.

The Event Loop may not get an opportunity to process timers or I/O callbacks.

Avoid uncontrolled recursive next-tick scheduling.

# 🗁 Error Handling in Microtasks

Promise rejections should be handled explicitly.

Example:

```javascript
Promise.reject(new Error("Database connection failed"))
  .catch((error) => {
    console.error("Handled:", error.message);
  });
```

Output:

```text
Handled: Database connection failed
```

For `queueMicrotask()`, exceptions are reported as uncaught exceptions rather than automatically becoming rejected Promises.

Example:

```javascript
queueMicrotask(() => {
  throw new Error("Microtask error");
});
```

Use appropriate error handling for the scheduling mechanism you choose.

# 🗁 Common Misconceptions

**Promises execute immediately.**

Incorrect. The Promise executor executes synchronously, but Promise handlers execute asynchronously through microtask scheduling.

**process.nextTick() and queueMicrotask() use the same queue.**

Incorrect. Node.js maintains a separate next-tick queue and V8 microtask queue.

**All microtasks execute after timers.**

Incorrect. Microtasks are processed at defined checkpoints before subsequent Event Loop work.

**Microtasks can interrupt synchronous JavaScript.**

Incorrect. Microtasks execute after the current JavaScript operation completes.

**Microtasks always improve performance.**

Incorrect. Excessive microtask scheduling can starve the Event Loop and reduce application responsiveness.

# 🗁 Best Practices

* Understand Promise-based microtask scheduling.
* Prefer `queueMicrotask()` for portable microtask scheduling.
* Use `process.nextTick()` only when its Node.js-specific behavior is required.
* Avoid recursively scheduling unlimited microtasks.
* Handle Promise rejections explicitly.
* Understand how `async/await` schedules continuation work.
* Avoid performing expensive synchronous operations inside microtasks.
* Use `setImmediate()` when work should yield to the Event Loop.
* Test scheduling behavior using the Node.js version used in production.

# 🗁 Practical Exercises

* Create a Promise using `Promise.resolve()`.
* Compare `.then()`, `.catch()`, and `.finally()`.
* Schedule callbacks using `queueMicrotask()`.
* Schedule callbacks using `process.nextTick()`.
* Compare `process.nextTick()` with `queueMicrotask()`.
* Combine Promise callbacks with `setTimeout()`.
* Combine Promise callbacks with `setImmediate()`.
* Create nested microtasks and observe execution order.
* Use `async/await` and observe execution around `await`.
* Create a microtask starvation example.
* Create a recursive `process.nextTick()` example.
* Implement batch processing using `setImmediate()`.

# 🗁 Key Takeaways

* The Microtask Queue manages callbacks scheduled for microtask processing.
* Promise handlers execute as microtasks.
* `queueMicrotask()` schedules callbacks directly into the V8 microtask queue.
* Node.js maintains a separate `process.nextTick()` queue.
* Next-tick callbacks are processed before V8 microtasks at relevant checkpoints.
* Microtasks execute after the current JavaScript operation completes.
* Microtasks are processed before subsequent Event Loop work at defined checkpoints.
* `async/await` uses Promise-based scheduling.
* Excessive microtask scheduling can cause Event Loop starvation.
* Proper scheduling improves application responsiveness and performance.

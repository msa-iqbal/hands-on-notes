# Node.js Events Module

The Node.js Events module provides an event-driven programming system that allows objects to communicate by emitting and responding to events.

Event-driven programming is a programming paradigm in which application behavior is controlled by events and the handlers registered to respond to them.

Node.js uses events extensively throughout its runtime and built-in APIs.

For example:

* An HTTP server emits an event when it receives a request.
* A filesystem stream emits events when data becomes available.
* A socket emits an event when a connection is established.
* A process emits events when it receives termination signals.

The Events module is especially useful for building asynchronous applications, event-driven architectures, custom event systems, and reusable application components.

# 🗁 What Is Event-Driven Programming?

Event-driven programming organizes application behavior around events.

An event represents something that happens during program execution.

Examples:

* A user registers an account.
* A file finishes loading.
* A database connection becomes available.
* A payment is completed.
* A server receives a request.
* A background job fails.

When an event occurs, interested parts of the application can execute registered event handlers.

Basic architecture:

```text
       Event Emitter
            |
            | Emits Event
            v
       Event Listener
            |
            | Executes
            v
       Event Handler
            |
            v
       Application Logic
```

This approach helps separate the component that produces an event from the components that respond to it.

# 🗁 What Is the EventEmitter?

`EventEmitter` is the primary class provided by the Node.js Events module.

It allows an object to:

* Register event listeners.
* Emit events.
* Pass data to listeners.
* Remove listeners.
* Execute listeners once.
* Inspect registered listeners.

Example:

```javascript
import { EventEmitter } from "node:events";

const emitter = new EventEmitter();

emitter.on("message", () => {
  console.log("Message event received");
});

emitter.emit("message");
```

Output:

```text
Message event received
```

The `on()` method registers a listener, while `emit()` triggers the event.

# 🗁 Importing the Events Module

The Events module is built into Node.js.

No external installation is required.

**ES Modules**

```javascript
import { EventEmitter } from "node:events";
```

**CommonJS**

```javascript
const { EventEmitter } = require("node:events");
```

You can also import the module as an object:

```javascript
import events from "node:events";

const emitter = new events.EventEmitter();
```

The named import is generally clearer when you only need `EventEmitter`.

# 🗁 Creating an EventEmitter Instance

Create an instance using the `EventEmitter` class.

Example:

```javascript
import { EventEmitter } from "node:events";

const emitter = new EventEmitter();

console.log(emitter);
```

Each instance maintains its own registered event listeners.

You can create multiple independent emitters.

```javascript
const userEvents = new EventEmitter();

const orderEvents = new EventEmitter();

const paymentEvents = new EventEmitter();
```

This is useful when different application components need separate event systems.

# 🗁 Registering Event Listeners with on()

The `on()` method registers a listener for a specific event.

Syntax:

```javascript
emitter.on(eventName, listener);
```

Example:

```javascript
import { EventEmitter } from "node:events";

const emitter = new EventEmitter();

emitter.on("login", () => {
  console.log("User logged in");
});

emitter.emit("login");
```

Output:

```text
User logged in
```

You can register multiple listeners for the same event.

```javascript
emitter.on("login", () => {
  console.log("Listener One");
});

emitter.on("login", () => {
  console.log("Listener Two");
});

emitter.emit("login");
```

Output:

```text
Listener One
Listener Two
```

Listeners are called synchronously in the order they were registered by default.

# 🗁 Passing Arguments to Event Listeners

The `emit()` method accepts additional arguments.

These arguments are passed to the registered listeners.

Example:

```javascript
import { EventEmitter } from "node:events";

const emitter = new EventEmitter();

emitter.on("userCreated", (user) => {
  console.log("User ID:", user.id);
  console.log("Username:", user.name);
});

emitter.emit("userCreated", {
  id: 101,
  name: "John",
});
```

Output:

```text
User ID: 101
Username: John
```

You can pass multiple arguments.

```javascript
emitter.on("message", (sender, message) => {
  console.log(`${sender}: ${message}`);
});

emitter.emit("message", "John", "Hello!");
```

Output:

```text
John: Hello!
```

This allows event producers to provide useful information to event consumers.

# 🗁 Registering One-Time Listeners with once()

The `once()` method registers a listener that executes only once.

After the first execution, the listener is automatically removed.

Example:

```javascript
import { EventEmitter } from "node:events";

const emitter = new EventEmitter();

emitter.once("connected", () => {
  console.log("Connection established");
});

emitter.emit("connected");
emitter.emit("connected");
```

Output:

```text
Connection established
```

The listener runs only for the first event emission.

This is useful for:

* Initializing a resource once.
* Handling the first successful connection.
* Running one-time setup operations.
* Waiting for a one-time application event.

# 🗁 Removing Event Listeners with off()

The `off()` method removes a previously registered listener.

It is an alias for `removeListener()`.

Example:

```javascript
import { EventEmitter } from "node:events";

const emitter = new EventEmitter();

function handleMessage() {
  console.log("Message received");
}

emitter.on("message", handleMessage);

emitter.emit("message");

emitter.off("message", handleMessage);

emitter.emit("message");
```

Output:

```text
Message received
```

The second event does not execute the removed listener.

**Important:** You must provide the same function reference that was originally registered.

This will not work:

```javascript
emitter.on("message", () => {
  console.log("Message received");
});

emitter.off("message", () => {
  console.log("Message received");
});
```

The two arrow functions are different function objects.

# 🗁 Removing All Listeners

The `removeAllListeners()` method removes listeners associated with an event.

Example:

```javascript
import { EventEmitter } from "node:events";

const emitter = new EventEmitter();

emitter.on("message", () => {
  console.log("Listener One");
});

emitter.on("message", () => {
  console.log("Listener Two");
});

emitter.removeAllListeners("message");

emitter.emit("message");
```

No output is produced because the listeners have been removed.

You can also remove all listeners from the emitter:

```javascript
emitter.removeAllListeners();
```

Use this carefully. Removing listeners registered by other components can break their expected behavior.

# 🗁 Event Listener Execution Order

By default, EventEmitter executes listeners synchronously in registration order.

Example:

```javascript
import { EventEmitter } from "node:events";

const emitter = new EventEmitter();

emitter.on("task", () => {
  console.log("First listener");
});

emitter.on("task", () => {
  console.log("Second listener");
});

emitter.on("task", () => {
  console.log("Third listener");
});

console.log("Before event");

emitter.emit("task");

console.log("After event");
```

Output:

```text
Before event
First listener
Second listener
Third listener
After event
```

This behavior is important when reasoning about execution order in Node.js.

# 🗁 Asynchronous Event Listeners

EventEmitter does not automatically wait for asynchronous listeners.

A listener can be declared with `async`, but `emit()` does not await the returned Promise.

Example:

```javascript
import { EventEmitter } from "node:events";

const emitter = new EventEmitter();

emitter.on("task", async () => {
  await new Promise((resolve) => {
    setTimeout(resolve, 1000);
  });

  console.log("Async task completed");
});

emitter.emit("task");

console.log("Event emitted");
```

Output:

```text
Event emitted
Async task completed
```

The event emission completes without waiting for the asynchronous listener.

If the application must wait for asynchronous work, explicitly manage the returned Promises.

Example:

```javascript
const listeners = emitter.listeners("task");

await Promise.all(
  listeners.map((listener) => listener())
);
```

This is a simplified approach for directly invoking listeners. In a production event system, define an explicit asynchronous dispatch abstraction rather than depending on the internal listener list.

# 🗁 Prepending Event Listeners

The `prependListener()` method registers a listener at the beginning of the listener list.

Example:

```javascript
import { EventEmitter } from "node:events";

const emitter = new EventEmitter();

emitter.on("message", () => {
  console.log("Normal listener");
});

emitter.prependListener("message", () => {
  console.log("Prepended listener");
});

emitter.emit("message");
```

Output:

```text
Prepended listener
Normal listener
```

The `prependOnceListener()` method provides the same ordering behavior for a one-time listener.

```javascript
emitter.prependOnceListener("message", () => {
  console.log("Runs once before other listeners");
});
```

These methods are useful when a listener must execute before existing listeners.

# 🗁 EventEmitter Error Handling

The `error` event has special behavior in Node.js.

If an EventEmitter emits an `error` event without a registered error listener, Node.js throws the error and the process may terminate.

Example:

```javascript
import { EventEmitter } from "node:events";

const emitter = new EventEmitter();

emitter.on("error", (error) => {
  console.error("Error:", error.message);
});

emitter.emit(
  "error",
  new Error("Something went wrong")
);
```

Output:

```text
Error: Something went wrong
```

Always register an appropriate error handler when working with emitters that may emit `error`.

**Important:** A listener for an unrelated event does not handle the special `error` event.

```javascript
emitter.on("message", () => {
  console.log("Message received");
});
```

This does not prevent an unhandled `error` event from throwing.

# 🗁 EventEmitter Special Events

Some EventEmitter event names have special behavior.

| Event | Behavior |
| --- | --- |
| `error` | Unhandled errors are thrown |
| `newListener` | Emitted before a new listener is added |
| `removeListener` | Emitted after a listener is removed |

Example using `newListener`:

```javascript
import { EventEmitter } from "node:events";

const emitter = new EventEmitter();

emitter.on("newListener", (eventName) => {
  console.log("New listener:", eventName);
});

emitter.on("message", () => {
  console.log("Message received");
});
```

Output:

```text
New listener: message
```

The `newListener` event is emitted before the new listener is added.

# 🗁 Inspecting Event Listeners

EventEmitter provides methods for inspecting registered listeners.

**listenerCount()**

Returns the number of listeners for an event.

```javascript
const count = emitter.listenerCount("message");

console.log(count);
```

**listeners()**

Returns an array containing the registered listener functions.

```javascript
const listeners = emitter.listeners("message");

console.log(listeners);
```

**eventNames()**

Returns an array of event names that currently have registered listeners.

```javascript
const names = emitter.eventNames();

console.log(names);
```

**rawListeners()**

Returns the underlying listener functions, including internal wrappers used for one-time listeners.

```javascript
const raw = emitter.rawListeners("message");

console.log(raw);
```

These methods are useful for debugging and monitoring custom event systems.

# 🗁 Setting the Maximum Listener Limit

EventEmitter provides a default maximum listener threshold of 10 listeners per event.

Adding more listeners than the configured threshold produces a warning.

This is not a hard limit. It is intended to help identify possible listener leaks.

Example:

```javascript
import { EventEmitter } from "node:events";

const emitter = new EventEmitter();

emitter.setMaxListeners(20);

console.log(emitter.getMaxListeners());
```

You can also configure the maximum listener count when creating an emitter.

```javascript
const emitter = new EventEmitter({
  captureRejections: true,
});
```

For multiple emitters, use `events.setMaxListeners()` where appropriate.

Do not increase listener limits simply to hide warnings. Investigate whether listeners are being registered repeatedly without being removed.

# 🗁 EventEmitter and Memory Leaks

An event listener holds a reference to its function and potentially to objects captured by that function.

If listeners are registered repeatedly and never removed, they may prevent objects from being garbage-collected.

Example of a potential problem:

```javascript
function subscribe(emitter) {
  emitter.on("update", () => {
    console.log("Updated");
  });
}
```

Repeated calls register additional listeners.

Better approach:

```javascript
function handleUpdate() {
  console.log("Updated");
}

emitter.on("update", handleUpdate);

// Later, when no longer needed:
emitter.off("update", handleUpdate);
```

Good listener lifecycle management helps prevent memory leaks.

# 🗁 EventEmitter with Promises

Node.js provides the `once()` utility in the Events module, which can return a Promise that resolves when a specified event occurs.

Example:

```javascript
import {
  EventEmitter,
  once,
} from "node:events";

const emitter = new EventEmitter();

async function waitForConnection() {
  const [connection] = await once(
    emitter,
    "connected"
  );

  console.log("Connected:", connection);
}

waitForConnection();

emitter.emit("connected", {
  id: 101,
});
```

Output:

```text
Connected: { id: 101 }
```

The Promise resolves with an array containing the event arguments.

This is useful when integrating event-based APIs with `async`/`await`.

The `once()` utility also rejects if the emitter emits an `error` event before the requested event occurs.

# 🗁 Using events.on() as an Async Iterator

Node.js also provides an `on()` utility that returns an async iterator for an event.

This allows event streams to be consumed using `for await...of`.

Example:

```javascript
import {
  EventEmitter,
  on,
} from "node:events";

const emitter = new EventEmitter();

async function listenForMessages() {
  for await (const [message] of on(emitter, "message")) {
    console.log("Received:", message);
  }
}

listenForMessages();

emitter.emit("message", "Hello");
emitter.emit("message", "Welcome");
```

Output:

```text
Received: Hello
Received: Welcome
```

This approach is useful when event processing naturally fits asynchronous iteration.

The iterator can be stopped using its supported `close` mechanism, such as breaking out of the loop. An optional `AbortSignal` can also be used to stop waiting for events.

# 🗁 Custom EventEmitter Classes

You can extend EventEmitter to create reusable event-driven classes.

Example:

```javascript
import { EventEmitter } from "node:events";

class UserService extends EventEmitter {
  createUser(user) {
    console.log("Creating user:", user.name);

    this.emit("userCreated", user);
  }
}

const userService = new UserService();

userService.on("userCreated", (user) => {
  console.log("User created:", user.name);
});

userService.createUser({
  id: 1,
  name: "John",
});
```

Output:

```text
Creating user: John
User created: John
```

Extending EventEmitter is useful when an object needs to expose an event-based interface.

# 🗁 Event-Driven Application Architecture

EventEmitter can help separate application components.

Consider an order processing system.

When an order is created, several independent components may need to react:

* Send a confirmation email.
* Update analytics.
* Record an audit event.
* Notify a warehouse.
* Update application metrics.

Instead of placing all operations inside the order creation method, the service can emit an event.

Example:

```javascript
import { EventEmitter } from "node:events";

const orderEvents = new EventEmitter();

function createOrder(order) {
  console.log("Order created:", order.id);

  orderEvents.emit("orderCreated", order);
}

orderEvents.on("orderCreated", (order) => {
  console.log("Sending confirmation email:", order.id);
});

orderEvents.on("orderCreated", (order) => {
  console.log("Updating analytics:", order.id);
});

createOrder({
  id: 101,
  total: 250,
});
```

Output:

```text
Order created: 101
Sending confirmation email: 101
Updating analytics: 101
```

This reduces direct coupling between the order service and its consumers.

However, ordinary EventEmitter events are in-process events. They are not automatically persistent, distributed, or reliable across application restarts.

For durable background processing or communication between services, use an appropriate message broker or job queue.

# 🗁 EventEmitter vs EventTarget

Node.js supports both EventEmitter and EventTarget.

They provide event-based communication but have different APIs.

| Feature | EventEmitter | EventTarget |
| --- | --- | --- |
| API style | Node.js-specific | Web-standard |
| Register listener | `on()` | `addEventListener()` |
| Remove listener | `off()` | `removeEventListener()` |
| Emit event | `emit()` | `dispatchEvent()` |
| Listener arguments | Arbitrary arguments | Event object |
| Error behavior | Special `error` event | Different event error handling |
| Common usage | Node.js APIs | Browser-compatible event APIs |

Example using EventTarget:

```javascript
const target = new EventTarget();

target.addEventListener("message", (event) => {
  console.log(event.detail);
});

target.dispatchEvent(
  new CustomEvent("message", {
    detail: "Hello",
  })
);
```

`CustomEvent` is available in modern Node.js versions.

Use the event interface that best fits the API or system you are integrating with.

# 🗁 EventEmitter and the Node.js Event Loop

EventEmitter listeners execute synchronously by default.

This is different from the asynchronous scheduling performed by timers, I/O callbacks, and Promise reactions.

Example:

```javascript
import { EventEmitter } from "node:events";

const emitter = new EventEmitter();

emitter.on("task", () => {
  console.log("Event listener");
});

console.log("Start");

emitter.emit("task");

console.log("End");
```

Output:

```text
Start
Event listener
End
```

The listener executes immediately during the `emit()` call.

If a listener schedules asynchronous work, that work follows the corresponding event loop scheduling rules.

Understanding this distinction is important when designing asynchronous Node.js applications.

# 🗁 Common Mistakes

**Registering Anonymous Functions When Removal Is Required**

Removing a listener requires the same function reference used during registration.

**Forgetting to Handle the error Event**

An unhandled `error` event can terminate the process.

**Assuming emit() Awaits Async Listeners**

`emit()` does not wait for Promises returned by asynchronous listeners.

**Registering Listeners Repeatedly**

Repeated registration can create duplicate execution and memory leaks.

**Ignoring Listener Order**

Listeners execute synchronously in registration order by default.

**Treating EventEmitter as a Message Queue**

EventEmitter does not provide persistence, retries, delivery guarantees, or cross-process communication.

**Increasing the Listener Limit Without Investigation**

Listener warnings may indicate that listeners are not being cleaned up correctly.

# 🗁 Best Practices

* Use meaningful and consistent event names.
* Keep event payloads structured and predictable.
* Register error handlers where needed.
* Remove listeners when their lifecycle ends.
* Use `once()` for one-time events.
* Avoid registering duplicate listeners.
* Keep event handlers focused on specific responsibilities.
* Do not assume asynchronous listeners are automatically awaited.
* Handle rejected Promises from asynchronous listeners.
* Avoid using EventEmitter as a replacement for durable messaging infrastructure.
* Document important application events and their payloads.
* Monitor listener counts when debugging memory-related problems.

# 🗁 Practical Exercises

* Create an EventEmitter instance.
* Register a listener using `on()`.
* Emit an event using `emit()`.
* Register multiple listeners for one event.
* Pass arguments to event listeners.
* Register a one-time listener using `once()`.
* Remove a listener using `off()`.
* Remove all listeners for an event.
* Use `prependListener()` to change listener execution order.
* Handle the special `error` event.
* Inspect listeners using `listeners()`.
* Count listeners using `listenerCount()`.
* Build a custom class extending EventEmitter.
* Create a user registration event system.
* Build an order-created event system.
* Convert an event-based workflow into an async iterator.
* Implement listener cleanup to prevent memory leaks.
* Handle asynchronous event listener failures.
* Design an in-process notification system.

# 🗁 Key Takeaways

* The `node:events` module provides event-driven programming functionality.
* `EventEmitter` is the primary class for creating custom event systems.
* `on()` registers event listeners.
* `emit()` triggers events and passes arguments to listeners.
* `once()` registers a listener that executes only once.
* `off()` removes a previously registered listener.
* EventEmitter listeners execute synchronously by default.
* Asynchronous listeners are not automatically awaited.
* The special `error` event requires appropriate handling.
* Listener management is important for preventing memory leaks.
* EventEmitter supports decoupled communication between application components.
* EventEmitter is an in-process mechanism, not a durable distributed messaging system.

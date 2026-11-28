# AbortController and AbortSignal

The **AbortController API** allows JavaScript to cancel asynchronous operations that support cancellation through an `AbortSignal`.

It is commonly used with the Fetch API to cancel HTTP requests.

For example, an application might need to cancel a request when:

* A user navigates away from a page.
* A search query changes before the previous request finishes.
* A component is removed from the DOM.
* A request is no longer needed.
* An operation exceeds a specified timeout.

AbortController helps prevent unnecessary network activity and resource consumption.

# 🗁 What Is AbortSignal?

An **AbortSignal** is an object that communicates cancellation requests to an asynchronous operation.

An AbortController creates and manages its associated AbortSignal.

The relationship is:

* `AbortController` initiates cancellation.
* `AbortSignal` communicates cancellation.
* The asynchronous operation listens to the signal and responds to cancellation.

# 🗁 Creating an AbortController

Use the `AbortController` constructor to create a controller.

```javascript
const controller = new AbortController();

console.log(controller);
```

Access its associated signal through the `signal` property.

```javascript
const controller = new AbortController();

const signal = controller.signal;

console.log(signal);
```

The signal can be passed to Fetch or another API that supports AbortSignal.

# 🗁 Basic Fetch Cancellation

The `signal` option connects an AbortSignal to a Fetch request.

Call `controller.abort()` to cancel the operation.

```javascript
const controller = new AbortController();

fetch("/api/users", {
  signal: controller.signal
})
  .then((response) => response.json())
  .then((users) => {
    console.log(users);
  })
  .catch((error) => {
    console.error(error);
  });

controller.abort();
```

In this example, the request is cancelled immediately after it starts.

The Fetch Promise rejects when the request is aborted.

# 🗁 Understanding controller.abort()

The `abort()` method signals that an operation should be cancelled.

```javascript
const controller = new AbortController();

controller.abort();
```

It accepts an optional reason.

```javascript
const controller = new AbortController();

controller.abort("User cancelled the request");
```

The supplied reason becomes available through the signal's `reason` property.

```javascript
console.log(controller.signal.aborted);
console.log(controller.signal.reason);
```

Once an AbortController has been aborted, its signal remains aborted permanently.

Create a new controller for a new independent operation.

# 🗁 AbortSignal Properties

The AbortSignal interface provides information about cancellation.

| Property | Description |
| --- | --- |
| `signal.aborted` | Indicates whether cancellation has been requested |
| `signal.reason` | Contains the cancellation reason |
| `signal.onabort` | Event handler for the abort event |

Example:

```javascript
const controller = new AbortController();

const signal = controller.signal;

console.log(signal.aborted);

controller.abort();

console.log(signal.aborted);
console.log(signal.reason);
```

Before cancellation, `aborted` is `false`.

After cancellation, it becomes `true`.

# 🗁 AbortSignal Methods

The AbortSignal interface provides methods for responding to cancellation.

**throwIfAborted()**

The `throwIfAborted()` method throws the signal's abort reason if the signal has already been aborted.

```javascript
const controller = new AbortController();

const signal = controller.signal;

controller.abort();

try {
  signal.throwIfAborted();
} catch (error) {
  console.error("Operation aborted:", error);
}
```

This is useful when implementing custom asynchronous operations.

# 🗁 Listening for Abort Events

An AbortSignal emits an `abort` event when its controller is aborted.

Use `addEventListener()` to listen for the event.

```javascript
const controller = new AbortController();

const signal = controller.signal;

signal.addEventListener("abort", () => {
  console.log("Operation cancelled");
});

controller.abort();
```

The event is useful when custom operations need to perform cleanup.

# 🗁 Handling Fetch Cancellation

When a Fetch request is aborted, its Promise rejects.

The rejection is commonly an `AbortError` DOMException when using the default abort reason.

```javascript
async function getUsers() {
  const controller = new AbortController();

  try {
    const response = await fetch("/api/users", {
      signal: controller.signal
    });

    if (!response.ok) {
      throw new Error(`HTTP Error: ${response.status}`);
    }

    return await response.json();
  } catch (error) {
    if (error.name === "AbortError") {
      console.log("Request was cancelled");
      return null;
    }

    throw error;
  }
}
```

For custom abort reasons, the rejection may contain the supplied reason rather than an `AbortError`.

When handling cancellation, checking the signal's state or reason can be more reliable than assuming every cancellation error has the same name.

# 🗁 Cancelling a Request After a Timeout

A request sometimes needs a maximum execution time.

You can combine AbortController with `setTimeout()` to implement a timeout manually.

```javascript
async function fetchWithTimeout(url, timeout = 5000) {
  const controller = new AbortController();

  const timer = setTimeout(() => {
    controller.abort();
  }, timeout);

  try {
    const response = await fetch(url, {
      signal: controller.signal
    });

    if (!response.ok) {
      throw new Error(`HTTP Error: ${response.status}`);
    }

    return await response.json();
  } finally {
    clearTimeout(timer);
  }
}
```

Usage:

```javascript
fetchWithTimeout("/api/users", 5000)
  .then((users) => {
    console.log(users);
  })
  .catch((error) => {
    console.error(error);
  });
```

The timer is cleared when the operation finishes, preventing an unnecessary later abort.

# 🗁 AbortSignal.timeout()

Modern browsers provide `AbortSignal.timeout()` as a convenient way to create a signal that automatically aborts after a specified number of milliseconds.

```javascript
const signal = AbortSignal.timeout(5000);

const response = await fetch("/api/users", {
  signal
});
```

This example aborts the request if the timeout is reached before the operation completes.

The timeout reason is a `TimeoutError` DOMException.

Example:

```javascript
try {
  const response = await fetch("/api/users", {
    signal: AbortSignal.timeout(5000)
  });

  const users = await response.json();

  console.log(users);
} catch (error) {
  if (error.name === "TimeoutError") {
    console.log("Request timed out");
  } else {
    console.error(error);
  }
}
```

Unlike a manually created timer, `AbortSignal.timeout()` does not require explicit timer cleanup.

Its timeout uses active time, which can pause while a document is suspended or stored in the back-forward cache.

# 🗁 AbortSignal.any()

The `AbortSignal.any()` static method combines multiple AbortSignals into one signal.

The combined signal aborts when any of its input signals aborts.

```javascript
const controller = new AbortController();

const timeoutSignal = AbortSignal.timeout(5000);

const signal = AbortSignal.any([
  controller.signal,
  timeoutSignal
]);

const response = await fetch("/api/users", {
  signal
});
```

In this example, the request is cancelled when either:

* The controller is manually aborted.
* The timeout signal aborts.

This is useful when an operation has multiple cancellation conditions.

# 🗁 Cancelling a Search Request

A common frontend use case is cancelling an outdated search request.

For example, when a user types a new search query, the previous request may no longer be useful.

```javascript
let controller;

async function searchUsers(query) {
  if (controller) {
    controller.abort();
  }

  controller = new AbortController();

  try {
    const response = await fetch(
      `/api/users?search=${encodeURIComponent(query)}`,
      {
        signal: controller.signal
      }
    );

    if (!response.ok) {
      throw new Error(`HTTP Error: ${response.status}`);
    }

    const users = await response.json();

    console.log(users);
  } catch (error) {
    if (error.name === "AbortError") {
      console.log("Previous search cancelled");
      return;
    }

    console.error(error);
  }
}
```

Each new search cancels the previous request before starting another.

This reduces unnecessary work when users type quickly.

# 🗁 Cancelling Requests During Component Cleanup

In frontend applications, components may initiate network requests when they are mounted.

When a component is removed, its request may no longer be necessary.

With React, an AbortController can be used inside an effect.

```javascript
import { useEffect, useState } from "react";

function Users() {
  const [users, setUsers] = useState([]);

  useEffect(() => {
    const controller = new AbortController();

    async function loadUsers() {
      try {
        const response = await fetch("/api/users", {
          signal: controller.signal
        });

        if (!response.ok) {
          throw new Error(`HTTP Error: ${response.status}`);
        }

        const data = await response.json();

        setUsers(data);
      } catch (error) {
        if (error.name !== "AbortError") {
          console.error(error);
        }
      }
    }

    loadUsers();

    return () => {
      controller.abort();
    };
  }, []);

  return (
    <ul>
      {users.map((user) => (
        <li key={user.id}>{user.name}</li>
      ))}
    </ul>
  );
}
```

The cleanup function aborts the request when the effect is cleaned up.

This helps prevent unnecessary work and updates from outdated requests.

# 🗁 Cancelling Multiple Fetch Requests

A single AbortSignal can be shared across multiple Fetch requests.

Aborting its controller cancels all associated operations that are still using that signal.

```javascript
const controller = new AbortController();

const options = {
  signal: controller.signal
};

const usersPromise = fetch("/api/users", options);
const productsPromise = fetch("/api/products", options);
const ordersPromise = fetch("/api/orders", options);

controller.abort();
```

All three requests are associated with the same cancellation signal.

This is useful when multiple requests belong to one operation, such as loading a dashboard.

# 🗁 Custom Asynchronous Operations

AbortSignal is not limited to Fetch.

You can use it in your own asynchronous functions.

```javascript
function performTask({ signal }) {
  return new Promise((resolve, reject) => {
    signal.throwIfAborted();

    const timer = setTimeout(() => {
      resolve("Task completed");
    }, 3000);

    signal.addEventListener(
      "abort",
      () => {
        clearTimeout(timer);
        reject(signal.reason);
      },
      { once: true }
    );
  });
}
```

Usage:

```javascript
const controller = new AbortController();

performTask({
  signal: controller.signal
})
  .then(console.log)
  .catch(console.error);

controller.abort();
```

The function checks whether the operation was already aborted and listens for future cancellation.

For complex custom operations, cancellation should also release resources and stop ongoing work where possible.

# 🗁 AbortController vs AbortSignal

| Feature | AbortController | AbortSignal |
| --- | --- | --- |
| Purpose | Initiates cancellation | Communicates cancellation |
| Creation | `new AbortController()` | Created by a controller or static methods |
| Main property | `signal` | `aborted`, `reason` |
| Main method | `abort()` | `throwIfAborted()` |
| Event | No abort event interface of its own | Emits `abort` |
| Usage | Controls cancellation | Passed to asynchronous operations |

The controller manages cancellation, while the signal communicates it to the operation.

# 🗁 Common Mistakes

**Reusing an aborted controller**

An aborted signal cannot be reset.

Create a new controller for each independent operation.

```javascript
const firstController = new AbortController();

firstController.abort();

const secondController = new AbortController();

fetch("/api/users", {
  signal: secondController.signal
});
```

**Ignoring cancellation errors**

An aborted Fetch request rejects its Promise.

Handle cancellation separately from other errors.

**Assuming abort always stops server processing**

Aborting a browser request does not guarantee that the server stops processing it.

The server may already have received and started handling the request.

**Forgetting cleanup**

When using manual timers, clear them after the operation completes.

**Using one controller for unrelated operations**

Sharing a controller means aborting it can cancel every operation using its signal.

Use separate controllers when operations need independent cancellation.

# 🗁 Best Practices

* Use AbortController when asynchronous operations may become unnecessary.
* Create a new controller for each independent cancellation lifecycle.
* Pass `controller.signal` to supported APIs.
* Handle abort-related errors separately from ordinary failures.
* Use `AbortSignal.timeout()` for simple timeout requirements.
* Use `AbortSignal.any()` when multiple cancellation conditions exist.
* Abort outdated search requests.
* Cancel requests during component cleanup.
* Share a signal only when operations should be cancelled together.
* Release timers, listeners, and other resources during cancellation.
* Do not assume client-side cancellation stops server-side processing.

# 🗁 Important Things to Remember

* AbortController provides a mechanism for cancellation.
* AbortSignal communicates cancellation to asynchronous operations.
* `controller.abort()` requests cancellation.
* `signal.aborted` indicates whether the signal has been aborted.
* `signal.reason` provides the cancellation reason.
* `signal.throwIfAborted()` throws when cancellation has occurred.
* `AbortSignal.timeout()` creates a timeout-based signal.
* `AbortSignal.any()` combines multiple signals.
* A signal cannot be reset after abortion.
* Fetch supports cancellation through its `signal` option.

# 🗁 Related Topics

* Fetch API fundamentals.
* Request interface.
* Response interface.
* Promise and async/await.
* JavaScript event listeners.
* ReadableStream cancellation.
* Frontend component lifecycle.
* Fetch error handling.

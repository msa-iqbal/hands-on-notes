# Session Storage API

**Session Storage** is a browser storage mechanism that allows web applications to store key-value data for the lifetime of a page session.

It is part of the Web Storage API, which provides two storage mechanisms:

* `localStorage` — stores data persistently until it is explicitly removed or cleared.
* `sessionStorage` — stores data for the lifetime of a page session.

Session Storage is useful when an application needs to preserve temporary data across page refreshes without keeping that data indefinitely.

Common use cases include:

* Multi-step form progress.
* Temporary user interface state.
* Search and filter state.
* Temporary checkout information.
* Data associated with a particular browser tab.
* Navigation state during a page session.
* Temporary workflow information.

# 🗁 Understanding Session Storage

Session Storage stores data as key-value pairs.

Both keys and values are strings.

```javascript
sessionStorage.setItem("username", "Muhammad");

const username = sessionStorage.getItem("username");

console.log(username);
// Muhammad
```

The data generally remains available while the page session is active.

It survives:

* Page refreshes.
* Reloading the current page.
* Navigation within the same tab.
* Navigating away and returning within the same page session.

It is normally cleared when the tab or top-level browsing context is closed.

# 🗁 Accessing Session Storage

The browser exposes Session Storage through the `sessionStorage` object.

```javascript
console.log(window.sessionStorage);
```

You can also access it directly:

```javascript
console.log(sessionStorage);
```

The object implements the `Storage` interface, the same interface used by Local Storage.

```javascript
sessionStorage.setItem("theme", "dark");

console.log(sessionStorage.getItem("theme"));
// dark
```

Session Storage is scoped by origin and top-level browsing context.

This means:

* Pages from the same origin within the same tab share the same session storage area.
* Different origins have separate storage areas.
* Separate tabs normally have separate session storage areas.
* A newly opened tab may initially receive a copy of its opener's session storage, but subsequent changes are independent.

# 🗁 Storing Data with setItem()

Use `setItem()` to store a key-value pair.

```javascript
sessionStorage.setItem("username", "Muhammad");
sessionStorage.setItem("theme", "dark");
sessionStorage.setItem("step", "2");
```

Syntax:

```javascript
sessionStorage.setItem(key, value);
```

Both arguments are converted to strings.

```javascript
sessionStorage.setItem("age", 25);

console.log(sessionStorage.getItem("age"));
// "25"
```

Boolean values are also converted to strings.

```javascript
sessionStorage.setItem("isActive", true);

console.log(sessionStorage.getItem("isActive"));
// "true"
```

# 🗁 Retrieving Data with getItem()

Use `getItem()` to retrieve a stored value.

```javascript
sessionStorage.setItem("username", "Muhammad");

const username = sessionStorage.getItem("username");

console.log(username);
// Muhammad
```

If the requested key does not exist, `getItem()` returns `null`.

```javascript
const token = sessionStorage.getItem("token");

console.log(token);
// null
```

You can provide a default value using the nullish coalescing operator.

```javascript
const currentStep =
    sessionStorage.getItem("step") ?? "1";

console.log(currentStep);
```

# 🗁 Updating Stored Data

Calling `setItem()` with an existing key replaces its previous value.

```javascript
sessionStorage.setItem("step", "1");

sessionStorage.setItem("step", "2");

console.log(sessionStorage.getItem("step"));
// 2
```

There is no separate update method.

Use `setItem()` to create or replace values.

# 🗁 Removing Data with removeItem()

Use `removeItem()` to delete a specific entry.

```javascript
sessionStorage.setItem("username", "Muhammad");

sessionStorage.removeItem("username");

console.log(sessionStorage.getItem("username"));
// null
```

Removing a nonexistent key does not throw an error.

```javascript
sessionStorage.removeItem("unknownKey");
```

# 🗁 Clearing All Data with clear()

Use `clear()` to remove all entries from the current session storage area.

```javascript
sessionStorage.setItem("username", "Muhammad");
sessionStorage.setItem("theme", "dark");
sessionStorage.setItem("step", "2");

sessionStorage.clear();

console.log(sessionStorage.length);
// 0
```

This affects the current tab's session storage area for the current origin.

It does not clear Local Storage or the session storage of unrelated tabs.

# 🗁 Getting the Number of Entries

Use the `length` property to retrieve the number of stored entries.

```javascript
sessionStorage.setItem("username", "Muhammad");
sessionStorage.setItem("theme", "dark");

console.log(sessionStorage.length);
// 2
```

The property returns the number of keys, not the total storage size in bytes.

# 🗁 Accessing Keys by Index

Use `key()` to retrieve a key by its index.

```javascript
sessionStorage.setItem("username", "Muhammad");
sessionStorage.setItem("theme", "dark");

console.log(sessionStorage.key(0));
console.log(sessionStorage.key(1));
```

If the requested index does not exist, `key()` returns `null`.

Do not rely on a particular insertion order for application logic.

# 🗁 Iterating Over Session Storage

You can iterate over stored entries using different JavaScript techniques.

**Using a traditional loop:**

```javascript
for (let i = 0; i < sessionStorage.length; i++) {
    const key = sessionStorage.key(i);
    const value = sessionStorage.getItem(key);

    console.log(key, value);
}
```

**Using Object.keys():**

```javascript
const keys = Object.keys(sessionStorage);

for (const key of keys) {
    console.log(key, sessionStorage.getItem(key));
}
```

**Using Object.entries():**

```javascript
for (const [key, value] of Object.entries(sessionStorage)) {
    console.log(key, value);
}
```

For application code, remember that Session Storage is a browser-provided storage object, not an ordinary application data object.

# 🗁 Storing JavaScript Objects

Session Storage only stores strings.

To store JavaScript objects or arrays, convert them into JSON strings using `JSON.stringify()`.

```javascript
const formData = {
    name: "Muhammad",
    email: "user@example.com",
    step: 2
};

sessionStorage.setItem(
    "formData",
    JSON.stringify(formData)
);
```

Retrieve the original structure using `JSON.parse()`.

```javascript
const storedFormData = JSON.parse(
    sessionStorage.getItem("formData")
);

console.log(storedFormData.name);
// Muhammad
```

Arrays can also be stored.

```javascript
const selectedProducts = [
    "keyboard",
    "mouse",
    "monitor"
];

sessionStorage.setItem(
    "selectedProducts",
    JSON.stringify(selectedProducts)
);

const products = JSON.parse(
    sessionStorage.getItem("selectedProducts")
);

console.log(products);
```

# 🗁 Handling JSON Parsing Errors

Stored data may be missing, corrupted, or manually modified.

Calling `JSON.parse()` on invalid JSON throws a `SyntaxError`.

Use `try...catch` to handle invalid data.

```javascript
function getSessionJSON(key, fallback = null) {
    const value = sessionStorage.getItem(key);

    if (value === null) {
        return fallback;
    }

    try {
        return JSON.parse(value);
    } catch {
        return fallback;
    }
}
```

Usage:

```javascript
const formData = getSessionJSON("formData", {});

console.log(formData);
```

This returns the fallback value when the stored value is unavailable or invalid.

# 🗁 Working with Numbers and Booleans

Values retrieved from Session Storage are strings.

Convert them explicitly when required.

**Numbers:**

```javascript
sessionStorage.setItem("step", "3");

const step = Number(
    sessionStorage.getItem("step")
);

console.log(step + 1);
// 4
```

**Booleans:**

```javascript
sessionStorage.setItem("completed", "true");

const completed =
    sessionStorage.getItem("completed") === "true";

console.log(completed);
// true
```

Avoid using `Boolean()` directly on stored strings.

```javascript
console.log(Boolean("false"));
// true
```

Compare against the expected string value instead.

# 🗁 Practical Example: Multi-Step Form

Session Storage is useful for preserving form progress when users refresh a page or navigate between steps.

```html
<form id="registrationForm">
    <input
        type="text"
        name="name"
        placeholder="Enter your name"
    >

    <input
        type="email"
        name="email"
        placeholder="Enter your email"
    >

    <button type="button" id="saveButton">
        Save Progress
    </button>
</form>
```

```javascript
const form = document.querySelector("#registrationForm");
const saveButton = document.querySelector("#saveButton");

function saveFormProgress() {
    const formData = Object.fromEntries(
        new FormData(form)
    );

    sessionStorage.setItem(
        "registrationForm",
        JSON.stringify(formData)
    );
}

function restoreFormProgress() {
    try {
        const storedData = JSON.parse(
            sessionStorage.getItem("registrationForm") ?? "{}"
        );

        for (const [key, value] of Object.entries(storedData)) {
            const field = form.elements.namedItem(key);

            if (field && typeof value === "string") {
                field.value = value;
            }
        }
    } catch {
        sessionStorage.removeItem("registrationForm");
    }
}

saveButton.addEventListener("click", saveFormProgress);

restoreFormProgress();
```

The form values can be restored when the page reloads within the same session.

In production, validate restored data and avoid persisting sensitive form fields.

# 🗁 Practical Example: Temporary Checkout State

Session Storage can hold temporary checkout information while a user completes a purchase flow.

```javascript
function saveCheckoutState(state) {
    sessionStorage.setItem(
        "checkout",
        JSON.stringify(state)
    );
}

function getCheckoutState() {
    try {
        return JSON.parse(
            sessionStorage.getItem("checkout") ?? "{}"
        );
    } catch {
        return {};
    }
}

function clearCheckoutState() {
    sessionStorage.removeItem("checkout");
}

saveCheckoutState({
    currentStep: "shipping",
    selectedShipping: "standard",
    couponApplied: true
});

console.log(getCheckoutState());
```

This is appropriate for temporary user-interface state.

The server must remain authoritative for order details, pricing, payment status, inventory, and other business-critical information.

# 🗁 Storage Events

Session Storage supports the `storage` event.

However, its behavior differs from Local Storage.

The event can notify another document within the same top-level browsing context that shares the same session storage area, such as a same-origin iframe.

It does not normally synchronize independent tabs because they have separate session storage areas.

```javascript
window.addEventListener("storage", (event) => {
    console.log("Session storage changed");

    console.log("Key:", event.key);
    console.log("Old value:", event.oldValue);
    console.log("New value:", event.newValue);
    console.log("URL:", event.url);
});
```

The event provides:

| Property | Description |
| --- | --- |
| `key` | Changed key; `null` when storage is cleared |
| `oldValue` | Previous value |
| `newValue` | Updated value; `null` when removed |
| `storageArea` | The affected storage object |
| `url` | URL of the document that made the change |

The event does not fire in the document that performed the storage operation.

# 🗁 Session Storage Exceptions

Accessing or writing to Session Storage can fail because of browser privacy settings, storage restrictions, or quota limitations.

Use `try...catch` when storage availability matters.

```javascript
function saveSessionValue(key, value) {
    try {
        sessionStorage.setItem(key, value);

        return true;
    } catch (error) {
        console.error(
            "Unable to save session data:",
            error
        );

        return false;
    }
}
```

You can also test whether a small storage operation succeeds.

```javascript
function isSessionStorageAvailable() {
    try {
        const key = "__session_storage_test__";

        sessionStorage.setItem(key, "test");
        sessionStorage.removeItem(key);

        return true;
    } catch {
        return false;
    }
}

console.log(isSessionStorageAvailable());
```

A successful test does not guarantee that future writes will succeed or that sufficient quota will remain available.

# 🗁 Session Storage Limitations

Session Storage has several limitations:

* Stores strings rather than native JavaScript objects.
* Provides synchronous operations.
* Is intended for relatively small amounts of data.
* Does not provide indexing or querying.
* Does not provide transactional operations.
* Is scoped to an origin and top-level browsing context.
* Is normally cleared when its page session ends.
* Is not automatically synchronized with a server.
* Can be unavailable because of browser storage restrictions.

For larger datasets or asynchronous storage operations, consider IndexedDB.

# 🗁 Session Storage Security

Session Storage should not be considered a secure storage mechanism.

JavaScript executing in the same origin can generally access its contents.

An XSS vulnerability may allow malicious scripts to read or modify stored data.

Avoid storing:

* Passwords.
* Authentication credentials.
* Sensitive personal information.
* Payment details.
* Private keys.
* Long-lived authentication tokens.

Session Storage's shorter lifetime does not make its contents inherently secure.

Use appropriate server-side session management and secure cookie configurations for authentication.

# 🗁 Local Storage vs Session Storage

Both APIs implement the Web Storage interface, but their storage lifetimes and scopes differ.

| Feature | Local Storage | Session Storage |
| --- | --- | --- |
| Lifetime | Persistent until removed or cleared | Page session |
| Page refresh | Data remains | Data remains |
| Tab closure | Data remains | Normally cleared |
| Browser restart | Data remains | Normally cleared |
| Scope | Origin | Origin and top-level browsing context |
| Separate tabs | Share the same origin storage | Normally have separate storage areas |
| Data format | Strings | Strings |
| API | `localStorage` | `sessionStorage` |
| Operations | Synchronous | Synchronous |

**Use Local Storage when:**

* Preferences should persist between visits.
* Theme settings should be remembered.
* Non-sensitive application settings should remain available.

**Use Session Storage when:**

* Data should be temporary.
* Form progress should survive page refreshes.
* State belongs to a particular tab.
* Temporary navigation or workflow information is required.

# 🗁 Session Storage Best Practices

* Store only small amounts of temporary data.
* Use meaningful and consistent key names.
* Use JSON serialization for structured data.
* Handle missing and invalid stored values.
* Catch storage-related exceptions.
* Avoid storing sensitive information.
* Validate restored data before using it.
* Avoid frequent synchronous operations with large datasets.
* Clear temporary data when its workflow is complete.
* Use IndexedDB for larger or more complex datasets.
* Treat all browser-stored data as untrusted input.

# 🗁 Summary

Session Storage is a browser storage mechanism provided by the Web Storage API.

Its primary methods and properties include:

| Method / Property | Purpose |
| --- | --- |
| `setItem()` | Store a key-value pair |
| `getItem()` | Retrieve a stored value |
| `removeItem()` | Remove a specific entry |
| `clear()` | Remove all entries |
| `key()` | Retrieve a key by index |
| `length` | Get the number of entries |
| `storage` event | Detect changes from other documents sharing the storage area |

Session Storage is particularly useful for temporary client-side state that should survive page refreshes but normally disappear when the page session ends.

For persistent preferences, use Local Storage. For larger datasets, asynchronous operations, indexing, and transactions, use IndexedDB.

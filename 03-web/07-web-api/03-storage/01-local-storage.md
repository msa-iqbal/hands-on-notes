# Local Storage API

**Local Storage** is a browser storage mechanism that allows web applications to store key-value data persistently on a user's device.

It is part of the Web Storage API, which provides two storage mechanisms:

* `localStorage` — stores data persistently until it is explicitly removed.
* `sessionStorage` — stores data for the lifetime of a page session.

Local Storage is useful for storing small amounts of client-side data that should remain available across browser sessions.

Common use cases include:

* User interface preferences.
* Theme settings.
* Language preferences.
* Shopping cart data.
* Recently viewed items.
* Application configuration.
* Non-sensitive application state.

# 🗁 Understanding Local Storage

Local Storage stores data as key-value pairs.

Each key and value is represented as a string.

```javascript
localStorage.setItem("username", "Muhammad");

const username = localStorage.getItem("username");

console.log(username);
// Muhammad
```

Data stored in Local Storage remains available after:

* Page refreshes.
* Browser tab closures.
* Browser restarts.
* Navigation between pages on the same origin.

The data remains until it is explicitly removed, cleared by the user, or deleted by browser storage management.

# 🗁 Accessing Local Storage

The browser exposes Local Storage through the `localStorage` object.

```javascript
console.log(window.localStorage);
```

You can also access it directly:

```javascript
console.log(localStorage);
```

The `localStorage` object implements the `Storage` interface.

Storage is scoped by origin, which consists of:

* Protocol.
* Hostname.
* Port.

For example:

```text
https://example.com
http://example.com
https://api.example.com
https://example.com:8080
```

These are different origins and have separate Local Storage areas.

Different paths on the same origin share the same Local Storage.

# 🗁 Storing Data with setItem()

Use `setItem()` to store a key-value pair.

```javascript
localStorage.setItem("username", "Muhammad");
localStorage.setItem("theme", "dark");
localStorage.setItem("language", "en");
```

Syntax:

```javascript
localStorage.setItem(key, value);
```

Both arguments are converted to strings.

```javascript
localStorage.setItem("age", 25);

console.log(localStorage.getItem("age"));
// "25"
```

Boolean values are also converted to strings.

```javascript
localStorage.setItem("isLoggedIn", true);

console.log(localStorage.getItem("isLoggedIn"));
// "true"
```

# 🗁 Retrieving Data with getItem()

Use `getItem()` to retrieve a stored value.

```javascript
localStorage.setItem("username", "Muhammad");

const username = localStorage.getItem("username");

console.log(username);
// Muhammad
```

If the key does not exist, `getItem()` returns `null`.

```javascript
const token = localStorage.getItem("token");

console.log(token);
// null
```

You can provide a fallback value using the nullish coalescing operator.

```javascript
const theme = localStorage.getItem("theme") ?? "light";

console.log(theme);
```

# 🗁 Updating Stored Data

Calling `setItem()` with an existing key replaces its previous value.

```javascript
localStorage.setItem("theme", "light");

localStorage.setItem("theme", "dark");

console.log(localStorage.getItem("theme"));
// dark
```

Local Storage does not provide a separate update method.

Use `setItem()` to create or replace values.

# 🗁 Removing Data with removeItem()

Use `removeItem()` to delete a specific key-value pair.

```javascript
localStorage.setItem("username", "Muhammad");

localStorage.removeItem("username");

console.log(localStorage.getItem("username"));
// null
```

Removing a nonexistent key does not throw an error.

```javascript
localStorage.removeItem("unknownKey");
```

# 🗁 Clearing All Data with clear()

Use `clear()` to remove every key-value pair from the current origin's Local Storage.

```javascript
localStorage.setItem("username", "Muhammad");
localStorage.setItem("theme", "dark");
localStorage.setItem("language", "en");

localStorage.clear();

console.log(localStorage.length);
// 0
```

Be careful when using `clear()` because it removes all Local Storage entries for the current origin, including entries created by other parts of your application.

# 🗁 Getting the Number of Entries

Use the `length` property to get the number of stored entries.

```javascript
localStorage.setItem("username", "Muhammad");
localStorage.setItem("theme", "dark");

console.log(localStorage.length);
// 2
```

The property returns the number of keys, not the total storage size in bytes.

# 🗁 Accessing Keys by Index

Use `key()` to retrieve a key by its index.

```javascript
localStorage.setItem("username", "Muhammad");
localStorage.setItem("theme", "dark");

console.log(localStorage.key(0));
console.log(localStorage.key(1));
```

If the requested index does not exist, `key()` returns `null`.

The order of keys is based on the storage object's key ordering. Do not rely on a particular insertion order for application logic.

# 🗁 Iterating Over Local Storage

You can iterate over stored entries using a loop.

**Using a traditional loop:**

```javascript
for (let i = 0; i < localStorage.length; i++) {
    const key = localStorage.key(i);
    const value = localStorage.getItem(key);

    console.log(key, value);
}
```

**Using Object.keys():**

```javascript
const keys = Object.keys(localStorage);

for (const key of keys) {
    console.log(key, localStorage.getItem(key));
}
```

**Using Object.entries():**

```javascript
for (const [key, value] of Object.entries(localStorage)) {
    console.log(key, value);
}
```

For application code, remember that Local Storage is a browser-provided object rather than an ordinary application data object.

# 🗁 Storing JavaScript Objects

Local Storage only stores strings.

If you attempt to store an object directly, JavaScript converts it to a string.

```javascript
const user = {
    id: 1,
    name: "Muhammad",
    role: "developer"
};

localStorage.setItem("user", user);

console.log(localStorage.getItem("user"));
// [object Object]
```

Use `JSON.stringify()` to convert objects into JSON strings.

```javascript
const user = {
    id: 1,
    name: "Muhammad",
    role: "developer"
};

localStorage.setItem(
    "user",
    JSON.stringify(user)
);
```

Retrieve the object using `JSON.parse()`.

```javascript
const storedUser = JSON.parse(
    localStorage.getItem("user")
);

console.log(storedUser.name);
// Muhammad
```

This technique also works with arrays.

```javascript
const products = [
    { id: 1, name: "Keyboard" },
    { id: 2, name: "Mouse" }
];

localStorage.setItem(
    "products",
    JSON.stringify(products)
);

const storedProducts = JSON.parse(
    localStorage.getItem("products")
);

console.log(storedProducts);
```

# 🗁 Handling JSON Parsing Errors

Stored data may be missing, corrupted, or manually modified.

Calling `JSON.parse()` on invalid JSON throws a `SyntaxError`.

Use `try...catch` when parsing stored data.

```javascript
function getStoredJSON(key, fallback = null) {
    const value = localStorage.getItem(key);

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
const settings = getStoredJSON("settings", {
    theme: "light",
    language: "en"
});

console.log(settings);
```

This provides a fallback when the stored value is unavailable or invalid.

# 🗁 Working with Numbers and Booleans

Because Local Storage stores strings, convert values when retrieving them.

**Numbers:**

```javascript
localStorage.setItem("count", "25");

const count = Number(
    localStorage.getItem("count")
);

console.log(count + 5);
// 30
```

**Booleans:**

```javascript
localStorage.setItem("isActive", "true");

const isActive =
    localStorage.getItem("isActive") === "true";

console.log(isActive);
// true
```

Avoid using `Boolean()` directly on arbitrary stored strings.

```javascript
console.log(Boolean("false"));
// true
```

The string `"false"` is truthy in JavaScript.

Compare against the expected value instead.

# 🗁 Practical Example: Theme Preference

Local Storage can remember a user's theme preference.

```html
<button id="themeToggle">
    Toggle Theme
</button>
```

```css
body {
    background: white;
    color: black;
}

body.dark {
    background: #121212;
    color: white;
}
```

```javascript
const themeToggle = document.querySelector("#themeToggle");

const savedTheme = localStorage.getItem("theme") ?? "light";

document.body.classList.toggle(
    "dark",
    savedTheme === "dark"
);

themeToggle.addEventListener("click", () => {
    const isDark = document.body.classList.toggle("dark");

    localStorage.setItem(
        "theme",
        isDark ? "dark" : "light"
    );
});
```

When the user changes the theme, the preference is saved and restored on subsequent visits.

# 🗁 Practical Example: Shopping Cart

Local Storage can preserve a simple shopping cart between visits.

```javascript
function getCart() {
    try {
        return JSON.parse(
            localStorage.getItem("cart") ?? "[]"
        );
    } catch {
        return [];
    }
}

function saveCart(cart) {
    localStorage.setItem(
        "cart",
        JSON.stringify(cart)
    );
}

function addToCart(product) {
    const cart = getCart();

    cart.push(product);

    saveCart(cart);
}

function removeFromCart(productId) {
    const cart = getCart();

    const updatedCart = cart.filter(
        product => product.id !== productId
    );

    saveCart(updatedCart);
}

addToCart({
    id: 1,
    name: "Mechanical Keyboard",
    price: 80
});

console.log(getCart());
```

This is suitable for persisting a client-side cart representation.

For real purchases, the server must validate product information, prices, inventory, and transaction details. Client-side storage must never be treated as authoritative business data.

# 🗁 Storage Events

The `storage` event allows a document to detect changes to Local Storage made by another document sharing the same storage area.

For example, if a user opens the same application in two tabs, one tab can react when the other changes a stored value.

```javascript
window.addEventListener("storage", (event) => {
    console.log("Storage changed");

    console.log("Key:", event.key);
    console.log("Old value:", event.oldValue);
    console.log("New value:", event.newValue);
    console.log("Storage area:", event.storageArea);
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

Important behavior:

* The event fires in other documents sharing the same storage area.
* It does not fire in the document that performed the change.
* It can fire when another tab calls `setItem()`, `removeItem()`, or `clear()`.

The storage event is useful for synchronizing simple preferences across tabs.

# 🗁 Storage Exceptions

Accessing or writing to Local Storage can fail.

For example, browser privacy settings, storage restrictions, or quota limits can prevent storage operations.

Use error handling when storage availability matters.

```javascript
function saveValue(key, value) {
    try {
        localStorage.setItem(key, value);
        return true;
    } catch (error) {
        console.error("Unable to save data:", error);
        return false;
    }
}
```

You can also test whether storage access is available.

```javascript
function isLocalStorageAvailable() {
    try {
        const key = "__storage_test__";

        localStorage.setItem(key, "test");
        localStorage.removeItem(key);

        return true;
    } catch {
        return false;
    }
}

console.log(isLocalStorageAvailable());
```

A successful test indicates that a small write and removal worked at that moment. It does not guarantee that future writes will succeed or that sufficient quota is available.

# 🗁 Local Storage Limitations

Local Storage is convenient, but it has important limitations.

* Stores strings rather than native JavaScript objects.
* Provides synchronous read and write operations.
* Is intended for relatively small amounts of data.
* Does not provide built-in indexing or querying.
* Does not provide transactional operations.
* Is accessible to JavaScript running on the same origin.
* Has no built-in expiration mechanism.
* Can be cleared by users or browser storage management.
* Is not automatically synchronized with a server.

Because its operations are synchronous, large amounts of data or frequent access can block the main thread.

For larger datasets, consider IndexedDB.

# 🗁 Local Storage Security

Local Storage should not be used for sensitive information.

Any JavaScript executing in the same origin can generally access its stored values.

If an application has a cross-site scripting (XSS) vulnerability, malicious scripts may read or modify Local Storage data.

Avoid storing:

* Authentication session identifiers.
* Long-lived authentication tokens when a safer alternative is available.
* Passwords.
* Private keys.
* Payment credentials.
* Sensitive personal information.

For session management, consider appropriately configured cookies with security attributes such as `HttpOnly`, `Secure`, and `SameSite`.

Remember:

* Local Storage is not encrypted by default.
* It does not provide access control between scripts on the same origin.
* Data stored in the browser must not be trusted.
* Server-side authorization and validation remain essential.

# 🗁 Local Storage vs Session Storage

Both mechanisms belong to the Web Storage API, but they have different lifetimes.

| Feature | Local Storage | Session Storage |
| --- | --- | --- |
| Lifetime | Persistent until removed or cleared | Page session |
| Page refresh | Data remains | Data remains |
| Tab closure | Data remains | Normally cleared |
| Browser restart | Data remains | Normally cleared |
| Scope | Origin | Origin and top-level browsing context |
| Storage format | Strings | Strings |
| API | `localStorage` | `sessionStorage` |
| Operations | Synchronous | Synchronous |

Use Local Storage for preferences that should survive browser sessions.

Use Session Storage for temporary state associated with a particular page session.

# 🗁 Local Storage Best Practices

* Store only small amounts of data.
* Use meaningful and consistent key names.
* Use `JSON.stringify()` and `JSON.parse()` for structured data.
* Handle missing and invalid stored values.
* Catch storage-related exceptions.
* Avoid storing sensitive information.
* Validate stored data before using it.
* Avoid frequent synchronous operations with large datasets.
* Use versioning when maintaining complex persisted application state.
* Use IndexedDB for larger or more complex datasets.
* Treat browser storage as untrusted client-side data.

# 🗁 Summary

Local Storage is a persistent browser storage mechanism provided by the Web Storage API.

Its primary methods and properties include:

| Method / Property | Purpose |
| --- | --- |
| `setItem()` | Store a key-value pair |
| `getItem()` | Retrieve a stored value |
| `removeItem()` | Remove a specific entry |
| `clear()` | Remove all entries |
| `key()` | Retrieve a key by index |
| `length` | Get the number of entries |
| `storage` event | Detect changes from other documents |

Local Storage is particularly useful for small, non-sensitive application preferences and client-side state that should persist across browser sessions.

For larger datasets, asynchronous storage, indexing, and more advanced data management, IndexedDB is a better choice.

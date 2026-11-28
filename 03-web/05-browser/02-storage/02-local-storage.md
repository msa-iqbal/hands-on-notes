# Local Storage

Local Storage is a browser-based Web Storage API that allows websites to store key-value pairs persistently on a user's device.

It provides a simple way to save client-side data without requiring a server request every time the data is accessed.

Local Storage is commonly used for:

* User preferences.
* Theme settings.
* Language preferences.
* Application configuration.
* Non-sensitive UI state.
* Draft information.
* Recently viewed items.

Local Storage is part of the Web Storage API, which also includes Session Storage.

# 🗁 How Local Storage Works

Local Storage stores data as string key-value pairs associated with an origin.

An origin consists of:

* Scheme (protocol).
* Hostname.
* Port.

For example:

```text
https://example.com:443
```

Local Storage is isolated by origin.

This means:

* `https://example.com` has separate storage from `http://example.com`.
* `https://example.com` has separate storage from `https://app.example.com`.
* Different ports on the same hostname have separate storage.

Data remains available across page reloads and browser restarts, subject to browser storage policies and user actions.

# 🗁 Accessing Local Storage

The browser exposes Local Storage through the `localStorage` property of the `window` object.

Example:

```javascript
console.log(window.localStorage);
```

You can also access it directly:

```javascript
console.log(localStorage);
```

Both references access the same Storage object in a standard browser window context.

# 🗁 Setting Items

Use `setItem()` to create or update a stored key-value pair.

Syntax:

```javascript
localStorage.setItem(key, value);
```

Example:

```javascript
localStorage.setItem("username", "Alice");

localStorage.setItem("theme", "dark");
```

If the key already exists, its value is replaced.

# 🗁 Getting Items

Use `getItem()` to retrieve a stored value.

Syntax:

```javascript
localStorage.getItem(key);
```

Example:

```javascript
const username = localStorage.getItem("username");

console.log(username);
```

If the requested key does not exist, `getItem()` returns `null`.

Example:

```javascript
const language = localStorage.getItem("language");

console.log(language); // null if not found
```

# 🗁 Removing Items

Use `removeItem()` to delete a specific key-value pair.

Syntax:

```javascript
localStorage.removeItem(key);
```

Example:

```javascript
localStorage.removeItem("username");
```

Other stored entries remain unchanged.

# 🗁 Clearing Local Storage

Use `clear()` to remove all Local Storage entries associated with the current origin.

Example:

```javascript
localStorage.clear();
```

This operation removes every key-value pair from that origin's Local Storage.

Use it carefully because it may delete data required by other parts of the application.

# 🗁 Checking Storage Length

The `length` property returns the number of stored entries.

Example:

```javascript
localStorage.setItem("theme", "dark");
localStorage.setItem("language", "en");

console.log(localStorage.length); // 2
```

# 🗁 Getting Keys by Index

Use `key()` to retrieve a key at a specific index.

Example:

```javascript
for (let index = 0; index < localStorage.length; index++) {
  const key = localStorage.key(index);

  console.log(key, localStorage.getItem(key));
}
```

Storage key ordering should not be relied upon for application logic.

# 🗁 Storing Different Data Types

Local Storage stores values as strings.

Numbers, booleans, arrays, and objects must be converted to strings before storage.

**Storing Numbers**

```javascript
localStorage.setItem("age", 25);
```

The browser converts the value to a string.

Retrieve and convert it:

```javascript
const age = Number(localStorage.getItem("age"));

console.log(age);
```

**Storing Booleans**

```javascript
localStorage.setItem("isLoggedIn", true);
```

Retrieve and convert:

```javascript
const isLoggedIn =
  localStorage.getItem("isLoggedIn") === "true";

console.log(isLoggedIn);
```

**Storing Arrays**

Use `JSON.stringify()` to convert an array into a JSON string.

```javascript
const skills = ["HTML", "CSS", "JavaScript"];

localStorage.setItem("skills", JSON.stringify(skills));
```

Retrieve the array using `JSON.parse()`:

```javascript
const storedSkills = JSON.parse(
  localStorage.getItem("skills")
);

console.log(storedSkills);
```

**Storing Objects**

```javascript
const user = {
  id: 1,
  name: "Alice",
  role: "Developer"
};

localStorage.setItem("user", JSON.stringify(user));
```

Retrieve the object:

```javascript
const storedUser = JSON.parse(
  localStorage.getItem("user")
);

console.log(storedUser.name);
```

# 🗁 JSON Serialization and Parsing

JSON serialization is essential when storing structured data.

| Method | Purpose |
| --- | --- |
| `JSON.stringify()` | Converts JavaScript data into a JSON string |
| `JSON.parse()` | Converts a JSON string into a JavaScript value |

Example:

```javascript
const settings = {
  theme: "dark",
  notifications: true
};

const serialized = JSON.stringify(settings);

localStorage.setItem("settings", serialized);

const restored = JSON.parse(
  localStorage.getItem("settings")
);

console.log(restored);
```

`JSON.stringify()` and `JSON.parse()` have limitations with values such as functions, symbols, circular references, and certain special objects.

Always consider the expected data format when serializing application state.

# 🗁 Handling Invalid JSON

Stored values may be missing, corrupted, or written by an older application version.

Use error handling when parsing stored JSON.

Example:

```javascript
function getStoredData(key, fallback = null) {
  const value = localStorage.getItem(key);

  if (value === null) {
    return fallback;
  }

  try {
    return JSON.parse(value);
  } catch (error) {
    console.error("Invalid stored JSON:", error);

    return fallback;
  }
}
```

Usage:

```javascript
const settings = getStoredData("settings", {
  theme: "light"
});
```

This prevents invalid stored data from unnecessarily breaking application initialization.

# 🗁 Updating Stored Objects

Local Storage does not provide direct object mutation.

You must retrieve the stored object, modify it, and save the updated version.

Example:

```javascript
const user = JSON.parse(
  localStorage.getItem("user")
);

user.role = "Senior Developer";

localStorage.setItem("user", JSON.stringify(user));
```

A reusable helper:

```javascript
function updateStoredObject(key, updates) {
  const current = JSON.parse(
    localStorage.getItem(key) || "{}"
  );

  const updated = {
    ...current,
    ...updates
  };

  localStorage.setItem(key, JSON.stringify(updated));

  return updated;
}
```

Usage:

```javascript
updateStoredObject("user", {
  role: "Senior Developer"
});
```

This example performs a shallow merge.

# 🗁 Local Storage Events

The browser provides the `storage` event to notify other documents when storage changes.

Example:

```javascript
window.addEventListener("storage", (event) => {
  console.log("Storage key:", event.key);
  console.log("Old value:", event.oldValue);
  console.log("New value:", event.newValue);
  console.log("Storage area:", event.storageArea);
});
```

The event is generally fired in other documents sharing the relevant storage area, not in the document that performed the change.

For example, if two tabs from the same origin are open:

* Tab A updates a Local Storage value.
* Tab B receives the `storage` event.
* Tab B can react to the updated value.

The event does not provide a general cross-origin communication mechanism.

# 🗁 Local Storage and Security

Local Storage is accessible to JavaScript running within the same origin.

This creates security considerations.

If an attacker successfully executes malicious JavaScript through an XSS vulnerability, that script may be able to read or modify Local Storage data.

Avoid storing:

* Passwords.
* Authentication secrets.
* Sensitive personal information.
* Long-lived access tokens without a carefully evaluated security design.

For session identifiers, appropriately configured `HttpOnly`, `Secure`, and `SameSite` cookies can reduce exposure to JavaScript-based theft.

Local Storage should be treated as client-controlled data. Never trust its contents for authorization or security decisions.

# 🗁 Local Storage Limitations

Local Storage is useful for simple persistent data, but it has several limitations:

* Stores only string values.
* Provides synchronous APIs.
* Has relatively limited storage capacity.
* Does not support database-style transactions.
* Does not provide built-in indexing.
* Is restricted by origin.
* Can be cleared by users or browser policies.
* Is accessible to same-origin JavaScript.
* Is unsuitable for large datasets.

Because its API is synchronous, reading or writing large amounts of data can block the main thread.

For larger or more complex datasets, IndexedDB is generally a better choice.

# 🗁 Storage Capacity and Quotas

Local Storage has browser-specific storage limits.

Many browsers impose a limit of approximately 5 MiB per origin for Local Storage, although actual behavior and limits may vary.

When storage limits are exceeded, operations can throw a `QuotaExceededError`.

Example:

```javascript
try {
  localStorage.setItem("largeData", "some large value");
} catch (error) {
  if (error.name === "QuotaExceededError") {
    console.error("Local Storage quota exceeded");
  } else {
    throw error;
  }
}
```

Avoid assuming a fixed storage capacity across all browsers.

# 🗁 Local Storage vs Session Storage

Both APIs belong to the Web Storage API and expose similar methods.

| Feature | Local Storage | Session Storage |
| --- | --- | --- |
| Persistence | Across browser sessions | Page session |
| Lifetime | Until removed or evicted | Until page session ends |
| Scope | Origin | Origin and top-level browsing context |
| API | Synchronous | Synchronous |
| Data format | Strings | Strings |
| Storage events | Yes | Yes, within the relevant storage area |
| Typical use | Preferences | Temporary page state |

Choose the storage mechanism based on the required lifetime and scope of the data.

# 🗁 Practical Example: Theme Preference

A common use case is saving a user's theme preference.

HTML:

```html
<button id="themeToggle">Toggle Theme</button>
```

CSS:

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

JavaScript:

```javascript
const themeToggle = document.querySelector("#themeToggle");

function applyTheme(theme) {
  document.body.classList.toggle("dark", theme === "dark");
}

function getSavedTheme() {
  return localStorage.getItem("theme") || "light";
}

function toggleTheme() {
  const currentTheme = getSavedTheme();

  const nextTheme = currentTheme === "dark"
    ? "light"
    : "dark";

  localStorage.setItem("theme", nextTheme);

  applyTheme(nextTheme);
}

applyTheme(getSavedTheme());

themeToggle.addEventListener("click", toggleTheme);
```

The application:

* Reads the saved theme when the page loads.
* Applies the saved preference.
* Updates the theme when the button is clicked.
* Saves the new preference for future visits.

# 🗁 Debugging Local Storage

Browser Developer Tools provides a visual interface for inspecting Local Storage.

In Chrome:

* Open Developer Tools.
* Select the Application panel.
* Expand Storage.
* Select Local Storage.
* Choose the website origin.
* Inspect stored keys and values.
* Add, edit, or delete entries.
* Reload the page to test persistence.

The Console can also be used:

```javascript
localStorage.getItem("theme");

localStorage.setItem("theme", "dark");

localStorage.removeItem("theme");

localStorage.clear();
```

These operations are useful for testing application behavior and troubleshooting incorrect stored values.

# 🗁 Best Practices

* Store only small amounts of non-sensitive data.
* Use meaningful and consistent key names.
* Serialize structured data with `JSON.stringify()`.
* Handle invalid JSON with `try...catch`.
* Validate stored data before using it.
* Handle storage quota errors.
* Avoid storing authentication secrets unnecessarily.
* Do not use Local Storage for large datasets.
* Avoid excessive synchronous storage operations.
* Version stored data when application structures change.
* Clear obsolete application data when appropriate.

# 🗁 Key Takeaways

* Local Storage is a persistent browser-based key-value storage mechanism.
* Data is stored as strings and scoped by origin.
* `setItem()` creates or updates entries.
* `getItem()` retrieves entries.
* `removeItem()` deletes a specific entry.
* `clear()` removes all entries for the current origin.
* `JSON.stringify()` and `JSON.parse()` support structured data.
* The `storage` event helps synchronize changes between documents.
* Local Storage is synchronous and has limited capacity.
* It should not be used as a secure storage mechanism for sensitive information.

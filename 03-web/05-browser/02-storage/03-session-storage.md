# Session Storage

Session Storage is a browser-based Web Storage API that allows websites to store key-value pairs temporarily within a page session.

It provides a simple mechanism for maintaining client-side state without sending data to a server.

Session Storage is commonly used for:

* Temporary form data.
* Multi-step form progress.
* Temporary UI preferences.
* Current tab state.
* Temporary search filters.
* Checkout workflow state.
* Navigation-related information.

Unlike Local Storage, Session Storage is designed for data that should generally remain available only during a particular page session.

# 🗁 How Session Storage Works

Session Storage stores string key-value pairs associated with an origin and a top-level browsing context.

A top-level browsing context is typically a browser tab or window.

For example:

```text
Tab A:
https://example.com

Tab B:
https://example.com
```

Although both tabs load the same website, they normally have separate Session Storage areas.

This means:

* Data is isolated by origin.
* Different tabs generally have separate session storage.
* Data survives page reloads within the same page session.
* Data is cleared when the page session ends.
* Duplicated tabs may initially receive a copy of the original tab's session storage, depending on how the browser creates them.

Session Storage is not shared between ordinary independent tabs in the same way Local Storage is.

# 🗁 Accessing Session Storage

The browser exposes Session Storage through the `sessionStorage` property of the `window` object.

Example:

```javascript
console.log(window.sessionStorage);
```

You can also access it directly:

```javascript
console.log(sessionStorage);
```

Both references access the same Storage object in a standard browser window context.

# 🗁 Setting Items

Use `setItem()` to create or update a key-value pair.

Syntax:

```javascript
sessionStorage.setItem(key, value);
```

Example:

```javascript
sessionStorage.setItem("username", "Alice");

sessionStorage.setItem("currentStep", 2);
```

Values are stored as strings.

If a key already exists, its value is replaced.

# 🗁 Getting Items

Use `getItem()` to retrieve a stored value.

Syntax:

```javascript
sessionStorage.getItem(key);
```

Example:

```javascript
const username = sessionStorage.getItem("username");

console.log(username);
```

If the requested key does not exist, `getItem()` returns `null`.

Example:

```javascript
const token = sessionStorage.getItem("temporaryToken");

console.log(token);
```

# 🗁 Removing Items

Use `removeItem()` to delete a specific entry.

Example:

```javascript
sessionStorage.removeItem("username");
```

Other stored entries remain unchanged.

# 🗁 Clearing Session Storage

Use `clear()` to remove all Session Storage entries associated with the current origin and page session.

Example:

```javascript
sessionStorage.clear();
```

This operation removes all stored entries from the current session storage area.

# 🗁 Checking Storage Length

The `length` property returns the number of stored key-value pairs.

Example:

```javascript
sessionStorage.setItem("theme", "dark");

sessionStorage.setItem("language", "en");

console.log(sessionStorage.length); // 2
```

# 🗁 Getting Keys by Index

Use `key()` to retrieve a key by its index.

Example:

```javascript
for (let index = 0; index < sessionStorage.length; index++) {
  const key = sessionStorage.key(index);

  console.log(key, sessionStorage.getItem(key));
}
```

Do not depend on storage key ordering for application logic.

# 🗁 Storing Different Data Types

Session Storage stores values as strings.

Use appropriate conversion methods when working with numbers, booleans, arrays, and objects.

**Storing Numbers**

```javascript
sessionStorage.setItem("currentStep", 3);
```

Retrieve the number:

```javascript
const currentStep = Number(
  sessionStorage.getItem("currentStep")
);

console.log(currentStep);
```

**Storing Booleans**

```javascript
sessionStorage.setItem("isFormCompleted", true);
```

Retrieve the boolean:

```javascript
const isFormCompleted =
  sessionStorage.getItem("isFormCompleted") === "true";

console.log(isFormCompleted);
```

**Storing Arrays**

```javascript
const selectedItems = ["Laptop", "Mouse", "Keyboard"];

sessionStorage.setItem(
  "selectedItems",
  JSON.stringify(selectedItems)
);
```

Retrieve the array:

```javascript
const items = JSON.parse(
  sessionStorage.getItem("selectedItems")
);

console.log(items);
```

**Storing Objects**

```javascript
const formData = {
  name: "Alice",
  email: "alice@example.com",
  step: 2
};

sessionStorage.setItem(
  "formData",
  JSON.stringify(formData)
);
```

Retrieve the object:

```javascript
const storedFormData = JSON.parse(
  sessionStorage.getItem("formData")
);

console.log(storedFormData);
```

# 🗁 JSON Serialization and Parsing

JSON serialization allows Session Storage to hold structured application data.

| Method | Purpose |
| --- | --- |
| `JSON.stringify()` | Converts JavaScript values into JSON strings |
| `JSON.parse()` | Converts JSON strings into JavaScript values |

Example:

```javascript
const userPreferences = {
  theme: "dark",
  language: "en",
  notifications: true
};

sessionStorage.setItem(
  "preferences",
  JSON.stringify(userPreferences)
);

const restoredPreferences = JSON.parse(
  sessionStorage.getItem("preferences")
);

console.log(restoredPreferences);
```

Handle missing or invalid values when parsing stored JSON.

Example:

```javascript
function getSessionData(key, fallback = null) {
  const value = sessionStorage.getItem(key);

  if (value === null) {
    return fallback;
  }

  try {
    return JSON.parse(value);
  } catch (error) {
    console.error("Invalid session data:", error);

    return fallback;
  }
}
```

# 🗁 Session Storage Events

The browser provides the `storage` event to notify other documents when storage changes.

Example:

```javascript
window.addEventListener("storage", (event) => {
  console.log("Key:", event.key);
  console.log("Old value:", event.oldValue);
  console.log("New value:", event.newValue);
  console.log("Storage area:", event.storageArea);
});
```

For Session Storage, the event is generally dispatched to other same-origin documents sharing the same top-level browsing context, such as eligible same-origin embedded frames.

It is not normally dispatched to independent tabs because their Session Storage areas are separate.

The document that performs the storage modification does not receive its own `storage` event.

# 🗁 Session Storage Lifecycle

Session Storage is associated with a page session.

Its lifecycle generally works as follows:

* A new top-level browsing context creates a new session storage area for an origin when needed.
* Reloading the page preserves its Session Storage.
* Navigating to another same-origin page within the same tab preserves the session storage area.
* Navigating to a different origin gives that origin its own storage area.
* Returning to the original origin during the same page session makes its stored data available again.
* Closing the tab or window normally ends the page session and clears its Session Storage.

Browser session restoration and tab duplication can introduce additional behavior, so applications should not treat Session Storage as guaranteed temporary memory.

# 🗁 Practical Example: Multi-Step Form

Session Storage is useful for preserving progress in a multi-step form.

HTML:

```html
<form id="registrationForm">
  <label for="name">Name</label>
  <input id="name" name="name">

  <label for="email">Email</label>
  <input id="email" name="email">

  <button type="submit">Save Progress</button>
</form>
```

JavaScript:

```javascript
const form = document.querySelector("#registrationForm");

const nameInput = form.elements.name;
const emailInput = form.elements.email;

function saveProgress() {
  const formData = {
    name: nameInput.value,
    email: emailInput.value
  };

  sessionStorage.setItem(
    "registrationProgress",
    JSON.stringify(formData)
  );
}

function restoreProgress() {
  const savedData = sessionStorage.getItem(
    "registrationProgress"
  );

  if (!savedData) {
    return;
  }

  try {
    const formData = JSON.parse(savedData);

    nameInput.value = formData.name ?? "";
    emailInput.value = formData.email ?? "";
  } catch (error) {
    console.error("Unable to restore form progress:", error);
  }
}

form.addEventListener("submit", (event) => {
  event.preventDefault();

  saveProgress();

  console.log("Progress saved");
});

restoreProgress();
```

The application:

* Saves the form data in Session Storage.
* Restores previously saved values after a reload.
* Keeps the data associated with the current page session.
* Allows the form to continue without immediately submitting data to a server.

For sensitive form information, evaluate whether browser-side persistence is appropriate before storing it.

# 🗁 Practical Example: Temporary Search Filters

Session Storage can preserve search filters while users navigate within an application.

Example:

```javascript
function saveFilters(filters) {
  sessionStorage.setItem(
    "searchFilters",
    JSON.stringify(filters)
  );
}

function loadFilters() {
  const storedFilters = sessionStorage.getItem("searchFilters");

  if (!storedFilters) {
    return {
      category: "all",
      sort: "latest"
    };
  }

  try {
    return JSON.parse(storedFilters);
  } catch {
    return {
      category: "all",
      sort: "latest"
    };
  }
}

saveFilters({
  category: "technology",
  sort: "latest"
});

console.log(loadFilters());
```

This is useful when users navigate between pages but should retain their temporary search context.

# 🗁 Session Storage vs Local Storage

Both APIs provide similar synchronous key-value storage methods.

| Feature | Session Storage | Local Storage |
| --- | --- | --- |
| Persistence | Page session | Across browser sessions |
| Scope | Origin and top-level browsing context | Origin |
| Tab isolation | Generally separate per tab | Shared by same-origin tabs |
| Survives reload | Yes | Yes |
| Survives browser restart | Normally no | Yes, unless removed or evicted |
| API | Synchronous | Synchronous |
| Data format | Strings | Strings |
| Storage event | Yes | Yes |
| Typical use | Temporary page state | Persistent preferences |

Choose Session Storage when information should generally remain available only within the current page session.

# 🗁 Session Storage vs Cookies

Session Storage and cookies both store browser-side information, but they serve different purposes.

| Feature | Session Storage | Cookies |
| --- | --- | --- |
| Storage location | Browser storage area | Browser cookie store |
| JavaScript access | Yes, for same-origin scripts | Depends on `HttpOnly` |
| Sent automatically with HTTP requests | No | Yes, when eligible |
| Storage scope | Origin and top-level browsing context | Domain, path, and cookie policies |
| Typical use | Temporary client-side state | Sessions and server communication |
| Expiration | Page session lifecycle | Session or configured expiration |

Session Storage is not automatically included in HTTP requests.

Cookies are more appropriate when the server needs browser-managed state to accompany requests.

# 🗁 Session Storage Limitations

Session Storage is useful for temporary application state, but it has several limitations:

* Stores only strings.
* Provides synchronous APIs.
* Has relatively limited storage capacity.
* Does not support transactions.
* Does not provide built-in indexing.
* Is isolated by origin and top-level browsing context.
* Is accessible to same-origin JavaScript.
* Can be removed by the user or browser.
* Is unsuitable for large datasets.

For large or structured client-side datasets, IndexedDB is generally a better choice.

# 🗁 Storage Capacity and Quotas

Session Storage has browser-specific storage limits.

Many browsers provide approximately 5 MiB per origin for Session Storage, although actual limits and implementation details can vary.

Storage operations may throw a `QuotaExceededError` when the available capacity is exceeded.

Example:

```javascript
try {
  sessionStorage.setItem("largeData", "some large value");
} catch (error) {
  if (error.name === "QuotaExceededError") {
    console.error("Session Storage quota exceeded");
  } else {
    throw error;
  }
}
```

Avoid relying on a fixed storage limit across browsers.

# 🗁 Debugging Session Storage

Browser Developer Tools provides a visual interface for inspecting Session Storage.

In Chrome:

* Open Developer Tools.
* Select the Application panel.
* Expand Storage.
* Select Session Storage.
* Choose the website origin.
* Inspect stored keys and values.
* Add, edit, or delete entries.
* Reload the page to verify persistence.

The Console can also be used:

```javascript
sessionStorage.setItem("currentStep", "2");

sessionStorage.getItem("currentStep");

sessionStorage.removeItem("currentStep");

sessionStorage.clear();
```

To compare storage between tabs:

* Open the same website in two independent tabs.
* Save a value in the first tab.
* Inspect Session Storage in the second tab.
* Observe that the second tab normally has a separate storage area.

# 🗁 Best Practices

* Use Session Storage for temporary page-session data.
* Use meaningful and consistent key names.
* Serialize structured data with `JSON.stringify()`.
* Handle invalid JSON with `try...catch`.
* Validate stored values before using them.
* Handle storage quota errors.
* Avoid storing sensitive information unnecessarily.
* Clear obsolete temporary data when appropriate.
* Do not use Session Storage for large datasets.
* Do not rely on it as a secure storage mechanism.
* Prefer IndexedDB for more complex client-side storage requirements.

# 🗁 Key Takeaways

* Session Storage is part of the Web Storage API.
* It stores string key-value pairs.
* Data is scoped by origin and top-level browsing context.
* `setItem()` creates or updates entries.
* `getItem()` retrieves stored values.
* `removeItem()` deletes a specific entry.
* `clear()` removes all entries from the current session storage area.
* Data survives reloads within the same page session.
* Independent tabs generally have separate Session Storage.
* Session Storage is useful for temporary forms, filters, and UI state.
* It is synchronous and unsuitable for large datasets.

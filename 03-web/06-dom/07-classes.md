# DOM Classes

CSS classes allow developers to apply styles and define visual states for HTML elements. JavaScript can dynamically add, remove, toggle, and inspect these classes through the DOM.

The `classList` property provides a convenient API for managing element classes without manually modifying the entire `class` attribute.

Dynamic class management is commonly used for interactive interfaces, including navigation menus, modals, dropdowns, tabs, accordions, notifications, and responsive components.

# 🗁 Understanding the class Attribute

The HTML `class` attribute assigns one or more CSS classes to an element.

Example:

```html
<div class="card active highlighted">
  Product Information
</div>
```

This element has three classes:

* `card`
* `active`
* `highlighted`

CSS can target these classes:

```css
.card {
  padding: 20px;
  border: 1px solid #ddd;
}

.active {
  border-color: green;
}

.highlighted {
  background-color: lightyellow;
}
```

JavaScript can access and modify the same classes.

# 🗁 The className Property

The `className` property gets or sets the complete class attribute as a string.

**Reading classes**

```html
<div id="card" class="card active"></div>
```

```javascript
const card = document.querySelector("#card");

console.log(card.className);
```

Output:

```text
card active
```

**Replacing all classes**

```javascript
card.className = "card featured";
```

The resulting markup becomes:

```html
<div id="card" class="card featured"></div>
```

The previous `active` class is removed because `className` replaces the entire class attribute value.

**Adding a class using className**

```javascript
card.className += " highlighted";
```

This appends text to the existing class string.

However, manually manipulating class strings can introduce spacing issues, duplicate classes, or accidental replacements.

For individual class operations, `classList` is generally the better choice.

# 🗁 The classList Property

The `classList` property returns a live `DOMTokenList` representing an element's classes.

It provides methods for managing individual classes.

Example:

```html
<div id="card" class="card active"></div>
```

```javascript
const card = document.querySelector("#card");

console.log(card.classList);
```

Output:

```text
DOMTokenList ["card", "active"]
```

Unlike `className`, `classList` allows you to work with individual classes without replacing the entire class attribute.

# 🗁 add()

The `add()` method adds one or more classes to an element.

Syntax:

```javascript
element.classList.add(className);
```

Example:

```javascript
const card = document.querySelector("#card");

card.classList.add("highlighted");
```

Result:

```html
<div id="card" class="card active highlighted"></div>
```

**Adding multiple classes**

```javascript
card.classList.add("featured", "visible", "selected");
```

Existing classes remain unchanged.

Adding a class that already exists does not create a duplicate.

```javascript
card.classList.add("active");

card.classList.add("active");

console.log(card.className);
```

The `active` class appears only once.

# 🗁 remove()

The `remove()` method removes one or more classes from an element.

Syntax:

```javascript
element.classList.remove(className);
```

Example:

```javascript
card.classList.remove("active");
```

Result:

```html
<div id="card" class="card highlighted"></div>
```

**Removing multiple classes**

```javascript
card.classList.remove("highlighted", "featured");
```

Removing a class that does not exist does not produce an error.

# 🗁 toggle()

The `toggle()` method adds a class if it does not exist or removes it if it already exists.

Syntax:

```javascript
element.classList.toggle(className);
```

Example:

```javascript
card.classList.toggle("active");
```

Calling it repeatedly switches between these states:

```text
card
card active
card
card active
```

**Using the force parameter**

The optional second argument forces a specific state.

```javascript
card.classList.toggle("active", true);
```

Ensures the class exists.

```javascript
card.classList.toggle("active", false);
```

Ensures the class does not exist.

The method returns `true` if the class exists after the operation and `false` otherwise.

This makes `toggle()` useful for synchronizing UI states.

# 🗁 contains()

The `contains()` method checks whether an element has a specific class.

Syntax:

```javascript
element.classList.contains(className);
```

Example:

```javascript
if (card.classList.contains("active")) {
  console.log("Card is active.");
}
```

It returns a boolean:

```javascript
console.log(card.classList.contains("card"));
console.log(card.classList.contains("disabled"));
```

Output:

```text
true
false
```

This method is useful when conditional behavior depends on an element's current state.

# 🗁 replace()

The `replace()` method replaces an existing class with another class.

Syntax:

```javascript
element.classList.replace(oldClass, newClass);
```

Example:

```javascript
card.classList.replace("active", "inactive");
```

Result:

```html
<div id="card" class="card inactive"></div>
```

The method returns:

* `true` if the old class existed and was replaced.
* `false` if the old class did not exist.

Example:

```javascript
const replaced = card.classList.replace("inactive", "active");

console.log(replaced);
```

Output:

```text
true
```

# 🗁 item()

The `item()` method retrieves a class by its index.

Syntax:

```javascript
element.classList.item(index);
```

Example:

```javascript
const card = document.querySelector("#card");

console.log(card.classList.item(0));
console.log(card.classList.item(1));
```

If the requested index does not exist, it returns `null`.

You can also use bracket notation:

```javascript
console.log(card.classList[0]);
console.log(card.classList[1]);
```

# 🗁 length

The `length` property returns the number of classes assigned to an element.

Example:

```html
<div id="card" class="card active featured"></div>
```

```javascript
const card = document.querySelector("#card");

console.log(card.classList.length);
```

Output:

```text
3
```

This can be useful when iterating over an element's classes.

# 🗁 Iterating Over Classes

Because `classList` is iterable, you can use common JavaScript iteration techniques.

**for...of**

```javascript
for (const className of card.classList) {
  console.log(className);
}
```

**forEach()**

```javascript
card.classList.forEach((className) => {
  console.log(className);
});
```

**Converting to an array**

```javascript
const classes = [...card.classList];

console.log(classes);
```

You can then use normal array methods:

```javascript
const classes = [...card.classList];

const activeClasses = classes.filter((className) => {
  return className.startsWith("is-");
});
```

# 🗁 classList vs className

Both properties provide access to an element's class information, but they serve different purposes.

| Feature | className | classList |
| --- | --- | --- |
| Data type | String | DOMTokenList |
| Read all classes | Yes | Yes |
| Replace all classes | Yes | Possible through other operations |
| Add individual classes | Manual string manipulation | `add()` |
| Remove individual classes | Manual string manipulation | `remove()` |
| Toggle individual classes | Manual logic | `toggle()` |
| Check individual classes | Manual string checks | `contains()` |
| Replace individual classes | Manual string manipulation | `replace()` |
| Iterate over classes | Requires string processing | Directly iterable |

Use `className` when you intentionally want to read or replace the complete class string.

Use `classList` for individual class management.

# 🗁 Practical Example: Toggle a Navigation Menu

HTML:

```html
<button id="menu-button" type="button">
  Toggle Menu
</button>

<nav id="navigation" class="navigation">
  <a href="/">Home</a>
  <a href="/about">About</a>
  <a href="/contact">Contact</a>
</nav>
```

CSS:

```css
.navigation {
  display: none;
}

.navigation.is-open {
  display: block;
}
```

JavaScript:

```javascript
const menuButton = document.querySelector("#menu-button");

const navigation = document.querySelector("#navigation");

menuButton.addEventListener("click", () => {
  const isOpen = navigation.classList.toggle("is-open");

  menuButton.setAttribute("aria-expanded", String(isOpen));
});
```

The menu becomes visible when `is-open` is added and hidden when it is removed.

The `aria-expanded` attribute also communicates the expanded state to assistive technologies.

# 🗁 Practical Example: Active Navigation Link

HTML:

```html
<nav class="navigation">
  <a href="/" class="nav-link active">Home</a>
  <a href="/about" class="nav-link">About</a>
  <a href="/contact" class="nav-link">Contact</a>
</nav>
```

JavaScript:

```javascript
const links = document.querySelectorAll(".nav-link");

links.forEach((link) => {
  link.addEventListener("click", () => {
    links.forEach((item) => {
      item.classList.remove("active");
    });

    link.classList.add("active");
  });
});
```

When a link is clicked, the previous active class is removed and the selected link becomes active.

For real navigation, the browser may load another page before the visual state is useful. Applications using client-side routing can instead synchronize the active class with the current route.

# 🗁 Practical Example: Form Validation States

HTML:

```html
<form id="registration-form">
  <input id="username" type="text" placeholder="Username">

  <p id="message"></p>

  <button type="submit">Register</button>
</form>
```

CSS:

```css
.is-valid {
  border: 2px solid green;
}

.is-invalid {
  border: 2px solid red;
}

.message-success {
  color: green;
}

.message-error {
  color: red;
}
```

JavaScript:

```javascript
const form = document.querySelector("#registration-form");

const username = document.querySelector("#username");

const message = document.querySelector("#message");

form.addEventListener("submit", (event) => {
  event.preventDefault();

  const value = username.value.trim();

  username.classList.remove("is-valid", "is-invalid");

  message.classList.remove("message-success", "message-error");

  if (value.length >= 3) {
    username.classList.add("is-valid");

    message.classList.add("message-success");

    message.textContent = "Username is valid.";
  } else {
    username.classList.add("is-invalid");

    message.classList.add("message-error");

    message.textContent = "Username must contain at least 3 characters.";
  }
});
```

This example demonstrates how class management can represent validation states without directly manipulating CSS styles.

# 🗁 Best Practices

* Prefer `classList` for adding, removing, toggling, and checking individual classes.
* Use descriptive class names that represent component states or purposes.
* Keep visual styling in CSS rather than assigning many inline styles through JavaScript.
* Use `toggle()` with its force parameter when synchronizing a class with a known boolean state.
* Remove obsolete state classes before applying new mutually exclusive states.
* Use CSS classes to represent states such as `is-active`, `is-open`, `is-loading`, and `is-disabled`.
* Keep accessibility attributes such as `aria-expanded` synchronized with interactive component states.
* Avoid replacing the entire `className` when only one class needs to change.
* Avoid treating CSS classes as the only source of application data or business logic.

# 🗁 Common Mistakes

* Replacing `className` and accidentally removing existing classes.
* Using `classList.add()` with a string containing multiple space-separated classes.

  Incorrect:

  ```javascript
  card.classList.add("active highlighted");
  ```

  Correct:

  ```javascript
  card.classList.add("active", "highlighted");
  ```

* Forgetting that `toggle()` changes the class state every time it is called.
* Assuming `contains()` checks for partial class-name matches.
* Adding conflicting state classes without removing previous ones.
* Using `className +=` without considering spacing and duplicate values.
* Updating visual classes without synchronizing related accessibility states.

# 🗁 Summary

The `classList` property provides a straightforward way to manage CSS classes through JavaScript.

Its main methods are:

| Method or Property | Purpose |
| --- | --- |
| `add()` | Adds one or more classes |
| `remove()` | Removes one or more classes |
| `toggle()` | Adds or removes a class |
| `contains()` | Checks whether a class exists |
| `replace()` | Replaces an existing class |
| `item()` | Retrieves a class by index |
| `length` | Returns the number of classes |

Understanding `className` and `classList` makes it easier to build dynamic, maintainable, and interactive interfaces.

# 🗁 Further Reading

* [MDN — Element.classList](https://developer.mozilla.org/en-US/docs/Web/API/Element/classList)
* [MDN — Element.className](https://developer.mozilla.org/en-US/docs/Web/API/Element/className)
* [MDN — DOMTokenList](https://developer.mozilla.org/en-US/docs/Web/API/DOMTokenList)
* [MDN — DOMTokenList.add()](https://developer.mozilla.org/en-US/docs/Web/API/DOMTokenList/add)
* [MDN — DOMTokenList.toggle()](https://developer.mozilla.org/en-US/docs/Web/API/DOMTokenList/toggle)
* [MDN — DOMTokenList.contains()](https://developer.mozilla.org/en-US/docs/Web/API/DOMTokenList/contains)

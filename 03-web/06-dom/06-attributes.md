# DOM Attributes

HTML attributes provide additional information and configuration for HTML elements. They define properties such as element IDs, CSS classes, URLs, input types, accessibility information, and custom application data.

JavaScript provides DOM APIs for reading, adding, modifying, checking, and removing HTML attributes.

Understanding the difference between HTML attributes and DOM properties is particularly important when working with forms, dynamic interfaces, and browser APIs.

# 🗁 What Are HTML Attributes?

Attributes are name-value pairs specified in HTML start tags.

Example:

```html
<input
  id="username"
  class="form-control"
  type="text"
  placeholder="Enter your username"
  required
>
```

This input contains several attributes:

| Attribute | Purpose |
| --- | --- |
| `id` | Identifies the element |
| `class` | Assigns CSS classes |
| `type` | Defines the input type |
| `placeholder` | Displays placeholder text |
| `required` | Indicates that a value is required |

JavaScript can access and modify these attributes through the DOM.

# 🗁 Attributes vs Properties

HTML attributes and DOM properties are related, but they are not the same thing.

* **HTML attributes** represent values specified in markup or subsequently modified through attribute APIs.
* **DOM properties** are JavaScript properties exposed by DOM objects and HTML element interfaces.

Consider:

```html
<input id="username" type="text" value="Guest">
```

JavaScript:

```javascript
const input = document.querySelector("#username");

console.log(input.getAttribute("value"));
console.log(input.value);
```

Initially, both return:

```text
Guest
```

However, changing the current input value demonstrates the difference:

```javascript
input.value = "Muhammad";

console.log(input.getAttribute("value"));
console.log(input.value);
```

Output:

```text
Guest
Muhammad
```

The `value` attribute represents the input's default value, while the `value` property represents its current value.

**Attribute vs Property comparison**

| HTML Attribute | DOM Property |
| --- | --- |
| Represents an element's markup attribute | Represents an object's JavaScript property |
| Accessed through attribute APIs | Accessed through object properties |
| Usually contains string values when present | Can contain strings, booleans, numbers, objects, or other types |
| May reflect a corresponding DOM property | May reflect an attribute or maintain independent state |
| Example: `getAttribute("value")` | Example: `input.value` |

Not every DOM property corresponds to an HTML attribute.

# 🗁 getAttribute()

The `getAttribute()` method retrieves the value of an attribute.

Syntax:

```javascript
element.getAttribute(attributeName);
```

Example:

```html
<a id="website" href="https://example.com">
  Visit Website
</a>
```

```javascript
const link = document.querySelector("#website");

const url = link.getAttribute("href");

console.log(url);
```

Output:

```text
https://example.com
```

**Reading different attributes**

```javascript
const link = document.querySelector("#website");

console.log(link.getAttribute("id"));
console.log(link.getAttribute("href"));
console.log(link.getAttribute("target"));
console.log(link.getAttribute("class"));
```

If an attribute does not exist, `getAttribute()` returns `null`.

```javascript
const link = document.querySelector("#website");

console.log(link.getAttribute("target"));
```

Output:

```text
null
```

Attribute names are generally case-insensitive for HTML elements in HTML documents. XML documents follow different case-sensitivity rules.

# 🗁 setAttribute()

The `setAttribute()` method adds a new attribute or updates an existing attribute.

Syntax:

```javascript
element.setAttribute(name, value);
```

Example:

```javascript
const link = document.querySelector("#website");

link.setAttribute("href", "https://developer.mozilla.org");
```

The link's destination is updated.

**Adding a new attribute**

```javascript
const image = document.querySelector("img");

image.setAttribute("alt", "Company Logo");
image.setAttribute("loading", "lazy");
```

**Adding custom data attributes**

```javascript
const card = document.querySelector(".card");

card.setAttribute("data-id", "101");
card.setAttribute("data-status", "active");
```

The resulting markup contains:

```html
<div
  class="card"
  data-id="101"
  data-status="active"
></div>
```

Attribute values passed to `setAttribute()` are converted to strings.

```javascript
const button = document.querySelector("button");

button.setAttribute("data-count", 10);

console.log(button.getAttribute("data-count"));
```

Output:

```text
10
```

The returned value is a string, not a number.

# 🗁 removeAttribute()

The `removeAttribute()` method removes an attribute from an element.

Syntax:

```javascript
element.removeAttribute(attributeName);
```

Example:

```html
<input id="username" type="text" disabled>
```

```javascript
const input = document.querySelector("#username");

input.removeAttribute("disabled");
```

The input is no longer disabled by that attribute.

You can remove any existing attribute:

```javascript
input.removeAttribute("placeholder");
input.removeAttribute("required");
input.removeAttribute("readonly");
```

Removing an attribute that does not exist does not produce an error.

# 🗁 hasAttribute()

The `hasAttribute()` method checks whether an element contains a particular attribute.

Syntax:

```javascript
element.hasAttribute(attributeName);
```

Example:

```html
<input id="email" type="email" required>
```

```javascript
const input = document.querySelector("#email");

console.log(input.hasAttribute("required"));
console.log(input.hasAttribute("disabled"));
```

Output:

```text
true
false
```

This method returns a boolean.

It is particularly useful when checking boolean attributes.

```javascript
if (input.hasAttribute("required")) {
  console.log("This field is required.");
}
```

# 🗁 Boolean Attributes

HTML supports boolean attributes that represent enabled or disabled states through their presence or absence.

Examples include:

* `disabled`
* `required`
* `readonly`
* `checked`
* `selected`
* `multiple`
* `autofocus`
* `hidden`

For these attributes, presence generally means true, regardless of the attribute's textual value.

Example:

```html
<button disabled>Submit</button>
```

The button is disabled.

These are also considered present:

```html
<button disabled="disabled">Submit</button>
<button disabled="">Submit</button>
<button disabled="false">Submit</button>
```

Even `disabled="false"` means the attribute is present, so the button remains disabled.

To enable it, remove the attribute:

```javascript
const button = document.querySelector("button");

button.removeAttribute("disabled");
```

# 🗁 Boolean Attributes vs Boolean Properties

HTML boolean attributes and their corresponding DOM properties often reflect one another.

Example:

```html
<button id="submit" disabled>Submit</button>
```

```javascript
const button = document.querySelector("#submit");

console.log(button.hasAttribute("disabled"));
console.log(button.disabled);
```

Both return `true`.

You can modify the property directly:

```javascript
button.disabled = false;
```

The reflected attribute is updated accordingly.

For ordinary HTML boolean attributes, assigning a boolean property is generally clearer than manually adding or removing the attribute.

# 🗁 Attribute Reflection

Some DOM properties directly reflect corresponding HTML attributes.

This means updating the property also updates the associated attribute, and updating the attribute updates the property.

Example:

```html
<input id="username" type="text">
```

```javascript
const input = document.querySelector("#username");

input.id = "user-name";

console.log(input.getAttribute("id"));
```

Output:

```text
user-name
```

Changing the attribute also updates the reflected property:

```javascript
input.setAttribute("id", "account-name");

console.log(input.id);
```

Output:

```text
account-name
```

Common reflected properties include:

| Attribute | DOM Property |
| --- | --- |
| `id` | `element.id` |
| `class` | `element.className` |
| `title` | `element.title` |
| `hidden` | `element.hidden` |
| `disabled` | `element.disabled` |
| `href` | `element.href` |
| `src` | `element.src` |
| `alt` | `element.alt` |
| `name` | `element.name` |

Not every property behaves identically. Some properties expose normalized values or represent current state rather than the original attribute.

# 🗁 The attributes Collection

The `attributes` property returns a live `NamedNodeMap` containing an element's attributes.

Example:

```html
<div
  id="container"
  class="box active"
  data-role="main"
></div>
```

```javascript
const container = document.querySelector("#container");

console.log(container.attributes);
```

You can access individual attributes:

```javascript
console.log(container.attributes[0]);
console.log(container.attributes["id"]);
```

You can inspect an attribute's name and value:

```javascript
for (const attribute of container.attributes) {
  console.log(attribute.name, attribute.value);
}
```

Output:

```text
id container
class box active
data-role main
```

The `attributes` collection is live, meaning it reflects changes to the element's attributes.

For ordinary attribute access, `getAttribute()`, `setAttribute()`, and related methods are usually more convenient.

# 🗁 getAttributeNames()

The `getAttributeNames()` method returns an array containing the names of all attributes on an element.

Example:

```html
<div
  id="container"
  class="box"
  data-role="main"
></div>
```

```javascript
const container = document.querySelector("#container");

console.log(container.getAttributeNames());
```

Output:

```javascript
["id", "class", "data-role"]
```

This method is useful when inspecting an element's markup attributes programmatically.

# 🗁 toggleAttribute()

The `toggleAttribute()` method adds an attribute if it is absent or removes it if it is present.

Syntax:

```javascript
element.toggleAttribute(name);
```

Example:

```javascript
const input = document.querySelector("input");

input.toggleAttribute("disabled");
```

Calling it again reverses the state.

**Using the force parameter**

The optional second argument forces a particular state.

```javascript
input.toggleAttribute("disabled", true);
```

Ensures that the attribute exists.

```javascript
input.toggleAttribute("disabled", false);
```

Ensures that the attribute does not exist.

The method returns `true` if the attribute is present after the operation and `false` otherwise.

# 🗁 Custom Data Attributes

HTML supports custom data attributes through the `data-*` naming convention.

They allow developers to associate application-specific data with HTML elements.

Example:

```html
<article
  class="product"
  data-id="101"
  data-name="Keyboard"
  data-price="75"
>
  Mechanical Keyboard
</article>
```

JavaScript can access these attributes through the `dataset` property.

```javascript
const product = document.querySelector(".product");

console.log(product.dataset.id);
console.log(product.dataset.name);
console.log(product.dataset.price);
```

Output:

```text
101
Keyboard
75
```

All values accessed through `dataset` are strings.

**Adding data attributes**

```javascript
product.dataset.category = "electronics";
product.dataset.available = "true";
```

This creates:

```html
<article
  data-category="electronics"
  data-available="true"
></article>
```

**Modifying data attributes**

```javascript
product.dataset.price = "100";
```

**Removing data attributes**

```javascript
delete product.dataset.category;
```

**Converting data values**

Since dataset values are strings, convert them when numeric or boolean values are needed.

```javascript
const price = Number(product.dataset.price);

const available = product.dataset.available === "true";

console.log(price);
console.log(available);
```

# 🗁 dataset and Attribute Name Conversion

The `dataset` property maps HTML `data-*` attributes to camelCase JavaScript properties.

| HTML Attribute | JavaScript dataset Property |
| --- | --- |
| `data-id` | `dataset.id` |
| `data-user-name` | `dataset.userName` |
| `data-product-price` | `dataset.productPrice` |
| `data-is-active` | `dataset.isActive` |
| `data-user-role` | `dataset.userRole` |

Example:

```html
<div
  id="user"
  data-user-name="Alice"
  data-user-role="admin"
></div>
```

```javascript
const user = document.querySelector("#user");

console.log(user.dataset.userName);
console.log(user.dataset.userRole);
```

# 🗁 getAttribute() vs dataset

Both APIs can access custom data attributes, but they have different interfaces.

```html
<div id="product" data-product-id="101"></div>
```

```javascript
const product = document.querySelector("#product");

console.log(product.getAttribute("data-product-id"));

console.log(product.dataset.productId);
```

Both return the same string value.

| Feature | getAttribute() | dataset |
| --- | --- | --- |
| Access style | Attribute name | JavaScript property |
| Naming | `data-product-id` | `productId` |
| Read values | Yes | Yes |
| Modify values | Yes, using `setAttribute()` | Yes, through assignment |
| Remove values | `removeAttribute()` | `delete` |
| Value type | String or `null` | String or `undefined` |

Use `dataset` when working with custom application data. Use attribute methods when you need generic access to arbitrary attributes.

# 🗁 href and src Attribute Differences

Some reflected DOM properties return normalized absolute URLs rather than the exact strings written in HTML.

Example:

```html
<a id="website" href="/about">About</a>
```

```javascript
const link = document.querySelector("#website");

console.log(link.getAttribute("href"));
console.log(link.href);
```

The attribute returns:

```text
/about
```

The property returns an absolute URL based on the document's base URL.

This distinction also applies to URL-related properties such as `src`.

Use `getAttribute()` when you need the declared attribute value. Use the DOM property when you need the browser-resolved URL.

# 🗁 Practical Example: Dynamic Attribute Management

HTML:

```html
<div class="product-card" data-id="101">
  <h2>Mechanical Keyboard</h2>

  <button id="favorite" type="button">
    Add to Favorites
  </button>

  <button id="disable" type="button">
    Disable Product
  </button>
</div>
```

JavaScript:

```javascript
const card = document.querySelector(".product-card");

const favoriteButton = document.querySelector("#favorite");

const disableButton = document.querySelector("#disable");

favoriteButton.addEventListener("click", () => {
  const isFavorite = card.hasAttribute("data-favorite");

  card.toggleAttribute("data-favorite");

  favoriteButton.textContent = isFavorite
    ? "Add to Favorites"
    : "Remove from Favorites";
});

disableButton.addEventListener("click", () => {
  const isDisabled = disableButton.hasAttribute("disabled");

  disableButton.toggleAttribute("disabled", !isDisabled);

  card.dataset.status = isDisabled ? "active" : "disabled";
});
```

This example demonstrates:

* Checking whether an attribute exists.
* Adding and removing attributes.
* Toggling boolean attributes.
* Updating custom data attributes.
* Modifying interface text based on element state.

# 🗁 Practical Example: Form Attribute Inspection

HTML:

```html
<form id="registration-form">
  <input
    type="text"
    name="username"
    placeholder="Username"
    required
  >

  <input
    type="email"
    name="email"
    placeholder="Email"
    required
  >

  <button type="submit">Register</button>
</form>
```

JavaScript:

```javascript
const form = document.querySelector("#registration-form");

const inputs = form.querySelectorAll("input");

inputs.forEach((input) => {
  console.log({
    name: input.getAttribute("name"),
    type: input.getAttribute("type"),
    required: input.hasAttribute("required"),
    placeholder: input.getAttribute("placeholder")
  });
});
```

This approach can help build form validation logic and inspect field configuration.

# 🗁 Best Practices

* Use `getAttribute()` to retrieve declared attribute values.
* Use `setAttribute()` to add or update attributes.
* Use `removeAttribute()` to remove attributes.
* Use `hasAttribute()` to check whether an attribute exists.
* Use `toggleAttribute()` for attribute-based toggling.
* Prefer reflected DOM properties for common element state, such as `input.disabled`.
* Use `dataset` for custom application-specific data.
* Remember that `dataset` values are always strings.
* Convert data values to appropriate JavaScript types when needed.
* Understand the difference between default attributes and current form-control properties.
* Avoid using custom attributes without the `data-*` prefix for application-specific metadata.

# 🗁 Common Mistakes

* Assuming HTML attributes and DOM properties are identical.
* Expecting `getAttribute()` to return a default value when an attribute is absent.
* Using `"false"` as the value of an HTML boolean attribute to disable it.
* Assuming `dataset` automatically converts strings into numbers or booleans.
* Confusing `data-user-name` with `dataset.user-name`.
* Expecting URL properties such as `href` to return the original relative attribute value.
* Assuming every DOM property reflects an HTML attribute.
* Using custom application attributes without the `data-*` naming convention.
* Forgetting that `removeAttribute()` removes the attribute rather than assigning it a false-like value.

# 🗁 Summary

HTML attributes define additional information and configuration for elements. JavaScript provides attribute APIs for reading, setting, removing, checking, and toggling these values.

The most important methods are `getAttribute()`, `setAttribute()`, `removeAttribute()`, `hasAttribute()`, and `toggleAttribute()`.

Understanding attribute reflection, boolean attributes, DOM properties, and custom `data-*` attributes is essential for reliable DOM development.

# 🗁 Further Reading

* [MDN — Element.getAttribute()](https://developer.mozilla.org/en-US/docs/Web/API/Element/getAttribute)
* [MDN — Element.setAttribute()](https://developer.mozilla.org/en-US/docs/Web/API/Element/setAttribute)
* [MDN — Element.removeAttribute()](https://developer.mozilla.org/en-US/docs/Web/API/Element/removeAttribute)
* [MDN — Element.hasAttribute()](https://developer.mozilla.org/en-US/docs/Web/API/Element/hasAttribute)
* [MDN — Element.toggleAttribute()](https://developer.mozilla.org/en-US/docs/Web/API/Element/toggleAttribute)
* [MDN — HTMLElement.dataset](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement/dataset)
* [MDN — Element.attributes](https://developer.mozilla.org/en-US/docs/Web/API/Element/attributes)
* [WHATWG — HTML Standard: Elements](https://html.spec.whatwg.org/multipage/dom.html)

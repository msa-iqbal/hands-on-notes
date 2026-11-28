# CSS Attribute Selectors

CSS attribute selectors target HTML elements based on the presence or value of their attributes.

They allow developers to select elements using attributes such as `type`, `href`, `target`, `disabled`, `required`, `data-*`, and `aria-*` without requiring additional classes or IDs.

Attribute selectors are particularly useful for styling forms, links, buttons, custom data attributes, and accessible interfaces.

# 🗁 Basic Syntax

An attribute selector uses square brackets (`[]`) containing an attribute name.

```css
[attribute] {
  property: value;
}
```

Example:

```css
[disabled] {
  opacity: 0.5;
  cursor: not-allowed;
}
```

HTML:

```html
<button disabled>Submit</button>
<input type="text" disabled>
```

Both elements match the selector because they have the `disabled` attribute.

# 🗁 Attribute Presence Selector

The presence selector targets elements that contain a specified attribute, regardless of its value.

Syntax:

```css
[attribute]
```

Example:

```css
[required] {
  border: 1px solid red;
}
```

HTML:

```html
<input type="text" required>
<input type="email" required>
<input type="password">
```

The first two inputs are selected because they contain the `required` attribute.

Another example:

```css
[target] {
  color: blue;
}
```

This targets every element that has a `target` attribute.

# 🗁 Exact Attribute Value Selector

The exact value selector targets elements whose attribute value exactly matches a specified value.

Syntax:

```css
[attribute="value"]
```

Example:

```css
[type="text"] {
  border: 1px solid gray;
}

[type="email"] {
  border: 1px solid blue;
}

[type="password"] {
  border: 1px solid green;
}
```

HTML:

```html
<input type="text" placeholder="Username">

<input type="email" placeholder="Email">

<input type="password" placeholder="Password">
```

Each selector targets inputs with the corresponding exact `type` value.

# 🗁 Attribute Value Contains a Word Selector

The `~=` operator targets elements whose attribute value contains a specified complete word in a whitespace-separated list.

Syntax:

```css
[attribute~="word"]
```

Example:

```css
[class~="active"] {
  color: green;
}
```

HTML:

```html
<div class="card active">Active Card</div>

<div class="card featured">Featured Card</div>

<div class="active-card">Another Card</div>
```

Only the first element matches.

The `~=` operator checks for a complete whitespace-separated word, not a substring.

# 🗁 Attribute Value Starts with a Word Selector

The `|=` operator targets elements whose attribute value is exactly the specified value or begins with that value followed by a hyphen.

Syntax:

```css
[attribute|="value"]
```

Example:

```css
[lang|="en"] {
  font-family: Arial, sans-serif;
}
```

HTML:

```html
<p lang="en">English content.</p>

<p lang="en-US">American English content.</p>

<p lang="en-GB">British English content.</p>

<p lang="fr">French content.</p>
```

The first three elements match.

This operator is particularly useful for language-related attributes.

# 🗁 Attribute Value Starts with a String Selector

The `^=` operator targets elements whose attribute value begins with a specified string.

Syntax:

```css
[attribute^="value"]
```

Example:

```css
[href^="https"] {
  color: green;
}
```

HTML:

```html
<a href="https://example.com">Secure Link</a>

<a href="http://example.com">Non-secure Link</a>
```

Only the first link matches.

Another example:

```css
[class^="btn-"] {
  padding: 10px 20px;
}
```

This targets elements whose class attribute begins with `btn-`.

# 🗁 Attribute Value Ends with a String Selector

The `$=` operator targets elements whose attribute value ends with a specified string.

Syntax:

```css
[attribute$="value"]
```

Example:

```css
[href$=".pdf"] {
  color: red;
}
```

HTML:

```html
<a href="/files/document.pdf">Download PDF</a>

<a href="/files/document.docx">Download Word Document</a>
```

Only the PDF link matches.

Another example:

```css
[src$=".png"] {
  border: 2px solid green;
}
```

This targets elements whose `src` attribute ends with `.png`.

# 🗁 Attribute Value Contains a Substring Selector

The `*=` operator targets elements whose attribute value contains a specified substring anywhere within the value.

Syntax:

```css
[attribute*="value"]
```

Example:

```css
[href*="github"] {
  color: purple;
}
```

HTML:

```html
<a href="https://github.com/user">GitHub Profile</a>

<a href="https://github.com/user/repository">GitHub Repository</a>

<a href="https://example.com">Example Website</a>
```

The first two links match because their `href` values contain `github`.

Another example:

```css
[class*="card"] {
  border-radius: 8px;
}
```

This matches class attribute values containing the substring `card`.

# 🗁 Case-Sensitive and Case-Insensitive Matching

Attribute selectors support optional flags that control how attribute values are compared.

**Case-insensitive matching (`i`):**

The `i` flag makes the comparison case-insensitive.

```css
[type="email" i] {
  border-color: blue;
}
```

This matches values such as:

```html
<input type="email">
<input type="EMAIL">
<input type="Email">
```

**Case-sensitive matching (`s`):**

The `s` flag explicitly requests case-sensitive matching where supported by the attribute selector comparison rules.

```css
[data-status="Active" s] {
  color: green;
}
```

This matches `Active` but not `active`.

Example HTML:

```html
<div data-status="Active">Active User</div>

<div data-status="active">Inactive User</div>
```

Attribute matching is case-sensitive by default unless the relevant HTML attribute defines otherwise.

# 🗁 Attribute Selector Operators Reference

| Operator | Meaning | Example |
| --- | --- | --- |
| `[attr]` | Attribute exists | `[disabled]` |
| `[attr="value"]` | Exact value | `[type="email"]` |
| `[attr~="value"]` | Contains complete word | `[class~="active"]` |
| `[attr\|="value"]` | Exact value or value followed by hyphen | `[lang\|="en"]` |
| `[attr^="value"]` | Starts with value | `[href^="https"]` |
| `[attr$="value"]` | Ends with value | `[href$=".pdf"]` |
| `[attr*="value"]` | Contains substring | `[href*="github"]` |

# 🗁 Combining Attribute Selectors

Multiple attribute selectors can be combined to make more specific selections.

```css
input[type="email"][required] {
  border: 2px solid royalblue;
}
```

This targets input elements whose `type` attribute is exactly `email` and that also have the `required` attribute.

HTML:

```html
<input type="email" required>

<input type="email">

<input type="text" required>
```

Only the first input matches.

Another example:

```css
a[target="_blank"][rel~="noopener"] {
  color: green;
}
```

This targets links that open in a new browsing context and contain `noopener` as a complete word in their `rel` attribute.

# 🗁 Attribute Selectors with Element Selectors

Attribute selectors can be combined with element selectors.

```css
input[type="text"] {
  padding: 10px;
}

button[disabled] {
  opacity: 0.5;
}

a[href^="https"] {
  text-decoration: underline;
}
```

These selectors restrict matching to specific HTML element types.

# 🗁 Attribute Selectors with Class and ID Selectors

Attribute selectors can be combined with class and ID selectors.

```css
.form-control[required] {
  border-color: red;
}

#login-form input[type="password"] {
  padding: 12px;
}

.card[data-featured="true"] {
  border: 2px solid gold;
}
```

These combinations are useful when an attribute alone would match too many elements.

# 🗁 Attribute Selectors with Pseudo-Classes

Attribute selectors work with pseudo-classes to target elements based on both attributes and states.

```css
input[required]:invalid {
  border-color: red;
}

input[type="checkbox"]:checked {
  accent-color: green;
}

button[disabled]:hover {
  cursor: not-allowed;
}

input[type="text"]:focus {
  outline: 2px solid royalblue;
}
```

These combinations are particularly useful for form validation and interactive interfaces.

# 🗁 Selecting Data Attributes

HTML allows developers to define custom data attributes using the `data-*` naming convention.

These attributes store custom information on HTML elements.

HTML:

```html
<div data-status="active">Active User</div>

<div data-status="inactive">Inactive User</div>

<div data-role="admin">Administrator</div>
```

CSS:

```css
[data-status="active"] {
  color: green;
}

[data-status="inactive"] {
  color: red;
}

[data-role="admin"] {
  font-weight: bold;
}
```

Data attributes can also be accessed through JavaScript.

```javascript
const element = document.querySelector('[data-status="active"]');

console.log(element.dataset.status);
```

The `dataset` property exposes data attributes as JavaScript properties.

# 🗁 Practical Example: Styling Form Elements

HTML:

```html
<form class="registration-form">
  <label for="name">Name</label>
  <input id="name" type="text" required>

  <label for="email">Email</label>
  <input id="email" type="email" required>

  <label for="password">Password</label>
  <input id="password" type="password" required>

  <button type="submit">Register</button>
  <button type="reset">Reset</button>
  <button type="button" disabled>Unavailable</button>
</form>
```

CSS:

```css
.registration-form input[required] {
  border: 1px solid #999;
  padding: 10px;
}

.registration-form input[type="email"] {
  background-color: #f5f9ff;
}

.registration-form input:focus {
  outline: 2px solid royalblue;
}

.registration-form button[type="submit"] {
  background-color: green;
  color: white;
}

.registration-form button[type="reset"] {
  background-color: orange;
  color: white;
}

.registration-form button[disabled] {
  opacity: 0.5;
  cursor: not-allowed;
}
```

This example demonstrates how attribute selectors can style form elements based on their attributes and combine with pseudo-classes for interactive states.

# 🗁 Practical Example: Styling Links by Destination

HTML:

```html
<nav>
  <a href="https://example.com">External Website</a>

  <a href="/about">About</a>

  <a href="/files/report.pdf">Download PDF</a>

  <a href="mailto:info@example.com">Email Us</a>

  <a href="tel:+123456789">Call Us</a>
</nav>
```

CSS:

```css
nav a[href^="https"] {
  color: blue;
}

nav a[href^="/"] {
  color: green;
}

nav a[href$=".pdf"] {
  font-weight: bold;
}

nav a[href^="mailto:"] {
  color: purple;
}

nav a[href^="tel:"] {
  color: orange;
}
```

This approach applies styles according to link destinations without requiring additional classes.

# 🗁 Attribute Selectors and Specificity

Attribute selectors contribute to the class component of CSS specificity.

Their specificity is:

```text
0-1-0
```

Examples:

| Selector | Specificity |
| --- | --- |
| `[disabled]` | `0-1-0` |
| `[type="email"]` | `0-1-0` |
| `[href^="https"]` | `0-1-0` |
| `input[type="email"]` | `0-1-1` |
| `.form-control[required]` | `0-2-0` |
| `#login-form [disabled]` | `1-1-0` |

The attribute name, operator, value, and optional case-sensitivity flag do not change the specificity contribution.

# 🗁 Common Attribute Selector Mistakes

| Mistake | Explanation | Correct Approach |
| --- | --- | --- |
| Using `=` instead of `*=` | Checks an exact value instead of a substring | Choose the appropriate operator |
| Using `*=` for complete words | Can match unintended substrings | Use `~=` |
| Forgetting quotes around values | Can make selector syntax invalid for values containing special characters | Use quoted attribute values |
| Using `^=` for domain validation | Matches a string prefix, not a verified URL origin | Validate URLs in application logic |
| Assuming all attribute values are case-sensitive | Some HTML attributes have defined case-insensitive matching behavior | Understand the relevant attribute's matching rules |
| Overusing attribute selectors for styling | Can make styles dependent on implementation details | Use classes for explicit component styling |

# 🗁 Best Practices

* Use attribute selectors when an element's attributes provide a meaningful selection criterion.
* Use exact matching (`=`) when the complete attribute value matters.
* Use `~=` when matching complete words in whitespace-separated attribute values.
* Use `^=`, `$=`, and `*=` for prefix, suffix, and substring matching.
* Use `data-*` attributes for custom application data.
* Combine attribute selectors with classes and pseudo-classes when necessary.
* Avoid unnecessarily complex selectors.
* Do not treat attribute selectors as a replacement for proper URL validation or application-level security checks.
* Prefer classes when styling reusable components independently of their HTML attributes.

# 🗁 Key Takeaways

* Attribute selectors target elements based on HTML attributes and their values.
* Square brackets (`[]`) define attribute selectors.
* Attribute selectors can check attribute presence, exact values, words, prefixes, suffixes, and substrings.
* The `i` and `s` flags control case sensitivity.
* Multiple attribute selectors can be combined.
* Attribute selectors work with element selectors, classes, IDs, and pseudo-classes.
* They are useful for styling forms, links, buttons, and custom data attributes.
* Attribute selectors have a specificity of `0-1-0`.
* Understanding selector operators helps create precise and maintainable CSS.

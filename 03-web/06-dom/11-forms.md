# DOM Forms

Forms are a fundamental part of interactive web applications. They allow users to submit information, select options, upload files, and interact with application workflows.

JavaScript provides DOM APIs for accessing form elements, reading values, handling submissions, validating input, and managing form data.

Understanding these APIs helps developers build reliable, accessible, and maintainable form interactions.

# 🗁 Form Fundamentals

HTML forms are represented by the `HTMLFormElement` interface.

```html
<form id="registration-form">
  <label for="username">Username</label>
  <input id="username" name="username" type="text" required>

  <label for="email">Email</label>
  <input id="email" name="email" type="email" required>

  <button type="submit">Register</button>
</form>
```

Select the form through the DOM:

```javascript
const form = document.querySelector("#registration-form");

console.log(form);
```

A form provides several useful properties and methods:

| Property or method | Description |
| --- | --- |
| `form.elements` | Collection of associated form controls |
| `form.action` | Submission URL |
| `form.method` | Submission method |
| `form.enctype` | Form encoding type |
| `form.noValidate` | Controls automatic validation |
| `form.checkValidity()` | Checks whether all associated controls are valid |
| `form.reportValidity()` | Checks validity and displays browser validation feedback |
| `form.reset()` | Resets controls to their default values |
| `form.requestSubmit()` | Performs a submission through the normal validation and submit-event process |
| `form.submit()` | Submits directly without normal constraint validation or a submit event |

# 🗁 Accessing Form Controls

Use `form.elements` to access controls associated with a form.

```javascript
const form = document.querySelector("#registration-form");

console.log(form.elements);
console.log(form.elements.length);
```

Access controls by their `name`:

```html
<form id="profile-form">
  <input type="text" name="username">
  <input type="email" name="email">
</form>
```

```javascript
const form = document.querySelector("#profile-form");

const username = form.elements.username;
const email = form.elements.email;

console.log(username);
console.log(email);
```

You can also select individual controls using standard DOM selectors.

```javascript
const username = document.querySelector('[name="username"]');
const email = document.querySelector('[name="email"]');
```

Use `form.elements` when working with controls belonging to a particular form. It also includes controls associated through the HTML `form` attribute, even when they are outside the form element.

# 🗁 Reading Input Values

Most form controls expose their current value through the `value` property.

```html
<form id="login-form">
  <input type="text" name="username">
  <input type="password" name="password">
</form>
```

```javascript
const form = document.querySelector("#login-form");

const username = form.elements.username.value;
const password = form.elements.password.value;

console.log(username);
console.log(password);
```

The `value` property represents the current value, not necessarily the original HTML attribute.

For text inputs, the current value can change as the user types.

```javascript
const input = document.querySelector("#username");

input.value = "developer";

console.log(input.value);
```

For checkboxes and radio buttons, use `checked` to determine their selection state.

# 🗁 The Name Attribute

The `name` attribute identifies a control when form data is constructed or submitted.

```html
<input type="text" name="username">
<input type="email" name="email">
```

The `name` attribute is different from `id`:

* `id` identifies an element in the document.
* `name` identifies a form control in submitted form data.

Controls without a `name` are generally excluded from form submission.

```html
<form>
  <input id="username" name="username" value="alex">
  <input id="email" value="alex@example.com">
</form>
```

The submitted form data contains `username`, but not the email input because it has no `name`.

# 🗁 Handling the Submit Event

The `submit` event fires when a form is submitted through an eligible submission mechanism.

```html
<form id="login-form">
  <input type="email" name="email" required>
  <input type="password" name="password" required>

  <button type="submit">Login</button>
</form>
```

```javascript
const form = document.querySelector("#login-form");

form.addEventListener("submit", (event) => {
  event.preventDefault();

  console.log("Form submitted");
});
```

The `event.preventDefault()` method prevents the browser's default form navigation or submission behavior.

This is commonly used when submitting data through JavaScript.

```javascript
form.addEventListener("submit", async (event) => {
  event.preventDefault();

  const email = form.elements.email.value;
  const password = form.elements.password.value;

  console.log({ email, password });
});
```

A submit event can originate from:

* Clicking a submit button.
* Pressing Enter in an appropriate form field.
* Calling `form.requestSubmit()`.

# 🗁 Submit and RequestSubmit

The `submit()` and `requestSubmit()` methods have different behavior.

**`form.submit()`**

Submits the form directly.

* Does not trigger normal constraint validation.
* Does not dispatch the `submit` event.
* Does not use the normal submit-button activation process.

```javascript
form.submit();
```

**`form.requestSubmit()`**

Requests submission through the normal form submission process.

* Performs constraint validation unless validation is disabled.
* Dispatches the `submit` event if validation succeeds.
* Supports a submit button as an optional argument.

```javascript
form.requestSubmit();
```

To submit using a specific submit button:

```html
<form id="order-form">
  <button type="submit" name="action" value="save">
    Save
  </button>

  <button type="submit" name="action" value="publish">
    Publish
  </button>
</form>
```

```javascript
const form = document.querySelector("#order-form");
const publishButton = form.querySelector('[value="publish"]');

form.requestSubmit(publishButton);
```

Prefer `requestSubmit()` when programmatically initiating a normal form submission.

# 🗁 The Submitter Property

A form can contain multiple submit buttons with different actions.

The `SubmitEvent` exposes the button responsible for submission through its `submitter` property.

```html
<form id="document-form">
  <input name="title" required>

  <button type="submit" name="action" value="draft">
    Save Draft
  </button>

  <button type="submit" name="action" value="publish">
    Publish
  </button>
</form>
```

```javascript
const form = document.querySelector("#document-form");

form.addEventListener("submit", (event) => {
  event.preventDefault();

  const submitter = event.submitter;

  console.log(submitter?.name);
  console.log(submitter?.value);
});
```

This allows the application to determine which action the user selected.

# 🗁 Input and Change Events

The `input` and `change` events both respond to changes in form controls, but their timing differs.

**`input` event**

Fires when a user interaction changes a control's value.

```javascript
const input = document.querySelector("#username");

input.addEventListener("input", (event) => {
  console.log(event.target.value);
});
```

Useful for:

* Live search.
* Character counters.
* Real-time feedback.
* Dynamic previews.
* Live form validation.

**`change` event**

Fires when a value change is committed.

```javascript
const select = document.querySelector("#country");

select.addEventListener("change", (event) => {
  console.log(event.target.value);
});
```

For text inputs, `change` generally fires when the value is committed, often after the field loses focus.

For checkboxes, radio buttons, and select elements, it fires when their selection changes.

# 🗁 Handling Checkboxes

Checkboxes expose their current selection state through the `checked` property.

```html
<label>
  <input type="checkbox" id="terms" name="terms">
  Accept terms and conditions
</label>
```

```javascript
const checkbox = document.querySelector("#terms");

console.log(checkbox.checked);
```

Update the checkbox state:

```javascript
checkbox.checked = true;
```

Listen for changes:

```javascript
checkbox.addEventListener("change", (event) => {
  console.log(event.target.checked);
});
```

Multiple checkboxes can share the same name.

```html
<form id="preferences-form">
  <label>
    <input type="checkbox" name="skills" value="html">
    HTML
  </label>

  <label>
    <input type="checkbox" name="skills" value="css">
    CSS
  </label>

  <label>
    <input type="checkbox" name="skills" value="javascript">
    JavaScript
  </label>
</form>
```

Collect selected values:

```javascript
const form = document.querySelector("#preferences-form");

const selectedSkills = [
  ...form.querySelectorAll('input[name="skills"]:checked')
].map((checkbox) => checkbox.value);

console.log(selectedSkills);
```

# 🗁 Handling Radio Buttons

Radio buttons allow users to select one option from a group.

Radio buttons belong to the same group when they share the same `name` within the relevant form or group context.

```html
<form id="payment-form">
  <label>
    <input type="radio" name="payment" value="card">
    Card
  </label>

  <label>
    <input type="radio" name="payment" value="cash">
    Cash
  </label>

  <label>
    <input type="radio" name="payment" value="bank">
    Bank Transfer
  </label>
</form>
```

Read the selected value:

```javascript
const form = document.querySelector("#payment-form");

const selectedPayment = form.querySelector(
  'input[name="payment"]:checked'
);

console.log(selectedPayment?.value);
```

Use `checked` to update a radio button:

```javascript
const cardOption = form.querySelector(
  'input[value="card"]'
);

cardOption.checked = true;
```

# 🗁 Handling Select Elements

The `HTMLSelectElement` interface provides properties for accessing selected options.

```html
<select id="country" name="country">
  <option value="">Select a country</option>
  <option value="bd">Bangladesh</option>
  <option value="us">United States</option>
  <option value="uk">United Kingdom</option>
</select>
```

Read the selected value:

```javascript
const country = document.querySelector("#country");

console.log(country.value);
```

Read the selected option:

```javascript
const selectedOption = country.selectedOptions[0];

console.log(selectedOption.textContent);
console.log(selectedOption.value);
```

Update the selection:

```javascript
country.value = "bd";
```

For a multiple-selection control:

```html
<select id="technologies" name="technologies" multiple>
  <option value="html">HTML</option>
  <option value="css">CSS</option>
  <option value="javascript">JavaScript</option>
</select>
```

Collect selected values:

```javascript
const select = document.querySelector("#technologies");

const selectedValues = [
  ...select.selectedOptions
].map((option) => option.value);

console.log(selectedValues);
```

# 🗁 FormData API

The `FormData` interface provides a convenient way to collect form values into a key-value structure.

```html
<form id="registration-form">
  <input name="username" value="alex">
  <input name="email" value="alex@example.com">

  <button type="submit">Register</button>
</form>
```

Create a `FormData` object:

```javascript
const form = document.querySelector("#registration-form");

const formData = new FormData(form);
```

Read individual values:

```javascript
console.log(formData.get("username"));
console.log(formData.get("email"));
```

Read all values for a name:

```javascript
const values = formData.getAll("username");
```

Check whether a field exists:

```javascript
console.log(formData.has("email"));
```

Add a value:

```javascript
formData.append("role", "developer");
```

Set or replace a value:

```javascript
formData.set("username", "sam");
```

Delete a value:

```javascript
formData.delete("role");
```

Iterate through entries:

```javascript
for (const [key, value] of formData.entries()) {
  console.log(key, value);
}
```

Convert simple form data into a plain object:

```javascript
const data = Object.fromEntries(formData.entries());

console.log(data);
```

`Object.fromEntries()` keeps only one value for each key. If multiple controls share a name, use `formData.getAll()` to preserve all their values.

# 🗁 The FormData Constructor and Successful Controls

When constructed from a form, `FormData` generally includes successful controls.

A control is typically included when it:

* Has a `name`.
* Is not disabled.
* Meets the relevant form-data construction rules.
* Is a selected checkbox or radio button, where applicable.

Unchecked checkboxes and radio buttons are not included.

Disabled controls are excluded, while read-only controls can still be included.

Submit buttons are generally excluded unless the relevant submitter is provided.

```javascript
const formData = new FormData(form, submitButton);
```

This allows the selected submit button's name and value to be included in the constructed data.

# 🗁 The Formdata Event

The `formdata` event fires when the browser constructs a form's entry list, including when a `FormData` object is created from a form.

It allows additional data to be added or existing entries to be modified.

```javascript
const form = document.querySelector("#registration-form");

form.addEventListener("formdata", (event) => {
  event.formData.append("source", "website");
});
```

Now constructing `FormData` from the form also includes the additional field.

```javascript
const formData = new FormData(form);

console.log(formData.get("source"));
```

The event provides the `FormData` object through `event.formData`.

# 🗁 Form Validation

HTML provides built-in constraint validation for form controls.

Common validation attributes include:

| Attribute | Purpose |
| --- | --- |
| `required` | Requires a value |
| `minlength` | Defines minimum text length |
| `maxlength` | Defines maximum text length |
| `min` | Defines minimum numeric or date value |
| `max` | Defines maximum numeric or date value |
| `step` | Defines allowed value increments |
| `pattern` | Defines a regular-expression pattern |
| `type` | Applies type-specific validation |

Example:

```html
<form id="signup-form">
  <input
    type="text"
    name="username"
    required
    minlength="3"
    maxlength="20"
  >

  <input
    type="email"
    name="email"
    required
  >

  <input
    type="number"
    name="age"
    min="18"
    max="100"
    required
  >

  <button type="submit">Sign Up</button>
</form>
```

The browser automatically validates controls when a normal form submission is attempted.

# 🗁 Constraint Validation API

The Constraint Validation API provides JavaScript access to validation state and behavior.

Important properties include:

| Property | Description |
| --- | --- |
| `validity` | Returns a `ValidityState` object |
| `validationMessage` | Returns the browser's validation message |
| `willValidate` | Indicates whether the control participates in constraint validation |
| `checkValidity()` | Checks validity and fires an `invalid` event if invalid |
| `reportValidity()` | Checks validity and displays browser feedback when invalid |
| `setCustomValidity()` | Sets a custom validation message |

Inspect a control's validity:

```javascript
const email = document.querySelector('[name="email"]');

console.log(email.validity.valid);
console.log(email.validationMessage);
```

The `ValidityState` object provides detailed validation information.

```javascript
const validity = email.validity;

console.log(validity.valueMissing);
console.log(validity.typeMismatch);
console.log(validity.patternMismatch);
console.log(validity.tooShort);
console.log(validity.tooLong);
console.log(validity.rangeUnderflow);
console.log(validity.rangeOverflow);
console.log(validity.stepMismatch);
console.log(validity.badInput);
console.log(validity.customError);
```

Check the validity of an individual control:

```javascript
if (!email.checkValidity()) {
  console.log(email.validationMessage);
}
```

Check the entire form:

```javascript
if (form.checkValidity()) {
  console.log("Form is valid");
}
```

Display browser validation feedback:

```javascript
form.reportValidity();
```

# 🗁 Custom Validation Messages

Use `setCustomValidity()` to define custom validation messages.

```html
<input
  type="password"
  id="password"
  name="password"
  required
>
```

```javascript
const password = document.querySelector("#password");

password.addEventListener("input", () => {
  if (password.value.length < 8) {
    password.setCustomValidity(
      "Password must contain at least 8 characters."
    );
  } else {
    password.setCustomValidity("");
  }
});
```

An empty string clears the custom validation error.

Always clear a custom error when the input becomes valid. Otherwise, the control remains invalid even if its value satisfies the other constraints.

# 🗁 Disabling Automatic Validation

The `novalidate` attribute disables automatic constraint validation when the form is submitted.

```html
<form id="custom-form" novalidate>
  <input type="email" name="email" required>

  <button type="submit">Submit</button>
</form>
```

You can then control validation manually:

```javascript
const form = document.querySelector("#custom-form");

form.addEventListener("submit", (event) => {
  event.preventDefault();

  if (!form.checkValidity()) {
    form.reportValidity();
    return;
  }

  console.log("Valid form");
});
```

The `noValidate` property can also be controlled through JavaScript.

```javascript
form.noValidate = true;
```

A submit button can override the form's validation setting using `formnovalidate`.

# 🗁 Handling Form Reset

The `reset()` method restores controls to their default values.

```javascript
const form = document.querySelector("#registration-form");

form.reset();
```

The reset operation restores the initial values defined by HTML attributes or default control states.

It does not simply clear every control.

For example:

```html
<form id="profile-form">
  <input name="username" value="developer">
  <input type="checkbox" name="active" checked>

  <button type="reset">Reset</button>
</form>
```

After resetting:

* The username returns to `developer`.
* The checkbox returns to its initially checked state.

Listen for the reset event:

```javascript
form.addEventListener("reset", (event) => {
  console.log("Form reset requested");
});
```

The reset event is cancelable, so the default reset behavior can be prevented.

```javascript
form.addEventListener("reset", (event) => {
  const shouldReset = confirm("Reset the form?");

  if (!shouldReset) {
    event.preventDefault();
  }
});
```

# 🗁 Handling File Inputs

File inputs allow users to select files from their device.

```html
<input type="file" id="avatar" name="avatar">
```

Access the selected files through the `files` property.

```javascript
const input = document.querySelector("#avatar");

console.log(input.files);
console.log(input.files.length);
```

The `files` property returns a `FileList` object.

Access an individual file:

```javascript
const file = input.files[0];

if (file) {
  console.log(file.name);
  console.log(file.size);
  console.log(file.type);
  console.log(file.lastModified);
}
```

Handle file selection:

```javascript
input.addEventListener("change", () => {
  const file = input.files[0];

  if (!file) return;

  console.log(`Selected: ${file.name}`);
});
```

Allow multiple files:

```html
<input type="file" id="documents" name="documents" multiple>
```

```javascript
const input = document.querySelector("#documents");

const files = [...input.files];

files.forEach((file) => {
  console.log(file.name);
});
```

# 🗁 File Upload with FormData

`FormData` supports uploading files together with other form fields.

```html
<form id="upload-form">
  <input type="text" name="title" required>
  <input type="file" name="document" required>

  <button type="submit">Upload</button>
</form>
```

```javascript
const form = document.querySelector("#upload-form");

form.addEventListener("submit", async (event) => {
  event.preventDefault();

  const formData = new FormData(form);

  try {
    const response = await fetch("/api/upload", {
      method: "POST",
      body: formData
    });

    if (!response.ok) {
      throw new Error(`Upload failed: ${response.status}`);
    }

    console.log("Upload successful");
  } catch (error) {
    console.error(error);
  }
});
```

When sending `FormData` with `fetch()`, do not manually set the `Content-Type` header to `multipart/form-data`. The browser must generate the boundary parameter and include it in the header.

# 🗁 File Preview with Object URLs

The `URL.createObjectURL()` method creates a temporary URL representing a local file or blob.

```html
<input type="file" id="image-input" accept="image/*">
<img id="preview" alt="Selected image preview">
```

```javascript
const input = document.querySelector("#image-input");
const preview = document.querySelector("#preview");

let previewUrl = null;

input.addEventListener("change", () => {
  const file = input.files[0];

  if (!file) return;

  if (previewUrl) {
    URL.revokeObjectURL(previewUrl);
  }

  previewUrl = URL.createObjectURL(file);

  preview.src = previewUrl;
});
```

Call `URL.revokeObjectURL()` when the generated URL is no longer needed to release its associated resources.

# 🗁 Form Serialization

Form serialization converts form controls into a format suitable for transmission or storage.

Using `FormData`:

```javascript
const form = document.querySelector("#registration-form");

const formData = new FormData(form);

const username = formData.get("username");
const email = formData.get("email");
```

Converting simple values to JSON:

```javascript
const data = Object.fromEntries(formData.entries());

const json = JSON.stringify(data);

console.log(json);
```

For repeated fields, preserve multiple values explicitly:

```javascript
const data = {
  username: formData.get("username"),
  skills: formData.getAll("skills")
};

console.log(JSON.stringify(data));
```

For file uploads, use `FormData` directly rather than converting file entries into JSON.

# 🗁 Accessible Form Error Messages

Form validation should provide clear feedback to users, including users who rely on assistive technologies.

Use labels, descriptive error messages, and appropriate accessibility attributes.

```html
<form id="contact-form" novalidate>
  <label for="email">Email address</label>

  <input
    type="email"
    id="email"
    name="email"
    required
    aria-describedby="email-error"
  >

  <p id="email-error" aria-live="polite"></p>

  <button type="submit">Send</button>
</form>
```

Update the error message through JavaScript:

```javascript
const form = document.querySelector("#contact-form");
const email = form.elements.email;
const error = document.querySelector("#email-error");

form.addEventListener("submit", (event) => {
  event.preventDefault();

  if (!email.validity.valid) {
    error.textContent = email.validationMessage;
    email.setAttribute("aria-invalid", "true");

    email.focus();

    return;
  }

  error.textContent = "";
  email.removeAttribute("aria-invalid");

  console.log("Form is valid");
});
```

For more complex forms, consider:

* Showing errors next to the relevant controls.
* Providing a summary of errors near the beginning of the form.
* Moving focus to the first invalid control or error summary.
* Keeping error messages specific and actionable.
* Clearing errors when users correct their input.
* Avoiding reliance on color alone to communicate errors.

# 🗁 Complete Form Handling Example

The following example combines input handling, validation, `FormData`, and asynchronous submission.

**HTML**

```html
<form id="registration-form" novalidate>
  <div>
    <label for="username">Username</label>
    <input
      type="text"
      id="username"
      name="username"
      minlength="3"
      required
    >
    <p id="username-error" aria-live="polite"></p>
  </div>

  <div>
    <label for="email">Email</label>
    <input
      type="email"
      id="email"
      name="email"
      required
    >
    <p id="email-error" aria-live="polite"></p>
  </div>

  <label>
    <input type="checkbox" name="terms" required>
    Accept terms and conditions
  </label>

  <button type="submit">Register</button>
  <button type="reset">Reset</button>
</form>
```

**JavaScript**

```javascript
const form = document.querySelector("#registration-form");

const fields = {
  username: form.elements.username,
  email: form.elements.email,
  terms: form.elements.terms
};

const errors = {
  username: document.querySelector("#username-error"),
  email: document.querySelector("#email-error")
};

form.addEventListener("submit", async (event) => {
  event.preventDefault();

  let firstInvalidField = null;

  for (const [name, field] of Object.entries(fields)) {
    if (!field.checkValidity()) {
      field.setAttribute("aria-invalid", "true");

      if (errors[name]) {
        errors[name].textContent = field.validationMessage;
      }

      firstInvalidField ??= field;
    } else {
      field.removeAttribute("aria-invalid");

      if (errors[name]) {
        errors[name].textContent = "";
      }
    }
  }

  if (firstInvalidField) {
    firstInvalidField.focus();
    return;
  }

  const formData = new FormData(form);

  const data = {
    username: formData.get("username"),
    email: formData.get("email"),
    terms: formData.get("terms") === "on"
  };

  try {
    const response = await fetch("/api/register", {
      method: "POST",
      headers: {
        "Content-Type": "application/json"
      },
      body: JSON.stringify(data)
    });

    if (!response.ok) {
      throw new Error(`Registration failed: ${response.status}`);
    }

    console.log("Registration successful");

    form.reset();
  } catch (error) {
    console.error(error);
  }
});
```

This example demonstrates client-side validation and JSON submission. A production application should also handle server-side validation errors and communicate submission status to the user.

# 🗁 Client-Side and Server-Side Validation

Client-side validation improves the user experience by detecting common input problems before submission.

However, client-side validation is not a security boundary.

Users can:

* Disable JavaScript.
* Modify HTML attributes.
* Change form values through DevTools.
* Send requests without using the browser form.
* Construct arbitrary HTTP requests.

The server must independently validate incoming data.

Server-side validation should check:

* Required fields.
* Data types and formats.
* String lengths.
* Numeric and date ranges.
* Business rules.
* Authorization and ownership.
* File size, type, and content where uploads are supported.

Never rely exclusively on browser validation to protect application data.

# 🗁 Best Practices

* Use semantic HTML forms and native input types.
* Associate every form control with a meaningful label.
* Give submitted controls appropriate `name` attributes.
* Use `input` for immediate feedback and `change` for committed changes.
* Prefer `FormData` for collecting form values and uploading files.
* Use `requestSubmit()` instead of `submit()` when normal validation and submit-event behavior are required.
* Use native constraint validation where it meets the application's needs.
* Clear custom validation messages when fields become valid.
* Display accessible, actionable error messages.
* Handle network failures and server-side validation errors.
* Validate all untrusted input on the server.
* Avoid logging passwords, authentication tokens, or other sensitive form values.
* Revoke object URLs when file previews are no longer needed.

# 🗁 Common Mistakes

**Using `value` to check a checkbox**

Incorrect:

```javascript
if (checkbox.value) {
  console.log("Checked");
}
```

Correct:

```javascript
if (checkbox.checked) {
  console.log("Checked");
}
```

**Using `submit()` when a submit event handler is expected**

Incorrect:

```javascript
form.submit();
```

Correct:

```javascript
form.requestSubmit();
```

**Manually setting multipart Content-Type**

Incorrect:

```javascript
fetch("/api/upload", {
  method: "POST",
  headers: {
    "Content-Type": "multipart/form-data"
  },
  body: new FormData(form)
});
```

Correct:

```javascript
fetch("/api/upload", {
  method: "POST",
  body: new FormData(form)
});
```

**Forgetting that unchecked checkboxes are excluded**

```javascript
const formData = new FormData(form);

console.log(formData.get("terms"));
```

If the checkbox is unchecked, the result is `null` unless the application explicitly handles the missing value.

**Assuming `Object.fromEntries()` preserves repeated fields**

Incorrect for collecting multiple values:

```javascript
const data = Object.fromEntries(new FormData(form));
```

Better:

```javascript
const formData = new FormData(form);

const skills = formData.getAll("skills");
```

**Trusting client-side validation**

Always validate incoming data independently on the server.

# 🗁 Summary

* `HTMLFormElement` provides access to form controls and submission behavior.
* `form.elements` provides access to associated controls.
* `value` reads the current value of most controls.
* `checked` determines checkbox and radio selection states.
* `submit` handles form submission.
* `requestSubmit()` follows normal validation and submit-event behavior.
* `SubmitEvent.submitter` identifies the submit button used.
* `input` and `change` handle different stages of user input.
* `FormData` collects form fields and supports file uploads.
* The Constraint Validation API provides programmatic validation.
* `reset()` restores controls to their default states.
* Accessible error messages improve form usability.
* Server-side validation remains essential for data integrity and security.

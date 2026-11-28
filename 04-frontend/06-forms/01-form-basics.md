# Form Basics

Forms are a fundamental part of web applications. They allow users to provide information, make selections, upload files, and perform actions.

Common examples include:

* Registration and login forms.
* Search forms.
* Contact forms.
* Checkout and payment forms.
* Profile and settings forms.
* Feedback and survey forms.
* File upload forms.
* Filtering and data-entry interfaces.

In frontend development, forms connect the user interface to application logic and backend services.

A typical form workflow looks like this:

```text
User enters information
        ↓
Browser manages form controls
        ↓
User submits the form
        ↓
Frontend handles submission
        ↓
Client-side validation
        ↓
Request sent to the server
        ↓
Server validates and processes data
        ↓
Application displays the result
```

HTML provides native form functionality. JavaScript and frontend frameworks extend that functionality with custom validation, state management, API requests, and interactive behavior.

# 🗁 Understanding the HTML Form Element

The HTML `<form>` element represents a section containing interactive controls for submitting information.

```html
<form action="/register" method="post">
  <label for="username">Username</label>
  <input
    type="text"
    id="username"
    name="username"
    required
  />

  <label for="email">Email</label>
  <input
    type="email"
    id="email"
    name="email"
    required
  />

  <button type="submit">Register</button>
</form>
```

Important parts:

* `form`: Defines the form boundary.
* `action`: Specifies where the submitted data should be sent.
* `method`: Defines the HTTP method.
* `label`: Provides an accessible name for a control.
* `input`: Collects user information.
* `name`: Defines the submitted data key.
* `required`: Makes a field mandatory.
* `button`: Triggers form submission.

A form can contain multiple types of controls, including text fields, checkboxes, radio buttons, dropdowns, and file inputs.

# 🗁 Form Submission Lifecycle

When a user submits a form, the browser follows a sequence of operations.

```text
User clicks Submit or presses Enter
              ↓
Browser identifies the submitted form
              ↓
Constraint validation runs
              ↓
Invalid controls?
       ┌──────┴──────┐
      Yes            No
       ↓              ↓
Show validation    Dispatch submit event
message                 ↓
                    Form submission
                         ↓
                 Build submitted data
                         ↓
                 Send HTTP request
                         ↓
                 Process server response
```

The browser performs native constraint validation unless validation is disabled with `novalidate` or the submission uses a submit button with `formnovalidate`.

JavaScript can intercept the submission through the `submit` event.

```html
<form id="contact-form">
  <label for="message">Message</label>
  <textarea
    id="message"
    name="message"
    required
  ></textarea>

  <button type="submit">Send</button>
</form>

<script>
  const form = document.querySelector("#contact-form");

  form.addEventListener("submit", (event) => {
    event.preventDefault();

    const formData = new FormData(form);

    console.log(Object.fromEntries(formData.entries()));
  });
</script>
```

`event.preventDefault()` prevents the browser's default navigation-based submission. It allows JavaScript to handle the submission instead.

The browser does not automatically send a request when submission is prevented. Your application must explicitly perform any required processing or network request.

# 🗁 Form Attributes

The `<form>` element supports several attributes that control how information is submitted.

### 🖆 `action`

Specifies the URL that receives the submitted form data.

```html
<form action="/api/register" method="post">
  <!-- Form controls -->
</form>
```

If `action` is omitted, the browser generally submits to the current document URL.

### 🖆 `method`

Defines the HTTP method used for submission.

Common values:

* `get`: Appends successful form controls to the URL as query parameters.
* `post`: Sends form data in the HTTP request body.
* `dialog`: Closes the containing dialog when the form is submitted inside a `<dialog>` element, without a normal network submission.

```html
<form action="/search" method="get">
  <input type="search" name="q" />
  <button type="submit">Search</button>
</form>
```

### 🖆 `enctype`

Defines how the browser encodes submitted data. It is primarily relevant to POST submissions.

| Value | Purpose |
| --- | --- |
| `application/x-www-form-urlencoded` | Default encoding for ordinary form submissions |
| `multipart/form-data` | Supports file uploads |
| `text/plain` | Sends simple plain-text data; rarely appropriate for production forms |

For file uploads:

```html
<form
  action="/upload"
  method="post"
  enctype="multipart/form-data"
>
  <input type="file" name="document" />
  <button type="submit">Upload</button>
</form>
```

When using JavaScript `fetch()` with `FormData`, do not manually set the `Content-Type` header to `multipart/form-data`. The browser must generate the boundary parameter.

### 🖆 `target`

Specifies where to display the response.

Common values:

* `_self`: Current browsing context.
* `_blank`: New browsing context.
* `_parent`: Parent browsing context.
* `_top`: Top-level browsing context.

```html
<form action="/report" method="get" target="_blank">
  <input type="text" name="reportId" />
  <button type="submit">Open Report</button>
</form>
```

### 🖆 `autocomplete`

Controls whether the browser can provide autocomplete suggestions or autofill.

```html
<form autocomplete="on">
  <input
    type="email"
    name="email"
    autocomplete="email"
  />

  <input
    type="text"
    name="username"
    autocomplete="username"
  />
</form>
```

Common values include:

* `on`
* `off`

Individual controls can provide more specific autocomplete tokens, such as `name`, `email`, `username`, `current-password`, and `new-password`.

### 🖆 `novalidate`

Disables the browser's automatic constraint validation when the form is submitted.

```html
<form novalidate>
  <input type="email" name="email" required />
  <button type="submit">Submit</button>
</form>
```

The browser will not automatically block submission because of native validation constraints.

This is useful when implementing a complete custom validation experience. It does not remove the need to validate data.

### 🖆 `accept-charset`

Specifies the character encoding used for form submission.

```html
<form accept-charset="UTF-8">
  <!-- Form controls -->
</form>
```

UTF-8 is the standard modern web encoding and the default expectation for HTML forms. Explicitly specifying it is generally unnecessary.

# 🗁 GET vs POST

GET and POST are two common HTTP methods used by HTML forms.

### 🖆 GET Method

GET submits form values as URL query parameters.

```html
<form action="/search" method="get">
  <label for="query">Search</label>

  <input
    type="search"
    id="query"
    name="q"
  />

  <label for="category">Category</label>

  <select id="category" name="category">
    <option value="frontend">Frontend</option>
    <option value="backend">Backend</option>
  </select>

  <button type="submit">Search</button>
</form>
```

If the user enters `React` and selects `frontend`, the resulting URL resembles:

```text
/search?q=React&category=frontend
```

Characteristics:

* Data is visible in the URL.
* Results can be bookmarked.
* URLs can be shared.
* Browser history contains the submitted parameters.
* Suitable for searches, filters, and read-only queries.
* Not appropriate for passwords, secrets, or sensitive information.

GET requests should be safe and idempotent according to HTTP semantics.

* Safe means the request is not intended to change server state.
* Idempotent means repeating the same request has the same intended effect as making it once.

### 🖆 POST Method

POST sends form data in the HTTP request body.

```html
<form action="/api/register" method="post">
  <label for="name">Full Name</label>

  <input
    type="text"
    id="name"
    name="name"
    required
  />

  <label for="email">Email</label>

  <input
    type="email"
    id="email"
    name="email"
    required
  />

  <button type="submit">Create Account</button>
</form>
```

Characteristics:

* Data is normally sent in the request body.
* Suitable for creating or processing resources.
* Supports different body encodings.
* Commonly used for registration, login, and file uploads.
* Repeating a POST request may create duplicate operations.

POST does not automatically encrypt information. HTTPS is necessary to protect data in transit.

### 🖆 GET vs POST Comparison

| Feature | GET | POST |
| --- | --- | --- |
| Data location | URL query string | Request body |
| Bookmarkable parameters | Yes | Not normally |
| Shareable URL | Yes | Not normally |
| Typical purpose | Retrieve information | Submit or process information |
| Sensitive information | Unsuitable | Better than URL exposure, but still requires HTTPS |
| File upload | Not suitable for normal uploads | Supports multipart encoding |
| Idempotent semantics | Yes | Not guaranteed |

Choose the method according to the operation being performed, not merely according to how much data the form contains.

# 🗁 HTML Form Controls

HTML provides different controls for collecting different kinds of information.

### 🖆 Input Element

The `<input>` element is one of the most commonly used form controls.

Its behavior depends on the `type` attribute.

### 🖆 Text Input

Collects ordinary text.

```html
<input
  type="text"
  name="username"
  placeholder="Enter username"
/>
```

Typical uses:

* Names.
* Usernames.
* Short descriptions.
* General text values.

### 🖆 Email Input

Collects an email address and provides basic browser format validation.

```html
<input
  type="email"
  name="email"
  placeholder="Enter email"
/>
```

The browser checks whether the value resembles a valid email address. This does not prove that the address exists or belongs to the user.

### 🖆 Password Input

Displays entered characters in a concealed form.

```html
<input
  type="password"
  name="password"
  autocomplete="new-password"
/>
```

Useful for:

* Registration passwords.
* Login passwords.
* Password confirmation.

The password is still available to the browser and application. Concealment only affects its visual presentation.

### 🖆 Number Input

Collects numeric values.

```html
<input
  type="number"
  name="age"
  min="1"
  max="120"
  step="1"
/>
```

Useful for quantities, counts, and numeric measurements.

For values such as telephone numbers, postal codes, or identifiers, prefer text inputs because these values are not quantities and may contain leading zeros or symbols.

### 🖆 Telephone Input

Collects telephone numbers.

```html
<input
  type="tel"
  name="phone"
  autocomplete="tel"
  placeholder="+8801XXXXXXXXX"
/>
```

The `tel` type does not enforce a universal telephone-number format.

### 🖆 URL Input

Collects URL values.

```html
<input
  type="url"
  name="website"
  placeholder="https://example.com"
/>
```

The browser performs basic URL-format validation.

### 🖆 Search Input

Represents a search field.

```html
<input
  type="search"
  name="q"
  placeholder="Search..."
/>
```

Some browsers provide search-specific interface behavior.

### 🖆 Date Input

Collects a date.

```html
<input
  type="date"
  name="birthDate"
/>
```

The displayed date format depends on the browser and operating system. The submitted value generally uses `YYYY-MM-DD`.

### 🖆 Time Input

Collects a time.

```html
<input
  type="time"
  name="appointmentTime"
/>
```

The submitted value generally uses a 24-hour representation such as `14:30`.

### 🖆 Checkbox Input

Allows users to select independent options.

```html
<label>
  <input
    type="checkbox"
    name="newsletter"
    value="yes"
  />
  Subscribe to newsletter
</label>
```

Checkboxes can be selected independently.

An unchecked checkbox is not included in the submitted form data.

### 🖆 Radio Input

Allows users to select one option from a group.

```html
<fieldset>
  <legend>Choose a plan</legend>

  <label>
    <input
      type="radio"
      name="plan"
      value="basic"
      checked
    />
    Basic
  </label>

  <label>
    <input
      type="radio"
      name="plan"
      value="premium"
    />
    Premium
  </label>
</fieldset>
```

Radio buttons belonging to the same group share the same `name`.

Only the selected radio button contributes its value to the submitted data.

### 🖆 File Input

Allows users to select files from their device.

```html
<input
  type="file"
  name="avatar"
  accept="image/png, image/jpeg"
/>
```

The `accept` attribute provides a file-selection hint. It does not guarantee that the selected file is valid or safe.

Allow multiple files:

```html
<input
  type="file"
  name="documents"
  multiple
/>
```

### 🖆 Hidden Input

Stores a value that is submitted without displaying a visible control.

```html
<input
  type="hidden"
  name="source"
  value="website"
/>
```

Hidden inputs are useful for non-secret metadata and identifiers.

They are not secure storage. Users can inspect and modify hidden input values.

### 🖆 Range Input

Allows users to select a value within a range.

```html
<label for="volume">Volume</label>

<input
  type="range"
  id="volume"
  name="volume"
  min="0"
  max="100"
  value="50"
/>
```

### 🖆 Color Input

Allows users to select a color.

```html
<input
  type="color"
  name="themeColor"
  value="#2563eb"
/>
```

### 🖆 Submit Input

Creates a form submission control.

```html
<input type="submit" value="Submit Form" />
```

### 🖆 Reset Input

Resets controls to their initial values.

```html
<input type="reset" value="Reset Form" />
```

Use reset controls carefully because users may accidentally lose entered information.

### 🖆 Button Input

Creates a button that can trigger JavaScript behavior.

```html
<input type="button" value="Click Me" />
```

For most modern interfaces, the `<button>` element provides greater flexibility.

# 🗁 Textarea

The `<textarea>` element collects multiline text.

```html
<label for="message">Message</label>

<textarea
  id="message"
  name="message"
  rows="5"
  cols="40"
  placeholder="Write your message..."
></textarea>
```

Important attributes:

* `rows`: Suggested visible number of text rows.
* `cols`: Suggested visible character width.
* `placeholder`: Displays a temporary hint.
* `maxlength`: Restricts the maximum number of characters.
* `minlength`: Defines the minimum number of characters.
* `required`: Makes the field mandatory.
* `readonly`: Prevents editing while allowing submission.

Unlike `<input>`, the initial value of a textarea is placed between its opening and closing tags.

```html
<textarea name="description">Initial description</textarea>
```

# 🗁 Select and Option

The `<select>` element creates a dropdown list.

```html
<label for="country">Country</label>

<select id="country" name="country">
  <option value="">Select a country</option>
  <option value="bd">Bangladesh</option>
  <option value="us">United States</option>
  <option value="uk">United Kingdom</option>
</select>
```

The `option` element defines an available choice.

The `value` attribute determines the submitted value. If omitted, the option's text content is used.

### 🖆 Selected Option

Use `selected` to specify the initial selected option.

```html
<select name="role">
  <option value="developer">Developer</option>
  <option value="designer" selected>Designer</option>
  <option value="manager">Manager</option>
</select>
```

### 🖆 Multiple Selection

Use `multiple` to allow selecting more than one option.

```html
<select name="skills" multiple>
  <option value="html">HTML</option>
  <option value="css">CSS</option>
  <option value="javascript">JavaScript</option>
  <option value="react">React</option>
</select>
```

Multiple selected options produce repeated values under the same name.

### 🖆 Option Groups

Use `<optgroup>` to organize related options.

```html
<select name="framework">
  <optgroup label="Frontend">
    <option value="react">React</option>
    <option value="vue">Vue</option>
  </optgroup>

  <optgroup label="Backend">
    <option value="express">Express</option>
    <option value="django">Django</option>
  </optgroup>
</select>
```

# 🗁 Button Element

The `<button>` element creates an interactive button.

```html
<button type="submit">Submit</button>
<button type="reset">Reset</button>
<button type="button">Open Modal</button>
```

Its `type` attribute determines its behavior.

| Type | Behavior |
| --- | --- |
| `submit` | Submits the associated form |
| `reset` | Resets associated form controls |
| `button` | Performs no default form submission |

Inside a form, a button without an explicit `type` generally behaves as a submit button.

Always specify the intended type to prevent accidental submissions.

A button can also be associated with a form outside its parent structure using the `form` attribute.

```html
<form id="profile-form">
  <input type="text" name="displayName" />
</form>

<button type="submit" form="profile-form">
  Save Profile
</button>
```

# 🗁 Fieldset and Legend

The `<fieldset>` element groups related form controls.

The `<legend>` element provides a caption for that group.

```html
<form>
  <fieldset>
    <legend>Personal Information</legend>

    <label for="firstName">First Name</label>
    <input id="firstName" name="firstName" />

    <label for="lastName">Last Name</label>
    <input id="lastName" name="lastName" />
  </fieldset>
</form>
```

Benefits:

* Improves semantic organization.
* Provides meaningful group descriptions.
* Helps assistive technologies understand related controls.
* Makes complex forms easier to navigate.

Fieldsets are especially useful for radio groups and checkbox groups.

# 🗁 Label Element

The `<label>` element provides an accessible name for a form control.

Labels help users understand what information a field expects.

There are two common association methods.

### 🖆 Explicit Label Association

Connect a label to a control using `for` and `id`.

```html
<label for="email">Email Address</label>

<input
  type="email"
  id="email"
  name="email"
/>
```

The `for` value must match the control's `id`.

This is generally the clearest approach for reusable form markup.

### 🖆 Implicit Label Association

Place the control inside its label.

```html
<label>
  Email Address

  <input
    type="email"
    name="email"
  />
</label>
```

Both approaches provide an accessible label.

Do not rely on placeholders as replacements for labels. Placeholders disappear or become less visible when users enter information.

# 🗁 Output Element

The `<output>` element represents the result of a calculation or user action.

```html
<form oninput="total.value = Number(price.value) * Number(quantity.value)">
  <label for="price">Price</label>
  <input
    type="number"
    id="price"
    name="price"
    value="100"
  />

  <label for="quantity">Quantity</label>
  <input
    type="number"
    id="quantity"
    name="quantity"
    value="2"
  />

  <p>
    Total:
    <output name="total" for="price quantity">200</output>
  </p>
</form>
```

The output element is useful for displaying calculated values.

It is not a normal user-editable input control.

# 🗁 Datalist Element

The `<datalist>` element provides predefined suggestions for an input.

```html
<label for="browser">Choose a browser</label>

<input
  type="text"
  id="browser"
  name="browser"
  list="browser-options"
/>

<datalist id="browser-options">
  <option value="Chrome"></option>
  <option value="Firefox"></option>
  <option value="Safari"></option>
  <option value="Edge"></option>
</datalist>
```

Unlike a `<select>`, users can generally enter values outside the suggested options.

A datalist is useful for autocomplete-style suggestions when a strict selection is not required.

# 🗁 Important Input Attributes

HTML input attributes control the behavior, constraints, and submitted values of form controls.

### 🖆 `name`

Defines the key used when submitting a control's value.

```html
<input
  type="text"
  name="username"
  value="iqbal"
/>
```

Submitted data:

```text
username=iqbal
```

A control generally needs a `name` to participate in standard form submission.

The `id` attribute is used for identification and label association. It does not replace `name`.

### 🖆 `value`

Defines the control's value.

```html
<input
  type="text"
  name="username"
  value="iqbal"
/>
```

For text inputs, this is generally the initial value.

For checkboxes and radio buttons, it defines the value submitted when the control is selected.

### 🖆 `placeholder`

Displays a short hint inside an empty control.

```html
<input
  type="text"
  name="username"
  placeholder="Enter username"
/>
```

A placeholder should supplement a proper label rather than replace it.

### 🖆 `required`

Makes a control mandatory.

```html
<input
  type="email"
  name="email"
  required
/>
```

The browser prevents normal form submission when a required control does not satisfy its validation constraints.

### 🖆 `disabled`

Prevents a control from being interacted with.

```html
<input
  type="text"
  name="username"
  value="iqbal"
  disabled
/>
```

Disabled controls:

* Cannot normally receive focus.
* Cannot be edited.
* Are omitted from form submission.
* Do not participate in constraint validation.

### 🖆 `readonly`

Prevents users from modifying a control while keeping it available for submission.

```html
<input
  type="text"
  name="accountId"
  value="ACC-1024"
  readonly
/>
```

Readonly controls differ from disabled controls:

| Behavior | Disabled | Readonly |
| --- | --- | --- |
| User can edit | No | No |
| Normally focusable | No | Yes |
| Included in form submission | No | Yes |
| Constraint validation | Excluded | Generally barred from constraint validation |

`readonly` applies to supported text-like inputs and textareas, not every input type.

### 🖆 `min` and `max`

Define minimum and maximum values for supported input types.

```html
<input
  type="number"
  name="age"
  min="18"
  max="100"
/>
```

They are also useful for date, time, and range inputs.

### 🖆 `minlength` and `maxlength`

Control the allowed text length.

```html
<input
  type="text"
  name="username"
  minlength="3"
  maxlength="20"
/>
```

These attributes provide browser-side constraints but do not replace server-side validation.

### 🖆 `pattern`

Defines a regular expression that a text-like input must satisfy.

```html
<input
  type="text"
  name="username"
  pattern="[A-Za-z0-9_]{3,20}"
  title="Use 3 to 20 letters, numbers, or underscores."
/>
```

The browser checks the value against the pattern when constraint validation runs.

A pattern does not automatically make an empty optional field invalid. Combine it with `required` when the field must contain a value.

### 🖆 `step`

Defines the permitted increment for numeric and date/time-related controls.

```html
<input
  type="number"
  name="price"
  min="0"
  step="0.01"
/>
```

The step value determines which values satisfy the step constraint relative to the input's step base.

### 🖆 `multiple`

Allows multiple values for supported controls.

```html
<input
  type="file"
  name="attachments"
  multiple
/>
```

It is also supported by email inputs for multiple comma-separated email addresses and by select elements for multiple selections.

### 🖆 `checked`

Sets the initial checked state of a checkbox or radio input.

```html
<input
  type="checkbox"
  name="terms"
  value="accepted"
  checked
/>
```

### 🖆 `selected`

Sets the initial selected option in a select element.

```html
<select name="role">
  <option value="developer" selected>Developer</option>
  <option value="designer">Designer</option>
</select>
```

### 🖆 `autocomplete`

Provides semantic hints for browser autofill.

```html
<input
  type="text"
  name="fullName"
  autocomplete="name"
/>

<input
  type="email"
  name="email"
  autocomplete="email"
/>

<input
  type="password"
  name="password"
  autocomplete="new-password"
/>
```

Correct autocomplete tokens improve usability and reduce unnecessary typing.

### 🖆 `inputmode`

Suggests an appropriate virtual keyboard on supported devices.

```html
<input
  type="text"
  name="verificationCode"
  inputmode="numeric"
/>
```

Common values:

* `none`
* `text`
* `decimal`
* `numeric`
* `tel`
* `search`
* `email`
* `url`

`inputmode` changes keyboard hints, not the underlying input validation rules.

### 🖆 `enterkeyhint`

Suggests the label or behavior of the Enter key on virtual keyboards.

```html
<input
  type="search"
  name="q"
  enterkeyhint="search"
/>
```

Common values include `enter`, `done`, `go`, `next`, `previous`, `search`, and `send`.

### 🖆 `autofocus`

Requests that a control receive focus automatically when the page or relevant dialog loads.

```html
<input
  type="search"
  name="q"
  autofocus
/>
```

Use it selectively. Unexpected autofocus can disrupt keyboard and screen-reader navigation, especially on pages with substantial content.

### 🖆 `form`

Associates a control with a form by its ID.

```html
<form id="account-form">
  <input name="username" />
</form>

<input
  form="account-form"
  name="email"
  type="email"
/>
```

The control can participate in the form even though it is outside the form element.

### 🖆 `formnovalidate`

Disables native validation for a particular submit button.

```html
<form action="/profile" method="post">
  <input
    type="email"
    name="email"
    required
  />

  <button type="submit">Save</button>

  <button
    type="submit"
    formnovalidate
    name="action"
    value="draft"
  >
    Save Draft
  </button>
</form>
```

This is useful when different submission actions have different validation requirements.

# 🗁 Understanding Form Data Submission

The browser does not submit every element inside a form.

It submits successful form controls: controls that are associated with the form, have an applicable `name`, and satisfy the rules for inclusion.

Important behaviors:

* Unnamed controls are generally omitted.
* Disabled controls are omitted.
* Unchecked checkboxes are omitted.
* Unselected radio buttons are omitted.
* Only selected options contribute values.
* Multiple selected options can produce repeated keys.
* Readonly controls are included.
* Hidden inputs are included.
* Submit buttons contribute their values when they initiate submission.

Consider this example:

```html
<form action="/submit" method="get">
  <input
    type="text"
    name="username"
    value="iqbal"
  />

  <input
    type="text"
    value="not-submitted"
  />

  <input
    type="checkbox"
    name="newsletter"
    value="yes"
    checked
  />

  <input
    type="checkbox"
    name="notifications"
    value="yes"
  />

  <input
    type="text"
    name="accountId"
    value="1024"
    disabled
  />

  <button type="submit">Submit</button>
</form>
```

The submitted values include:

```text
username=iqbal
newsletter=yes
```

The unnamed field, unchecked checkbox, and disabled field are omitted.

# 🗁 FormData API

The `FormData` API provides a convenient way to read and construct form data in JavaScript.

### 🖆 Creating FormData

```html
<form id="registration-form">
  <input
    type="text"
    name="username"
    value="iqbal"
  />

  <input
    type="email"
    name="email"
    value="iqbal@example.com"
  />

  <button type="submit">Register</button>
</form>

<script>
  const form = document.querySelector("#registration-form");

  const formData = new FormData(form);

  console.log(formData);
</script>
```

`new FormData(form)` collects the form's successful controls.

It does not collect every visible field indiscriminately.

### 🖆 Reading Values with `get()`

Returns the first value associated with a key.

```javascript
const username = formData.get("username");

console.log(username);
```

### 🖆 Reading Repeated Values with `getAll()`

Returns all values associated with a key.

```html
<select name="skills" multiple>
  <option value="html" selected>HTML</option>
  <option value="css" selected>CSS</option>
  <option value="react" selected>React</option>
</select>
```

```javascript
const skills = formData.getAll("skills");

console.log(skills);
// ["html", "css", "react"]
```

Use `getAll()` when a form field can produce repeated values.

### 🖆 Iterating Through Entries

```javascript
for (const [key, value] of formData.entries()) {
  console.log(key, value);
}
```

You can also use:

```javascript
for (const [key, value] of formData) {
  console.log(key, value);
}
```

### 🖆 Converting FormData to an Object

```javascript
const data = Object.fromEntries(formData.entries());

console.log(data);
```

Example:

```javascript
{
  username: "iqbal",
  email: "iqbal@example.com"
}
```

Important: `Object.fromEntries()` cannot preserve multiple values under the same key. Repeated entries overwrite earlier entries.

For repeated values, use `getAll()` or construct an object that explicitly preserves arrays.

```javascript
const data = {
  username: formData.get("username"),
  skills: formData.getAll("skills")
};
```

### 🖆 Handling Files

For file inputs, FormData provides `File` objects.

```html
<form id="upload-form">
  <input
    type="file"
    name="avatar"
    accept="image/*"
  />
</form>
```

```javascript
const form = document.querySelector("#upload-form");
const formData = new FormData(form);

const avatar = formData.get("avatar");

console.log(avatar instanceof File);
console.log(avatar.name);
console.log(avatar.size);
console.log(avatar.type);
```

FormData is particularly useful when sending form data to an API.

```javascript
async function submitForm(form) {
  const formData = new FormData(form);

  const response = await fetch("/api/register", {
    method: "POST",
    body: formData
  });

  if (!response.ok) {
    throw new Error("Registration failed");
  }

  return response.json();
}
```

When sending FormData through `fetch`, allow the browser to set the multipart content type and boundary automatically.

# 🗁 Native HTML Constraint Validation

HTML includes a built-in validation system called constraint validation.

It allows browsers to check common input requirements without requiring custom JavaScript.

### 🖆 Required Validation

```html
<input
  type="text"
  name="username"
  required
/>
```

The browser prevents normal submission when the required field is empty.

### 🖆 Type Validation

```html
<input
  type="email"
  name="email"
  required
/>
```

The browser checks whether the value satisfies the email input's basic format rules.

### 🖆 Length Validation

```html
<input
  type="text"
  name="username"
  minlength="3"
  maxlength="20"
/>
```

### 🖆 Range Validation

```html
<input
  type="number"
  name="age"
  min="18"
  max="60"
/>
```

### 🖆 Pattern Validation

```html
<input
  type="text"
  name="username"
  pattern="[A-Za-z0-9_]{3,20}"
  required
/>
```

### 🖆 Step Validation

```html
<input
  type="number"
  name="price"
  min="0"
  step="0.5"
/>
```

Values that do not match the permitted step increments can fail validation.

# 🗁 JavaScript Validation Methods

The browser exposes APIs for checking and controlling validation behavior.

### 🖆 `checkValidity()`

Checks whether a form or individual control satisfies its validation constraints.

It returns a boolean.

```javascript
const form = document.querySelector("form");

if (form.checkValidity()) {
  console.log("Form is valid");
} else {
  console.log("Form contains invalid fields");
}
```

This method does not automatically display the browser's validation interface.

### 🖆 `reportValidity()`

Checks validity and asks the browser to display its validation feedback.

```javascript
const form = document.querySelector("form");

const isValid = form.reportValidity();

console.log(isValid);
```

### 🖆 `setCustomValidity()`

Defines a custom validation message for an individual control.

An empty string clears the custom validation error.

```html
<input
  type="text"
  id="username"
  name="username"
/>
```

```javascript
const username = document.querySelector("#username");

username.addEventListener("input", () => {
  if (username.value.length < 3) {
    username.setCustomValidity(
      "Username must contain at least 3 characters."
    );
  } else {
    username.setCustomValidity("");
  }
});
```

If a custom validation message remains set, the field remains invalid even if its other constraints are satisfied.

Clear custom errors when the relevant condition becomes valid.

# 🗁 CSS Validation Pseudo-Classes

CSS provides pseudo-classes for styling controls according to their validation state.

### 🖆 `:valid`

Matches controls that currently satisfy their validation constraints.

```css
input:valid {
  border-color: green;
}
```

### 🖆 `:invalid`

Matches controls that currently violate their validation constraints.

```css
input:invalid {
  border-color: red;
}
```

Be careful when using `:invalid` because required fields can appear invalid immediately when a form first loads.

### 🖆 `:user-invalid`

Represents controls that are invalid after the user has interacted with them, according to browser support and interaction heuristics.

```css
input:user-invalid {
  border-color: red;
}
```

This can provide a less aggressive validation experience, but browser support and behavior should be checked for the target environment.

A production form should provide understandable error messages rather than relying on border colors alone.

# 🗁 Custom Validation Strategy

Native HTML validation is useful for common constraints, but complex applications often require additional validation.

Examples:

* Password confirmation.
* Business-specific rules.
* Username availability.
* Conditional required fields.
* Cross-field comparisons.
* Server-side uniqueness checks.

A common approach combines native HTML constraints with custom application validation.

```html
<form id="signup-form">
  <label for="password">Password</label>
  <input
    type="password"
    id="password"
    name="password"
    minlength="8"
    required
  />

  <label for="confirmPassword">Confirm Password</label>
  <input
    type="password"
    id="confirmPassword"
    name="confirmPassword"
    required
  />

  <button type="submit">Create Account</button>
</form>

<script>
  const form = document.querySelector("#signup-form");
  const password = document.querySelector("#password");
  const confirmPassword = document.querySelector("#confirmPassword");

  function validatePasswordMatch() {
    if (password.value !== confirmPassword.value) {
      confirmPassword.setCustomValidity(
        "Passwords do not match."
      );
    } else {
      confirmPassword.setCustomValidity("");
    }
  }

  confirmPassword.addEventListener("input", validatePasswordMatch);
  password.addEventListener("input", validatePasswordMatch);

  form.addEventListener("submit", (event) => {
    validatePasswordMatch();

    if (!form.reportValidity()) {
      event.preventDefault();
    }
  });
</script>
```

A useful validation strategy should:

* Validate fields at appropriate times.
* Explain what is wrong.
* Tell users how to fix errors.
* Avoid showing errors before users have a reasonable opportunity to enter information.
* Keep browser and custom validation behavior consistent.
* Validate all submitted data on the server.

# 🗁 React Forms Overview

React forms use standard HTML form controls with React event handling and state management.

React applications commonly use two approaches:

* Controlled components: React state owns the current input value.
* Uncontrolled components: The DOM maintains the current input value, which can be read through refs or FormData.

A simple React form submission example:

```tsx
import type { FormEvent } from "react";

function ContactForm() {
  function handleSubmit(event: FormEvent<HTMLFormElement>) {
    event.preventDefault();

    const formData = new FormData(event.currentTarget);

    const data = {
      name: formData.get("name"),
      email: formData.get("email"),
      message: formData.get("message")
    };

    console.log(data);
  }

  return (
    <form onSubmit={handleSubmit}>
      <label htmlFor="name">Name</label>
      <input
        id="name"
        name="name"
        type="text"
        required
      />

      <label htmlFor="email">Email</label>
      <input
        id="email"
        name="email"
        type="email"
        required
      />

      <label htmlFor="message">Message</label>
      <textarea
        id="message"
        name="message"
        required
      />

      <button type="submit">Send Message</button>
    </form>
  );
}

export default ContactForm;
```

Important concepts:

* `onSubmit` handles form submission.
* `preventDefault()` prevents normal browser navigation.
* `FormData` collects successful form controls.
* `name` attributes are essential when using FormData.
* Native HTML validation still works unless disabled.

Controlled and uncontrolled form implementations are covered in their dedicated documents.

### 🖆 React Form Actions

Modern React also supports form actions.

In React 19, a function can be supplied to the form's `action` prop.

```tsx
async function submitMessage(formData: FormData) {
  const message = formData.get("message");

  console.log(message);
}

function MessageForm() {
  return (
    <form action={submitMessage}>
      <textarea name="message" required />

      <button type="submit">
        Send
      </button>
    </form>
  );
}
```

React handles the form action submission workflow. Frameworks such as Next.js can extend this pattern with Server Functions.

React's `useActionState` can manage state associated with an action, while `useFormStatus` from `react-dom` can expose the status of a parent form submission.

These features are covered in more detail in the relevant React and Next.js sections.

# 🗁 Progressive Enhancement

Progressive enhancement means building a functional experience with standard web technologies before adding advanced JavaScript behavior.

A well-structured HTML form can submit information even without client-side JavaScript, provided its server endpoint supports normal form submissions.

```html
<form action="/contact" method="post">
  <label for="email">Email</label>

  <input
    type="email"
    id="email"
    name="email"
    required
  />

  <label for="message">Message</label>

  <textarea
    id="message"
    name="message"
    required
  ></textarea>

  <button type="submit">Send</button>
</form>
```

JavaScript can later enhance this form with:

* Inline validation.
* Loading indicators.
* Asynchronous submission.
* Dynamic fields.
* Better error presentation.
* Optimistic user feedback.

The underlying form should retain meaningful semantics and a clear submission path.

# 🗁 Form Accessibility

Accessible forms are easier to use for everyone, including people who rely on keyboards, screen readers, or other assistive technologies.

### 🖆 Use Proper Labels

Every form control should have an accessible name.

```html
<label for="email">Email Address</label>
<input id="email" name="email" type="email" />
```

### 🖆 Group Related Controls

Use `fieldset` and `legend` for related choices.

```html
<fieldset>
  <legend>Preferred contact method</legend>

  <label>
    <input type="radio" name="contact" value="email" />
    Email
  </label>

  <label>
    <input type="radio" name="contact" value="phone" />
    Phone
  </label>
</fieldset>
```

### 🖆 Provide Instructions

Explain important requirements before users submit information.

```html
<label for="password">Password</label>

<p id="password-help">
  Use at least 8 characters.
</p>

<input
  type="password"
  id="password"
  name="password"
  minlength="8"
  aria-describedby="password-help"
/>
```

### 🖆 Associate Error Messages

Use `aria-describedby` to connect a control with its error message.

```html
<label for="email">Email Address</label>

<input
  type="email"
  id="email"
  name="email"
  aria-describedby="email-error"
/>

<p id="email-error">
  Enter a valid email address.
</p>
```

For dynamic validation, consider using `aria-invalid="true"` when the control is invalid and clearing it when the error is resolved.

### 🖆 Support Keyboard Navigation

Users should be able to:

* Move between controls using the keyboard.
* Activate buttons using standard keyboard interactions.
* Select radio buttons and options.
* Identify the currently focused control.
* Submit the form without relying exclusively on a mouse.

### 🖆 Do Not Depend on Color Alone

An invalid field should not be identified only by a red border.

Provide a clear textual error message and an appropriate accessible association.

# 🗁 Form Security Fundamentals

Frontend validation improves usability, but it cannot guarantee data security.

Users can bypass client-side validation by modifying requests, disabling JavaScript, or sending requests directly to an endpoint.

Important security practices include:

* Always validate submitted data on the server.
* Use HTTPS to protect data in transit.
* Apply appropriate CSRF protections to state-changing requests when required by the application's authentication architecture.
* Encode output appropriately to prevent injection vulnerabilities.
* Never trust hidden input values.
* Never expose passwords, access tokens, or secrets in GET query strings.
* Validate uploaded file size, type, content, and authorization on the server.
* Enforce authorization on the backend.
* Avoid logging sensitive form values unnecessarily.
* Apply rate limiting to sensitive operations such as login and verification.

A frontend form is an input boundary, not a security boundary.

# 🗁 Common Form Mistakes

### 🖆 Using Placeholder Instead of Label

Incorrect:

```html
<input
  type="email"
  placeholder="Email Address"
/>
```

Better:

```html
<label for="email">Email Address</label>

<input
  type="email"
  id="email"
  name="email"
  placeholder="name@example.com"
/>
```

### 🖆 Forgetting the Name Attribute

Incorrect:

```html
<input type="text" id="username" />
```

Better:

```html
<input
  type="text"
  id="username"
  name="username"
/>
```

Without a `name`, the control is generally excluded from standard form submission.

### 🖆 Using GET for Sensitive Information

Incorrect:

```html
<form action="/login" method="get">
  <input type="text" name="username" />
  <input type="password" name="password" />
  <button type="submit">Login</button>
</form>
```

Better:

```html
<form action="/login" method="post">
  <input type="text" name="username" />
  <input type="password" name="password" />
  <button type="submit">Login</button>
</form>
```

Use HTTPS and appropriate server-side security controls as well.

### 🖆 Forgetting Button Types

Incorrect:

```html
<form>
  <button>Open Settings</button>
</form>
```

This button normally submits the form.

Better:

```html
<form>
  <button type="button">Open Settings</button>
  <button type="submit">Save</button>
</form>
```

### 🖆 Assuming Disabled Fields Are Submitted

Disabled controls are excluded from normal form submission.

If a value must be submitted but should not be editable, a readonly control may be appropriate for supported input types. The server must still validate the value.

### 🖆 Assuming Client-Side Validation Is Secure

HTML constraints can be bypassed.

Always validate data on the backend before trusting or processing it.

### 🖆 Using Incorrect Input Types

Do not use `type="number"` for phone numbers or postal codes.

Choose input types based on the meaning of the data, not merely its appearance.

# 🗁 Practical Exercises

### 🖆 Exercise: Build a Registration Form

Create a registration form containing:

* Full name.
* Username.
* Email address.
* Password.
* Password confirmation.
* Date of birth.
* Account type using radio buttons.
* Terms and conditions checkbox.
* Submit button.

Requirements:

* Use semantic HTML.
* Associate labels with all controls.
* Add appropriate `name` attributes.
* Use suitable input types.
* Apply native validation constraints.
* Group related radio buttons with `fieldset` and `legend`.

### 🖆 Exercise: Build a Search Form

Create a search interface containing:

* Search keyword.
* Category dropdown.
* Minimum price.
* Maximum price.
* Availability checkbox.
* Search button.

Requirements:

* Use GET submission.
* Inspect the resulting URL.
* Confirm that submitted controls use meaningful names.
* Ensure the form can be bookmarked and shared.

### 🖆 Exercise: Build a File Upload Form

Create a file upload form containing:

* Document title.
* File input.
* Description.
* Submit button.

Requirements:

* Use POST.
* Set `enctype="multipart/form-data"`.
* Allow multiple files.
* Use the `accept` attribute appropriately.
* Inspect file values through FormData.
* Explain which checks must happen on the server.

### 🖆 Exercise: Explore FormData

Build a form with:

* Text input.
* Email input.
* Multiple checkboxes.
* Multiple-select dropdown.
* File input.

Use JavaScript to:

* Create a FormData instance.
* Read individual values with `get()`.
* Read repeated values with `getAll()`.
* Iterate over entries.
* Convert appropriate fields to an object.
* Explain why `Object.fromEntries()` loses repeated values.

### 🖆 Exercise: Implement Custom Validation

Build a password registration form.

Requirements:

* Password must contain at least eight characters.
* Confirmation must match the password.
* Use `setCustomValidity()`.
* Use `reportValidity()`.
* Clear validation errors when the values become valid.

# 🗁 Key Takeaways

* HTML forms provide the standard mechanism for collecting and submitting user information.
* The `<form>` element defines a submission boundary.
* GET is generally appropriate for retrieval and searchable parameters.
* POST is commonly used for creating or processing information.
* The `name` attribute determines the submitted key of a form control.
* Disabled controls and unchecked checkboxes are not submitted.
* Readonly controls are generally submitted.
* Labels provide accessible names for controls.
* Fieldsets and legends organize related controls.
* FormData provides a convenient JavaScript interface for collecting submitted values and files.
* Native constraint validation handles common input requirements.
* Custom validation can implement application-specific rules.
* React extends native form behavior through event handling, state management, and form actions.
* Progressive enhancement preserves meaningful functionality without depending entirely on JavaScript.
* Client-side validation improves usability but never replaces server-side validation.

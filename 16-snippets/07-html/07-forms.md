# HTML Forms

HTML forms provide a structured way to collect user input and submit information to a server or process it using JavaScript.

Forms are essential for interactive web applications. Common use cases include:

* User registration and login.
* Contact forms.
* Search interfaces.
* Feedback and survey forms.
* Product ordering and checkout.
* File uploads.
* Application and booking systems.

The `<form>` element acts as a container for controls such as text fields, checkboxes, radio buttons, dropdowns, and buttons.

# 🗁 Basic Form Structure

A basic HTML form uses `<form>`, `<label>`, `<input>`, and `<button>` elements.

```html
<form action="/submit" method="post">
  <label for="username">Username:</label>
  <input
    type="text"
    id="username"
    name="username"
  >

  <button type="submit">Submit</button>
</form>
```

Important parts:

* `<form>` defines the form container.
* `action` specifies the URL that receives the submitted data.
* `method` determines how the browser sends the data.
* `<label>` describes an input field.
* `<input>` creates an interactive input control.
* `name` identifies the submitted field.
* `id` provides a unique identifier within the document.
* `<button>` provides an action.

The `name` attribute is particularly important because form submission uses field names to identify values. An input without a `name` is generally not included in the submitted form data.

# 🗁 The Form Element

The `<form>` element supports several attributes that control submission behavior.

| Attribute | Purpose |
|---|---|
| `action` | Specifies the submission destination |
| `method` | Defines the HTTP submission method |
| `enctype` | Defines how form data is encoded |
| `target` | Specifies where the response is displayed |
| `autocomplete` | Controls browser autocomplete behavior |
| `novalidate` | Disables native form validation during submission |
| `name` | Assigns a name to the form |
| `accept-charset` | Specifies the character encoding used for submission |

Example:

```html
<form
  action="/register"
  method="post"
  autocomplete="on"
>
  <label for="email">Email:</label>
  <input
    type="email"
    id="email"
    name="email"
    autocomplete="email"
    required
  >

  <button type="submit">Register</button>
</form>
```

# 🗁 GET and POST Methods

The `method` attribute determines how form data is submitted.

# 🗁 GET Method

The GET method appends form data to the URL as query parameters.

```html
<form action="/search" method="get">
  <label for="query">Search:</label>
  <input
    type="search"
    id="query"
    name="q"
  >

  <button type="submit">Search</button>
</form>
```

Example resulting URL:

```text
https://example.com/search?q=html
```

Characteristics:

* Form values appear in the URL.
* Suitable for search, filtering, and retrieving resources.
* URLs can be bookmarked and shared.
* Data is subject to URL length limitations.
* Not suitable for sensitive information.

# 🗁 POST Method

The POST method sends form data in the HTTP request body.

```html
<form action="/login" method="post">
  <label for="username">Username:</label>
  <input
    type="text"
    id="username"
    name="username"
    required
  >

  <label for="password">Password:</label>
  <input
    type="password"
    id="password"
    name="password"
    required
  >

  <button type="submit">Login</button>
</form>
```

Characteristics:

* Form values are sent in the request body.
* Suitable for creating or changing server-side resources.
* Data is not displayed in the URL query string.
* Requires appropriate server-side handling.
* HTTPS should be used to protect data during transmission.

POST does not automatically encrypt submitted data. HTTPS provides transport encryption.

# 🗁 GET vs POST

| Feature | GET | POST |
|---|---|---|
| Data location | URL query string | Request body |
| Typical purpose | Retrieve information | Submit or modify information |
| Bookmarkable | Usually yes | No |
| Shareable URL | Usually yes | No |
| Sensitive data | Not appropriate | Better suited, with HTTPS |
| Browser caching | May be cached | Not normally cached by default |
| URL length | Limited by practical URL limits | Not limited by URL length |
| Idempotency | Intended to be safe and idempotent | Not inherently idempotent |

Choose the method according to the operation being performed, not simply according to the amount of data.

# 🗁 Input Element

The `<input>` element creates different types of form controls using its `type` attribute.

Basic syntax:

```html
<input
  type="text"
  name="username"
  id="username"
>
```

Common attributes:

| Attribute | Purpose |
|---|---|
| `type` | Defines the input control type |
| `name` | Identifies the submitted field |
| `id` | Provides a unique element identifier |
| `value` | Sets the initial or current value |
| `placeholder` | Displays a short input hint |
| `required` | Makes the field mandatory |
| `disabled` | Disables the control |
| `readonly` | Prevents user editing |
| `min` | Sets the minimum permitted value |
| `max` | Sets the maximum permitted value |
| `minlength` | Sets the minimum text length |
| `maxlength` | Sets the maximum text length |
| `step` | Defines valid numeric increments |
| `pattern` | Defines a regular-expression validation pattern |
| `autocomplete` | Provides autocomplete guidance |
| `autofocus` | Requests initial keyboard focus |
| `multiple` | Allows multiple values where supported |
| `checked` | Sets an initial checked state |
| `accept` | Restricts selectable file types in file inputs |
| `list` | Associates the input with a datalist |

# 🗁 Text Input Types

HTML provides several input types for collecting text and related information.

# 🗁 Text

The `text` input accepts a single line of plain text.

```html
<label for="fullname">Full Name:</label>
<input
  type="text"
  id="fullname"
  name="fullname"
  placeholder="Enter your full name"
  required
>
```

# 🗁 Password

The `password` input masks the entered characters visually.

```html
<label for="password">Password:</label>
<input
  type="password"
  id="password"
  name="password"
  minlength="8"
  required
>
```

Masking does not encrypt the value. Password handling and secure transmission must be implemented properly.

# 🗁 Email

The `email` input provides basic browser validation for email address formatting.

```html
<label for="email">Email:</label>
<input
  type="email"
  id="email"
  name="email"
  placeholder="user@example.com"
  required
>
```

For multiple email addresses:

```html
<input
  type="email"
  name="emails"
  multiple
>
```

# 🗁 Search

The `search` input is intended for search queries.

```html
<label for="search">Search:</label>
<input
  type="search"
  id="search"
  name="q"
  placeholder="Search documentation"
>
```

# 🗁 URL

The `url` input provides basic validation for URL formatting.

```html
<label for="website">Website:</label>
<input
  type="url"
  id="website"
  name="website"
  placeholder="https://example.com"
>
```

# 🗁 Telephone

The `tel` input is designed for telephone numbers.

```html
<label for="phone">Phone Number:</label>
<input
  type="tel"
  id="phone"
  name="phone"
  placeholder="+8801700000000"
  autocomplete="tel"
>
```

Telephone validation depends on the application because phone number formats vary across countries.

# 🗁 Numeric Input Types

HTML provides numeric controls for collecting quantities, measurements, and other numeric values.

# 🗁 Number

The `number` input accepts numeric values.

```html
<label for="age">Age:</label>
<input
  type="number"
  id="age"
  name="age"
  min="18"
  max="100"
  step="1"
>
```

# 🗁 Range

The `range` input provides a slider control.

```html
<label for="volume">Volume:</label>
<input
  type="range"
  id="volume"
  name="volume"
  min="0"
  max="100"
  value="50"
>
```

# 🗁 Date and Time Inputs

HTML provides specialized input types for date and time values.

| Type | Purpose |
|---|---|
| `date` | Select a calendar date |
| `time` | Select a time |
| `datetime-local` | Select a local date and time |
| `month` | Select a month and year |
| `week` | Select a week and year |

Examples:

```html
<label for="birthdate">Date of Birth:</label>
<input
  type="date"
  id="birthdate"
  name="birthdate"
>

<label for="meeting-time">Meeting Time:</label>
<input
  type="time"
  id="meeting-time"
  name="meeting-time"
>

<label for="appointment">Appointment:</label>
<input
  type="datetime-local"
  id="appointment"
  name="appointment"
>

<label for="billing-month">Billing Month:</label>
<input
  type="month"
  id="billing-month"
  name="billing-month"
>

<label for="week">Week:</label>
<input
  type="week"
  id="week"
  name="week"
>
```

Date and time values are submitted in standardized formats, even when browsers display them according to the user's locale.

# 🗁 Checkbox

A checkbox allows users to select zero, one, or multiple independent options.

```html
<fieldset>
  <legend>Select Your Skills</legend>

  <label>
    <input
      type="checkbox"
      name="skills"
      value="html"
    >
    HTML
  </label>

  <label>
    <input
      type="checkbox"
      name="skills"
      value="css"
    >
    CSS
  </label>

  <label>
    <input
      type="checkbox"
      name="skills"
      value="javascript"
    >
    JavaScript
  </label>
</fieldset>
```

When multiple checkboxes share the same `name`, each checked value can be submitted.

# 🗁 Radio Button

Radio buttons allow users to select one option from a group.

```html
<fieldset>
  <legend>Select Gender</legend>

  <label>
    <input
      type="radio"
      name="gender"
      value="male"
      required
    >
    Male
  </label>

  <label>
    <input
      type="radio"
      name="gender"
      value="female"
    >
    Female
  </label>

  <label>
    <input
      type="radio"
      name="gender"
      value="other"
    >
    Other
  </label>
</fieldset>
```

Radio buttons are grouped by sharing the same `name`. Selecting one option automatically deselects another option in that group.

# 🗁 File Input

The `file` input allows users to select files from their devices.

```html
<form
  action="/upload"
  method="post"
  enctype="multipart/form-data"
>
  <label for="document">Upload Document:</label>

  <input
    type="file"
    id="document"
    name="document"
    accept=".pdf,.doc,.docx"
    required
  >

  <button type="submit">Upload</button>
</form>
```

Important attributes:

* `accept` suggests which file types the browser should allow users to select.
* `multiple` permits selecting multiple files.
* `capture` can request a device capture mechanism where supported.

Example:

```html
<input
  type="file"
  name="photos"
  accept="image/*"
  multiple
>
```

The `accept` attribute is not a security boundary. The server must validate uploaded files independently.

# 🗁 Hidden Input

The `hidden` input stores a value that is submitted with the form but is not displayed as a visible control.

```html
<input
  type="hidden"
  name="form_id"
  value="contact-form"
>
```

Hidden inputs are not secure storage. Users can inspect and modify their values, so the server must not trust them for authorization or sensitive information.

# 🗁 Color Input

The `color` input provides a color picker.

```html
<label for="theme-color">Choose Theme Color:</label>
<input
  type="color"
  id="theme-color"
  name="theme_color"
  value="#3366ff"
>
```

# 🗁 Submit and Reset Inputs

HTML provides input types for submitting and resetting forms.

```html
<input type="submit" value="Submit Form">
<input type="reset" value="Reset Form">
```

A reset control restores form controls to their initial values. It does not necessarily clear every control or reset application state managed by JavaScript.

# 🗁 Labels

The `<label>` element provides an accessible name for a form control.

There are two common ways to associate a label with an input.

Explicit association:

```html
<label for="username">Username:</label>

<input
  type="text"
  id="username"
  name="username"
>
```

Implicit association:

```html
<label>
  Username:
  <input
    type="text"
    name="username"
  >
</label>
```

Explicit association is often easier to maintain, especially in complex forms.

A label should describe the purpose of the control. Placeholder text should not replace a proper label because it disappears or becomes less visible during interaction.

# 🗁 Textarea

The `<textarea>` element creates a multiline text input.

```html
<label for="message">Message:</label>

<textarea
  id="message"
  name="message"
  rows="5"
  cols="40"
  placeholder="Write your message..."
></textarea>
```

Important attributes:

| Attribute | Purpose |
|---|---|
| `rows` | Defines the initial visible number of text lines |
| `cols` | Defines the initial visible text width |
| `placeholder` | Displays a temporary hint |
| `minlength` | Sets minimum text length |
| `maxlength` | Sets maximum text length |
| `required` | Makes the field mandatory |
| `readonly` | Prevents editing |

Unlike `<input>`, the initial value of a `<textarea>` is written between its opening and closing tags.

```html
<textarea name="description">Default description</textarea>
```

CSS can control its appearance and resizing behavior.

```css
textarea {
  width: 100%;
  min-height: 120px;
  padding: 10px;
  resize: vertical;
}
```

# 🗁 Select Dropdown

The `<select>` element creates a dropdown list.

```html
<label for="department">Department:</label>

<select id="department" name="department">
  <option value="">Select Department</option>
  <option value="engineering">Engineering</option>
  <option value="design">Design</option>
  <option value="marketing">Marketing</option>
</select>
```

Important attributes:

| Attribute | Purpose |
|---|---|
| `name` | Identifies submitted data |
| `required` | Requires an option to be selected |
| `multiple` | Allows multiple selections |
| `size` | Controls the number of visible options |
| `disabled` | Disables the control |
| `autocomplete` | Provides autocomplete guidance |

# 🗁 Selected Option

The `selected` attribute specifies the initial selected option.

```html
<select name="country">
  <option value="bd" selected>Bangladesh</option>
  <option value="in">India</option>
  <option value="us">United States</option>
</select>
```

# 🗁 Option Groups

The `<optgroup>` element groups related options.

```html
<label for="technology">Choose Technology:</label>

<select id="technology" name="technology">
  <optgroup label="Frontend">
    <option value="html">HTML</option>
    <option value="css">CSS</option>
    <option value="javascript">JavaScript</option>
  </optgroup>

  <optgroup label="Backend">
    <option value="nodejs">Node.js</option>
    <option value="python">Python</option>
    <option value="php">PHP</option>
  </optgroup>
</select>
```

# 🗁 Multiple Selection

The `multiple` attribute allows users to select more than one option.

```html
<label for="languages">Programming Languages:</label>

<select
  id="languages"
  name="languages"
  multiple
  size="4"
>
  <option value="javascript">JavaScript</option>
  <option value="typescript">TypeScript</option>
  <option value="python">Python</option>
  <option value="php">PHP</option>
</select>
```

The browser's interaction for selecting multiple options may vary by operating system and browser.

# 🗁 Datalist

The `<datalist>` element provides suggested values for an input.

```html
<label for="browser">Choose Browser:</label>

<input
  type="text"
  id="browser"
  name="browser"
  list="browser-options"
>

<datalist id="browser-options">
  <option value="Chrome">
  <option value="Firefox">
  <option value="Edge">
  <option value="Safari">
</datalist>
```

Unlike `<select>`, a datalist does not restrict users to the listed options. They can generally enter their own values.

# 🗁 Fieldset and Legend

The `<fieldset>` element groups related form controls. The `<legend>` element provides a caption for the group.

```html
<form>
  <fieldset>
    <legend>Personal Information</legend>

    <label for="name">Full Name:</label>
    <input
      type="text"
      id="name"
      name="name"
    >

    <label for="email">Email:</label>
    <input
      type="email"
      id="email"
      name="email"
    >
  </fieldset>

  <fieldset>
    <legend>Account Information</legend>

    <label for="username">Username:</label>
    <input
      type="text"
      id="username"
      name="username"
    >

    <label for="password">Password:</label>
    <input
      type="password"
      id="password"
      name="password"
    >
  </fieldset>

  <button type="submit">Register</button>
</form>
```

Fieldsets improve organization and help assistive technologies understand relationships between controls.

# 🗁 Button Element

The `<button>` element creates an interactive button.

```html
<button type="submit">Submit</button>
<button type="reset">Reset</button>
<button type="button">Custom Action</button>
```

The `type` attribute determines the button's behavior.

| Type | Behavior |
|---|---|
| `submit` | Submits the associated form |
| `reset` | Resets form controls to their initial values |
| `button` | Does not perform a form action by default |

A `<button>` placed inside a form defaults to `submit` when no type is specified. Explicitly declare its type to avoid unintended submissions.

Buttons can also be associated with a form using the `form` attribute, even when they are outside the form element.

```html
<form id="profile-form" action="/profile" method="post">
  <label for="display-name">Display Name:</label>
  <input
    type="text"
    id="display-name"
    name="display_name"
  >
</form>

<button type="submit" form="profile-form">
  Save Profile
</button>
```

# 🗁 Form Validation

HTML provides built-in constraint validation. Browsers can check many input values before allowing form submission.

Common validation attributes:

| Attribute | Purpose |
|---|---|
| `required` | Requires a value |
| `minlength` | Defines minimum text length |
| `maxlength` | Defines maximum text length |
| `min` | Defines minimum numeric or date value |
| `max` | Defines maximum numeric or date value |
| `step` | Defines allowed numeric increments |
| `pattern` | Defines a regular-expression constraint |
| `type` | Provides type-specific validation |

# 🗁 Required Fields

The `required` attribute prevents submission when a required control is empty.

```html
<form>
  <label for="username">Username:</label>

  <input
    type="text"
    id="username"
    name="username"
    required
  >

  <button type="submit">Submit</button>
</form>
```

# 🗁 Length Validation

Use `minlength` and `maxlength` to constrain text length.

```html
<label for="username">Username:</label>

<input
  type="text"
  id="username"
  name="username"
  minlength="3"
  maxlength="20"
  required
>
```

# 🗁 Numeric Validation

Use `min`, `max`, and `step` for numeric values.

```html
<label for="quantity">Quantity:</label>

<input
  type="number"
  id="quantity"
  name="quantity"
  min="1"
  max="100"
  step="1"
  required
>
```

For decimal values:

```html
<input
  type="number"
  name="price"
  min="0"
  max="1000"
  step="0.01"
>
```

# 🗁 Pattern Validation

The `pattern` attribute accepts a regular expression used to validate text input.

```html
<label for="code">Employee Code:</label>

<input
  type="text"
  id="code"
  name="employee_code"
  pattern="[A-Z]{3}-[0-9]{4}"
  title="Use the format ABC-1234"
  required
>
```

The pattern must match the entire input value.

Use `title` or nearby explanatory text to explain the expected format. Browser validation messages vary, so do not rely on them as the only source of instructions.

# 🗁 Disabling Validation

The `novalidate` attribute disables the browser's automatic constraint validation when submitting a form.

```html
<form action="/submit" method="post" novalidate>
  <input
    type="email"
    name="email"
    required
  >

  <button type="submit">Submit</button>
</form>
```

The `formnovalidate` attribute can disable validation for a particular submit button.

```html
<form action="/submit" method="post">
  <input
    type="email"
    name="email"
    required
  >

  <button type="submit">Submit</button>

  <button
    type="submit"
    formnovalidate
  >
    Save Draft
  </button>
</form>
```

# 🗁 Disabled and Readonly Controls

Both `disabled` and `readonly` prevent ordinary user editing, but their behavior differs.

| Feature | `disabled` | `readonly` |
|---|---|---|
| User can edit | No | No |
| Included in form submission | No | Yes, when otherwise successful |
| Receives normal focus | No | Yes |
| Constraint validation | Excluded | Exempt from constraint validation |
| Typical use | Unavailable controls | Displaying non-editable values |

Examples:

```html
<input
  type="text"
  name="username"
  value="rahim"
  readonly
>

<input
  type="text"
  name="account_status"
  value="inactive"
  disabled
>
```

The `readonly` attribute does not apply to every input type. It is generally used with text-like inputs and `<textarea>`.

# 🗁 Form Autocomplete

The `autocomplete` attribute controls browser suggestions and autofill behavior.

```html
<form autocomplete="on">
  <label for="fullname">Full Name:</label>
  <input
    type="text"
    id="fullname"
    name="fullname"
    autocomplete="name"
  >

  <label for="email">Email:</label>
  <input
    type="email"
    id="email"
    name="email"
    autocomplete="email"
  >

  <label for="phone">Phone:</label>
  <input
    type="tel"
    id="phone"
    name="phone"
    autocomplete="tel"
  >
</form>
```

Common autocomplete tokens:

| Token | Purpose |
|---|---|
| `name` | Full name |
| `given-name` | First or given name |
| `family-name` | Last or family name |
| `email` | Email address |
| `username` | Username |
| `current-password` | Existing password |
| `new-password` | New password |
| `tel` | Telephone number |
| `street-address` | Street address |
| `postal-code` | Postal code |
| `country` | Country name |
| `cc-name` | Name on a payment card |
| `cc-number` | Payment card number |

Autocomplete improves user experience and reduces repetitive typing.

# 🗁 Form Encoding

The `enctype` attribute defines how form data is encoded when using POST.

Common values:

| Value | Description |
|---|---|
| `application/x-www-form-urlencoded` | Default URL-encoded form submission |
| `multipart/form-data` | Used for multipart data, especially file uploads |
| `text/plain` | Sends form data as plain text |

For file uploads, use `multipart/form-data`.

```html
<form
  action="/upload"
  method="post"
  enctype="multipart/form-data"
>
  <label for="file">Select File:</label>

  <input
    type="file"
    id="file"
    name="file"
    required
  >

  <button type="submit">Upload</button>
</form>
```

# 🗁 Associating Controls with Forms

A form control does not always need to be physically inside its form element. The `form` attribute associates it with a form by ID.

```html
<form id="registration" action="/register" method="post">
  <label for="username">Username:</label>

  <input
    type="text"
    id="username"
    name="username"
  >
</form>

<label for="email">Email:</label>

<input
  type="email"
  id="email"
  name="email"
  form="registration"
>

<button type="submit" form="registration">
  Register
</button>
```

This is useful when designing complex layouts where controls are visually separated but belong to the same form.

# 🗁 Submit Button Overrides

Submit buttons can override certain form attributes.

| Attribute | Purpose |
|---|---|
| `formaction` | Overrides the form's `action` |
| `formmethod` | Overrides the form's `method` |
| `formenctype` | Overrides the form's `enctype` |
| `formtarget` | Overrides the form's `target` |
| `formnovalidate` | Disables validation for that submission |

Example:

```html
<form action="/publish" method="post">
  <label for="title">Article Title:</label>

  <input
    type="text"
    id="title"
    name="title"
    required
  >

  <button type="submit">
    Publish
  </button>

  <button
    type="submit"
    formaction="/draft"
    formmethod="post"
    formnovalidate
  >
    Save Draft
  </button>
</form>
```

The first button submits to `/publish`. The second submits to `/draft` and bypasses native validation.

# 🗁 CSS Styling for Forms

CSS can make forms easier to read and interact with.

```html
<form class="contact-form">
  <label for="name">Name</label>
  <input
    type="text"
    id="name"
    name="name"
    required
  >

  <label for="email">Email</label>
  <input
    type="email"
    id="email"
    name="email"
    required
  >

  <label for="message">Message</label>
  <textarea
    id="message"
    name="message"
    rows="5"
    required
  ></textarea>

  <button type="submit">Send Message</button>
</form>
```

```css
.contact-form {
  max-width: 500px;
  margin: 0 auto;
  display: grid;
  gap: 12px;
}

.contact-form label {
  font-weight: 600;
}

.contact-form input,
.contact-form textarea {
  width: 100%;
  box-sizing: border-box;
  padding: 10px;
  border: 1px solid #ccc;
  border-radius: 6px;
  font: inherit;
}

.contact-form input:focus,
.contact-form textarea:focus {
  outline: 2px solid #3366ff;
  outline-offset: 2px;
}

.contact-form button {
  padding: 12px;
  border: none;
  border-radius: 6px;
  background: #2457c5;
  color: white;
  cursor: pointer;
  font: inherit;
}

.contact-form button:hover {
  background: #19449f;
}
```

# 🗁 Styling Validation States

CSS pseudo-classes can represent the state of form controls.

```css
input:required {
  border-left: 3px solid orange;
}

input:valid {
  border-color: green;
}

input:invalid {
  border-color: red;
}

input:disabled {
  background-color: #eee;
  cursor: not-allowed;
}

input:read-only {
  background-color: #f5f5f5;
}
```

Use `:valid` and `:invalid` carefully. An empty optional input may be valid, while an empty required input is invalid.

The `:focus`, `:focus-visible`, and `:focus-within` pseudo-classes can improve keyboard interaction and form navigation.

```css
input:focus-visible,
textarea:focus-visible,
select:focus-visible,
button:focus-visible {
  outline: 2px solid #2457c5;
  outline-offset: 2px;
}

fieldset:focus-within {
  border-color: #2457c5;
}
```

# 🗁 Form Submission Lifecycle

A typical browser form submission follows this process:

```mermaid
flowchart TD
    A[User enters form data] --> B[User activates Submit]
    B --> C{Native validation}
    C -->|Invalid| D[Browser displays validation feedback]
    D --> A
    C -->|Valid| E[Form data is constructed]
    E --> F[Form data is encoded]
    F --> G[HTTP request is sent]
    G --> H[Server processes request]
    H --> I[Server returns response]
    I --> J[Browser displays response]
```

The exact behavior can differ when JavaScript intercepts submission, when a submit button overrides form attributes, or when the application uses an API request.

# 🗁 JavaScript Form Handling

JavaScript can handle form submission without performing the browser's default navigation.

The `submit` event fires when a form is submitted. The `FormData` interface provides access to successful form controls.

```html
<form id="contact-form">
  <label for="name">Name:</label>
  <input
    type="text"
    id="name"
    name="name"
    required
  >

  <label for="email">Email:</label>
  <input
    type="email"
    id="email"
    name="email"
    required
  >

  <button type="submit">Submit</button>
</form>

<script>
  const form = document.querySelector("#contact-form");

  form.addEventListener("submit", (event) => {
    event.preventDefault();

    const formData = new FormData(form);

    const data = Object.fromEntries(formData.entries());

    console.log(data);
  });
</script>
```

Example output:

```javascript
{
  name: "Rahim",
  email: "rahim@example.com"
}
```

`Object.fromEntries()` is suitable when each field name has a single value. When multiple controls share a name, such as multiple selected checkboxes, use `FormData.getAll()` to retrieve all corresponding values.

```javascript
const skills = formData.getAll("skills");

console.log(skills);
```

# 🗁 FormData and Fetch API

The Fetch API can submit form data to a server without a full-page navigation.

```html
<form id="registration-form">
  <label for="username">Username:</label>
  <input
    type="text"
    id="username"
    name="username"
    required
  >

  <label for="email">Email:</label>
  <input
    type="email"
    id="email"
    name="email"
    required
  >

  <button type="submit">Register</button>
</form>

<p id="status" role="status"></p>

<script>
  const form = document.querySelector("#registration-form");
  const status = document.querySelector("#status");

  form.addEventListener("submit", async (event) => {
    event.preventDefault();

    const formData = new FormData(form);

    try {
      const response = await fetch("/api/register", {
        method: "POST",
        body: formData
      });

      if (!response.ok) {
        throw new Error("Registration failed");
      }

      const result = await response.json();

      status.textContent = result.message;
      form.reset();
    } catch (error) {
      status.textContent = error.message;
    }
  });
</script>
```

When sending `FormData` with Fetch, do not manually set the `Content-Type` header to `multipart/form-data`. The browser must generate the multipart boundary automatically.

For JSON APIs, convert the form values into an appropriate JavaScript object and send JSON with the correct `Content-Type` header.

# 🗁 Custom Constraint Validation

JavaScript provides the Constraint Validation API for custom validation behavior.

```html
<form id="password-form">
  <label for="password">Password:</label>

  <input
    type="password"
    id="password"
    name="password"
    required
  >

  <label for="confirm-password">Confirm Password:</label>

  <input
    type="password"
    id="confirm-password"
    name="confirm_password"
    required
  >

  <button type="submit">Create Account</button>
</form>

<script>
  const form = document.querySelector("#password-form");
  const password = document.querySelector("#password");
  const confirmPassword = document.querySelector("#confirm-password");

  function validatePassword() {
    if (password.value !== confirmPassword.value) {
      confirmPassword.setCustomValidity("Passwords do not match.");
    } else {
      confirmPassword.setCustomValidity("");
    }
  }

  password.addEventListener("input", validatePassword);
  confirmPassword.addEventListener("input", validatePassword);

  form.addEventListener("submit", (event) => {
    validatePassword();

    if (!form.reportValidity()) {
      event.preventDefault();
    }
  });
</script>
```

Important Constraint Validation API methods and properties:

| API | Purpose |
|---|---|
| `checkValidity()` | Checks whether a control or form is valid |
| `reportValidity()` | Checks validity and displays browser feedback |
| `setCustomValidity()` | Sets a custom validation message |
| `validity` | Provides detailed validation state |
| `validationMessage` | Returns the current validation message |
| `willValidate` | Indicates whether the control participates in constraint validation |

# 🗁 File Upload Handling

A file input can be combined with JavaScript and FormData to upload files asynchronously.

```html
<form id="upload-form">
  <label for="document">Select Document:</label>

  <input
    type="file"
    id="document"
    name="document"
    accept=".pdf,.doc,.docx"
    required
  >

  <button type="submit">Upload</button>
</form>

<script>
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
        throw new Error("Upload failed");
      }

      const result = await response.json();

      console.log(result);
    } catch (error) {
      console.error(error);
    }
  });
</script>
```

For production file uploads, the server should verify file size, actual file type, authorization, storage location, and other security requirements.

# 🗁 Form Accessibility

Accessible forms help users understand, navigate, and complete input controls.

Important practices:

* Associate every form control with a meaningful label.
* Use `<fieldset>` and `<legend>` for related control groups.
* Provide clear instructions for required fields.
* Explain validation errors using text.
* Ensure controls can be operated using a keyboard.
* Maintain visible focus indicators.
* Use appropriate input types and autocomplete tokens.
* Associate additional instructions with controls using `aria-describedby`.
* Use semantic buttons and form elements.
* Do not rely on placeholder text as the only label.
* Preserve logical focus order.

Example:

```html
<form>
  <label for="email">Email Address:</label>

  <input
    type="email"
    id="email"
    name="email"
    aria-describedby="email-help"
    required
  >

  <small id="email-help">
    Enter a valid email address.
  </small>

  <button type="submit">Continue</button>
</form>
```

For validation errors, associate the error message with the relevant field and update `aria-invalid` when appropriate.

```html
<label for="username">Username:</label>

<input
  type="text"
  id="username"
  name="username"
  aria-invalid="true"
  aria-describedby="username-error"
>

<p id="username-error">
  Username must contain at least three characters.
</p>
```

# 🗁 Form Security Considerations

HTML form validation improves usability, but it does not replace server-side validation or security controls.

Important considerations:

* Validate all submitted values on the server.
* Treat all client-provided data as untrusted.
* Use HTTPS for form submissions.
* Apply appropriate authorization checks.
* Protect state-changing requests against cross-site request forgery where applicable.
* Use secure password hashing on the server.
* Avoid placing sensitive information in GET query strings.
* Validate uploaded files independently of the `accept` attribute.
* Apply file size and content restrictions.
* Encode untrusted output to prevent cross-site scripting.
* Avoid trusting hidden input values for security decisions.
* Use appropriate rate limiting for sensitive endpoints.

Client-side validation can be bypassed by modifying the browser, disabling JavaScript, or sending requests directly to the server. Server-side validation remains essential.

# 🗁 Complete Registration Form Example

This example combines multiple HTML form controls, semantic grouping, validation, and accessible instructions.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <title>Registration Form</title>

  <style>
    body {
      font-family: Arial, sans-serif;
      background: #f5f6fa;
      padding: 24px;
    }

    .registration-form {
      max-width: 550px;
      margin: auto;
      padding: 24px;
      background: white;
      border-radius: 8px;
    }

    fieldset {
      margin-bottom: 20px;
      padding: 16px;
      border: 1px solid #ddd;
      border-radius: 6px;
    }

    legend {
      font-weight: bold;
      padding: 0 8px;
    }

    .field {
      display: grid;
      gap: 6px;
      margin-bottom: 14px;
    }

    input,
    select,
    textarea {
      width: 100%;
      box-sizing: border-box;
      padding: 10px;
      border: 1px solid #ccc;
      border-radius: 4px;
      font: inherit;
    }

    input[type="radio"],
    input[type="checkbox"] {
      width: auto;
    }

    .choice {
      display: flex;
      align-items: center;
      gap: 8px;
      margin: 8px 0;
    }

    button {
      padding: 12px 20px;
      border: none;
      border-radius: 4px;
      background: #2457c5;
      color: white;
      cursor: pointer;
      font: inherit;
    }

    button:hover {
      background: #19449f;
    }
  </style>
</head>

<body>
  <form
    class="registration-form"
    action="/register"
    method="post"
  >
    <h1>Create Account</h1>

    <fieldset>
      <legend>Personal Information</legend>

      <div class="field">
        <label for="fullname">Full Name</label>

        <input
          type="text"
          id="fullname"
          name="fullname"
          autocomplete="name"
          required
        >
      </div>

      <div class="field">
        <label for="email">Email Address</label>

        <input
          type="email"
          id="email"
          name="email"
          autocomplete="email"
          required
        >
      </div>

      <div class="field">
        <label for="phone">Phone Number</label>

        <input
          type="tel"
          id="phone"
          name="phone"
          autocomplete="tel"
        >
      </div>

      <div class="field">
        <label for="birthdate">Date of Birth</label>

        <input
          type="date"
          id="birthdate"
          name="birthdate"
        >
      </div>
    </fieldset>

    <fieldset>
      <legend>Account Information</legend>

      <div class="field">
        <label for="username">Username</label>

        <input
          type="text"
          id="username"
          name="username"
          minlength="3"
          maxlength="20"
          required
        >
      </div>

      <div class="field">
        <label for="password">Password</label>

        <input
          type="password"
          id="password"
          name="password"
          autocomplete="new-password"
          minlength="8"
          required
        >
      </div>

      <div class="field">
        <label for="department">Department</label>

        <select
          id="department"
          name="department"
          required
        >
          <option value="">Select Department</option>
          <option value="engineering">Engineering</option>
          <option value="design">Design</option>
          <option value="marketing">Marketing</option>
        </select>
      </div>
    </fieldset>

    <fieldset>
      <legend>Preferences</legend>

      <p>Preferred Contact Method</p>

      <label class="choice">
        <input
          type="radio"
          name="contact_method"
          value="email"
          required
        >
        Email
      </label>

      <label class="choice">
        <input
          type="radio"
          name="contact_method"
          value="phone"
        >
        Phone
      </label>

      <label class="choice">
        <input
          type="checkbox"
          name="newsletter"
          value="yes"
        >
        Subscribe to Newsletter
      </label>
    </fieldset>

    <div class="field">
      <label for="bio">Short Biography</label>

      <textarea
        id="bio"
        name="bio"
        rows="4"
        maxlength="500"
      ></textarea>
    </div>

    <button type="submit">Create Account</button>
    <button type="reset">Clear Form</button>
  </form>
</body>
</html>
```

The form's `action` points to a server endpoint that must be implemented separately. The HTML defines the interface and submission structure; the server handles registration, validation, persistence, and account creation.

# 🗁 Common Form Mistakes

* Forgetting the `name` attribute on form controls.
* Using placeholders instead of proper labels.
* Using GET for sensitive information.
* Using POST without HTTPS for sensitive submissions.
* Forgetting `enctype="multipart/form-data"` for file uploads.
* Assuming client-side validation is sufficient.
* Using the same `id` for multiple controls.
* Forgetting to group related radio buttons with the same `name`.
* Using a submit button when a normal button is intended.
* Forgetting that disabled controls are excluded from form submission.
* Treating hidden input values as trustworthy.
* Failing to provide useful validation instructions.
* Using inaccessible custom controls when native HTML controls are sufficient.

# 🗁 Best Practices

* Use semantic HTML form elements.
* Associate every input with a meaningful label.
* Choose the correct input type for each data field.
* Use `name` attributes consistently.
* Use GET for retrieval operations and POST for submissions that create or modify resources.
* Apply native validation attributes where appropriate.
* Implement server-side validation for every submitted value.
* Use `<fieldset>` and `<legend>` to organize related controls.
* Provide helpful error messages and instructions.
* Keep keyboard navigation and focus indicators accessible.
* Use `autocomplete` tokens to improve form usability.
* Use `multipart/form-data` for file uploads.
* Explicitly specify button types.
* Avoid collecting unnecessary personal information.
* Test forms across browsers, devices, and assistive technologies.

# 🗁 Quick Reference

| Requirement | HTML |
|---|---|
| Create a form | `<form>` |
| Set submission URL | `action` |
| Choose submission method | `method="get"` or `method="post"` |
| Create text input | `<input type="text">` |
| Create password input | `<input type="password">` |
| Create email input | `<input type="email">` |
| Create search input | `<input type="search">` |
| Create telephone input | `<input type="tel">` |
| Create URL input | `<input type="url">` |
| Create number input | `<input type="number">` |
| Create range slider | `<input type="range">` |
| Create date input | `<input type="date">` |
| Create time input | `<input type="time">` |
| Create checkbox | `<input type="checkbox">` |
| Create radio button | `<input type="radio">` |
| Create file input | `<input type="file">` |
| Create hidden input | `<input type="hidden">` |
| Create color picker | `<input type="color">` |
| Create multiline input | `<textarea>` |
| Create dropdown | `<select>` |
| Create dropdown option | `<option>` |
| Group dropdown options | `<optgroup>` |
| Provide suggestions | `<datalist>` |
| Create a label | `<label>` |
| Group controls | `<fieldset>` |
| Add group caption | `<legend>` |
| Create a button | `<button>` |
| Require a value | `required` |
| Set text length | `minlength`, `maxlength` |
| Set numeric boundaries | `min`, `max` |
| Set allowed increments | `step` |
| Validate with a pattern | `pattern` |
| Disable a control | `disabled` |
| Prevent editing | `readonly` |
| Enable autocomplete | `autocomplete` |
| Upload files | `enctype="multipart/form-data"` |
| Handle submission in JavaScript | `submit` event |
| Access submitted values | `FormData` |
| Send asynchronous requests | `fetch()` |
| Add custom validation | `setCustomValidity()` |

# 🗁 Official Documentation

* [MDN: Your First Form](https://developer.mozilla.org/en-US/docs/Learn_web_development/Extensions/Forms/Your_first_form)
* [MDN: HTML Forms Guide](https://developer.mozilla.org/en-US/docs/Learn_web_development/Extensions/Forms)
* [MDN: `<form>` Element](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/form)
* [MDN: `<input>` Element](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/input)
* [MDN: `<label>` Element](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/label)
* [MDN: `<textarea>` Element](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/textarea)
* [MDN: `<select>` Element](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/select)
* [MDN: `<button>` Element](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/button)
* [MDN: Form Validation](https://developer.mozilla.org/en-US/docs/Learn_web_development/Extensions/Forms/Form_validation)
* [MDN: FormData API](https://developer.mozilla.org/en-US/docs/Web/API/FormData)
* [MDN: Constraint Validation API](https://developer.mozilla.org/en-US/docs/Web/API/Constraint_validation)
* [W3C WAI: Forms Tutorial](https://www.w3.org/WAI/tutorials/forms/)

# Uncontrolled Forms

An uncontrolled form is a form where the browser's DOM manages the current values of its input elements rather than React state.

React does not need to track every keystroke. Instead, the application reads input values when necessary, commonly through:

* `useRef`.
* The `FormData` API.
* Native form submission.
* DOM element properties.

In an uncontrolled form, the DOM is the source of truth for the current input values.

```text
User enters information
          ↓
Browser updates input value
          ↓
DOM maintains current value
          ↓
User submits the form
          ↓
React handles submission
          ↓
Application reads form values
          ↓
Data is processed or submitted
```

Uncontrolled forms are useful when:

* A form is relatively simple.
* Input values are only needed during submission.
* Native HTML form behavior is sufficient.
* You want to reduce React state management.
* You are integrating with existing HTML forms.
* You are working with file inputs.

# 🗁 Understanding Uncontrolled Inputs

An uncontrolled input does not receive its current value through React state.

Instead, it uses `defaultValue` to define its initial value.

```tsx
function UsernameForm() {
  return (
    <div>
      <label htmlFor="username">Username</label>

      <input
        id="username"
        name="username"
        type="text"
        defaultValue="guest"
      />
    </div>
  );
}

export default UsernameForm;
```

Explanation:

* `defaultValue="guest"` sets the initial value.
* The browser manages subsequent changes.
* React does not need to update state for each keystroke.
* The current value can be read from the DOM when required.

If the user changes the input to `iqbal`, the browser maintains that value independently of React state.

# 🗁 Controlled vs Uncontrolled Forms

Both approaches are valid in React, but they have different data-management models.

| Feature | Controlled | Uncontrolled |
| --- | --- | --- |
| Source of truth | React state | DOM |
| Initial value | `value` | `defaultValue` |
| Change handling | Usually `onChange` | Optional |
| Reading values | State | Ref or FormData |
| Real-time updates | Directly available | Requires reading the DOM |
| Validation | Easy to coordinate with state | Native validation or explicit reads |
| State management | More involved | Usually simpler |
| File inputs | Read selected files through DOM | Naturally supported |
| Best suited for | Interactive forms | Simple submission-oriented forms |

A controlled form is generally preferable when the interface must respond to every field change.

An uncontrolled form is often simpler when the application only needs the final submitted values.

# 🗁 Using defaultValue

`defaultValue` defines the initial value of an uncontrolled input.

```tsx
function ProfileForm() {
  return (
    <form>
      <label htmlFor="name">Name</label>

      <input
        id="name"
        name="name"
        type="text"
        defaultValue="Muhammad"
      />

      <label htmlFor="email">Email</label>

      <input
        id="email"
        name="email"
        type="email"
        defaultValue="user@example.com"
      />

      <button type="submit">Save</button>
    </form>
  );
}
```

Important distinction:

* `value` specifies the current value controlled by React.
* `defaultValue` specifies the initial value for an uncontrolled input.

Changing the `defaultValue` prop after the input has mounted does not continuously synchronize the DOM value with React.

If an uncontrolled form needs to be reset to a new initial state, consider using the form's reset behavior or remounting the form with a different React `key`.

# 🗁 Using defaultChecked

Checkboxes and radio buttons use `defaultChecked` to define their initial selection.

### 🖆 Uncontrolled Checkbox

```tsx
function NewsletterForm() {
  return (
    <label>
      <input
        type="checkbox"
        name="newsletter"
        value="yes"
        defaultChecked
      />

      Subscribe to newsletter
    </label>
  );
}
```

The browser manages whether the checkbox is selected after initialization.

### 🖆 Uncontrolled Radio Buttons

```tsx
function PlanForm() {
  return (
    <fieldset>
      <legend>Select a plan</legend>

      <label>
        <input
          type="radio"
          name="plan"
          value="basic"
          defaultChecked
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
  );
}
```

Only the selected radio button contributes its value during standard form submission.

# 🗁 Reading Values with useRef

React's `useRef` hook provides a way to access DOM elements directly.

It is commonly used to read uncontrolled input values.

```tsx
import { useRef } from "react";

function UsernameForm() {
  const usernameRef = useRef<HTMLInputElement>(null);

  function handleSubmit() {
    const username = usernameRef.current?.value;

    console.log(username);
  }

  return (
    <div>
      <label htmlFor="username">Username</label>

      <input
        id="username"
        name="username"
        type="text"
        ref={usernameRef}
      />

      <button type="button" onClick={handleSubmit}>
        Read Username
      </button>
    </div>
  );
}

export default UsernameForm;
```

Explanation:

* `useRef<HTMLInputElement>(null)` creates a reference for an input element.
* `ref={usernameRef}` connects the reference to the DOM element.
* `usernameRef.current` provides access to the input.
* `.value` returns the current input value.

Unlike React state, updating a ref does not trigger a component re-render.

This makes refs suitable for accessing DOM values without making them part of the rendering state.

# 🗁 Reading Multiple Inputs with useRef

For a small form, separate refs can be used for individual inputs.

```tsx
import { useRef } from "react";
import type { FormEvent } from "react";

function RegistrationForm() {
  const nameRef = useRef<HTMLInputElement>(null);
  const emailRef = useRef<HTMLInputElement>(null);
  const passwordRef = useRef<HTMLInputElement>(null);

  function handleSubmit(event: FormEvent<HTMLFormElement>) {
    event.preventDefault();

    const data = {
      name: nameRef.current?.value ?? "",
      email: emailRef.current?.value ?? "",
      password: passwordRef.current?.value ?? ""
    };

    console.log(data);
  }

  return (
    <form onSubmit={handleSubmit}>
      <label htmlFor="name">Name</label>
      <input
        id="name"
        name="name"
        ref={nameRef}
        required
      />

      <label htmlFor="email">Email</label>
      <input
        id="email"
        name="email"
        type="email"
        ref={emailRef}
        required
      />

      <label htmlFor="password">Password</label>
      <input
        id="password"
        name="password"
        type="password"
        ref={passwordRef}
        required
      />

      <button type="submit">Register</button>
    </form>
  );
}
```

This approach is straightforward for a small number of fields.

However, managing many refs individually becomes repetitive.

For larger forms, the `FormData` API is often more convenient.

# 🗁 Reading Values with FormData

The browser's `FormData` API provides an efficient way to collect values from an entire form.

React can use it directly inside a submit handler.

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

      <button type="submit">Send</button>
    </form>
  );
}

export default ContactForm;
```

The important line is:

```tsx
const formData = new FormData(event.currentTarget);
```

`event.currentTarget` refers to the form element whose submit handler is executing.

FormData collects successful form controls, including applicable text fields, selected options, checked controls, and selected files.

### 🖆 Why FormData Is Useful

Without FormData, you might need several refs:

```tsx
const name = nameRef.current?.value;
const email = emailRef.current?.value;
const message = messageRef.current?.value;
```

With FormData:

```tsx
const formData = new FormData(form);

const name = formData.get("name");
const email = formData.get("email");
const message = formData.get("message");
```

This becomes increasingly convenient as forms grow.

# 🗁 FormData Methods

FormData provides methods for accessing and manipulating submitted values.

### 🖆 `get()`

Returns the first value associated with a key.

```javascript
const name = formData.get("name");
```

### 🖆 `getAll()`

Returns every value associated with a key.

```javascript
const skills = formData.getAll("skills");
```

This is useful for multiple checkboxes and multiple-select controls.

### 🖆 `has()`

Checks whether a key exists.

```javascript
if (formData.has("email")) {
  console.log("Email field exists");
}
```

### 🖆 `set()`

Sets a value for a key, replacing existing values associated with that key.

```javascript
formData.set("name", "Muhammad");
```

### 🖆 `append()`

Adds another value for a key without replacing existing values.

```javascript
formData.append("skills", "react");
formData.append("skills", "typescript");
```

### 🖆 `delete()`

Removes all values associated with a key.

```javascript
formData.delete("password");
```

### 🖆 `entries()`

Returns an iterator containing key-value pairs.

```javascript
for (const [key, value] of formData.entries()) {
  console.log(key, value);
}
```

### 🖆 `keys()`

Returns an iterator of field names.

```javascript
for (const key of formData.keys()) {
  console.log(key);
}
```

### 🖆 `values()`

Returns an iterator of field values.

```javascript
for (const value of formData.values()) {
  console.log(value);
}
```

### 🖆 Converting FormData into an Object

```javascript
const data = Object.fromEntries(formData.entries());
```

For repeated keys, `Object.fromEntries()` keeps only the last value for that key.

Use `getAll()` when multiple values must be preserved.

# 🗁 Handling Checkboxes in Uncontrolled Forms

Checkboxes are naturally compatible with uncontrolled forms.

The browser maintains their checked state.

```tsx
import type { FormEvent } from "react";

function PreferencesForm() {
  function handleSubmit(event: FormEvent<HTMLFormElement>) {
    event.preventDefault();

    const formData = new FormData(event.currentTarget);

    const newsletter = formData.get("newsletter");
    const notifications = formData.get("notifications");

    console.log({
      newsletter,
      notifications
    });
  }

  return (
    <form onSubmit={handleSubmit}>
      <label>
        <input
          type="checkbox"
          name="newsletter"
          value="yes"
        />
        Subscribe to newsletter
      </label>

      <label>
        <input
          type="checkbox"
          name="notifications"
          value="yes"
        />
        Enable notifications
      </label>

      <button type="submit">Save Preferences</button>
    </form>
  );
}
```

A checked checkbox contributes its configured value.

An unchecked checkbox is omitted entirely.

If an unchecked checkbox is omitted, `formData.get()` returns `null`.

For independent checkbox groups, use `getAll()` when multiple controls share the same name.

```tsx
function SkillsForm() {
  function handleSubmit(event: React.FormEvent<HTMLFormElement>) {
    event.preventDefault();

    const formData = new FormData(event.currentTarget);

    const skills = formData.getAll("skills");

    console.log(skills);
  }

  return (
    <form onSubmit={handleSubmit}>
      <label>
        <input type="checkbox" name="skills" value="html" />
        HTML
      </label>

      <label>
        <input type="checkbox" name="skills" value="css" />
        CSS
      </label>

      <label>
        <input type="checkbox" name="skills" value="react" />
        React
      </label>

      <button type="submit">Submit</button>
    </form>
  );
}
```

# 🗁 Handling Select Elements

Uncontrolled select elements can use `defaultValue`.

```tsx
function CountryForm() {
  return (
    <form>
      <label htmlFor="country">Country</label>

      <select
        id="country"
        name="country"
        defaultValue="bd"
      >
        <option value="bd">Bangladesh</option>
        <option value="us">United States</option>
        <option value="uk">United Kingdom</option>
      </select>
    </form>
  );
}
```

For a multiple-select control, use an array as the initial value.

```tsx
function TechnologyForm() {
  return (
    <form>
      <label htmlFor="technologies">Technologies</label>

      <select
        id="technologies"
        name="technologies"
        multiple
        defaultValue={["react", "typescript"]}
      >
        <option value="react">React</option>
        <option value="typescript">TypeScript</option>
        <option value="vue">Vue</option>
      </select>
    </form>
  );
}
```

The selected values can be collected using FormData.

```javascript
const technologies = formData.getAll("technologies");
```

# 🗁 Handling Textarea

An uncontrolled textarea uses `defaultValue` for its initial content.

```tsx
function MessageForm() {
  return (
    <form>
      <label htmlFor="message">Message</label>

      <textarea
        id="message"
        name="message"
        defaultValue="Hello!"
        rows={5}
      />
    </form>
  );
}
```

The browser maintains changes after the initial render.

The current value can be read using a ref or FormData.

# 🗁 Handling File Inputs

File inputs are a natural fit for uncontrolled forms.

The browser manages file selection, while React can read the selected files through the DOM.

```tsx
import type { FormEvent } from "react";

function FileUploadForm() {
  function handleSubmit(event: FormEvent<HTMLFormElement>) {
    event.preventDefault();

    const formData = new FormData(event.currentTarget);

    const file = formData.get("document");

    if (file instanceof File && file.size > 0) {
      console.log(file.name);
      console.log(file.size);
      console.log(file.type);
    }
  }

  return (
    <form onSubmit={handleSubmit}>
      <label htmlFor="document">Choose Document</label>

      <input
        id="document"
        name="document"
        type="file"
        accept=".pdf,.doc,.docx"
        required
      />

      <button type="submit">Upload</button>
    </form>
  );
}
```

Important points:

* File inputs should not be controlled with an arbitrary `value`.
* `FormData` can collect selected files.
* A selected file is represented by a `File` object.
* The `accept` attribute is a selection hint, not a security guarantee.
* The server must validate uploaded files.

### 🖆 Multiple File Uploads

```tsx
function MultipleFileUpload() {
  function handleSubmit(event: React.FormEvent<HTMLFormElement>) {
    event.preventDefault();

    const formData = new FormData(event.currentTarget);

    const files = formData.getAll("documents");

    console.log(files);
  }

  return (
    <form onSubmit={handleSubmit}>
      <input
        type="file"
        name="documents"
        multiple
      />

      <button type="submit">Upload Files</button>
    </form>
  );
}
```

# 🗁 Submitting Uncontrolled Forms with Fetch

Uncontrolled forms can submit data to APIs without copying every input value into React state.

```tsx
import type { FormEvent } from "react";

function ContactForm() {
  async function handleSubmit(event: FormEvent<HTMLFormElement>) {
    event.preventDefault();

    const form = event.currentTarget;
    const formData = new FormData(form);

    try {
      const response = await fetch("/api/contact", {
        method: "POST",
        body: formData
      });

      if (!response.ok) {
        throw new Error("Failed to submit contact form.");
      }

      const result = await response.json();

      console.log(result);

      form.reset();
    } catch (error) {
      console.error(error);
    }
  }

  return (
    <form onSubmit={handleSubmit}>
      <label htmlFor="name">Name</label>
      <input
        id="name"
        name="name"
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

      <button type="submit">Send</button>
    </form>
  );
}
```

The browser automatically creates the appropriate multipart request when FormData is sent through Fetch.

Do not manually set the `Content-Type` header for this request because the browser must include the correct multipart boundary.

If you want to send JSON instead, convert the values into an appropriate object and serialize it explicitly.

```tsx
const formData = new FormData(form);

const data = {
  name: formData.get("name"),
  email: formData.get("email"),
  message: formData.get("message")
};

const response = await fetch("/api/contact", {
  method: "POST",
  headers: {
    "Content-Type": "application/json"
  },
  body: JSON.stringify(data)
});
```

# 🗁 Native HTML Validation with Uncontrolled Forms

Uncontrolled forms work naturally with native HTML validation.

```tsx
function RegistrationForm() {
  return (
    <form action="/register" method="post">
      <label htmlFor="username">Username</label>

      <input
        id="username"
        name="username"
        minLength={3}
        maxLength={20}
        required
      />

      <label htmlFor="email">Email</label>

      <input
        id="email"
        name="email"
        type="email"
        required
      />

      <button type="submit">Register</button>
    </form>
  );
}
```

The browser automatically checks the specified constraints during normal form submission.

JavaScript can also inspect validity through a ref.

```tsx
import { useRef } from "react";

function ValidationForm() {
  const formRef = useRef<HTMLFormElement>(null);

  function validateForm() {
    const isValid = formRef.current?.reportValidity();

    console.log(isValid);
  }

  return (
    <div>
      <form ref={formRef}>
        <input
          type="email"
          name="email"
          required
        />
      </form>

      <button type="button" onClick={validateForm}>
        Validate
      </button>
    </div>
  );
}
```

Useful browser methods include:

* `checkValidity()`: Checks whether constraints are satisfied.
* `reportValidity()`: Checks validity and requests browser feedback.
* `setCustomValidity()`: Defines a custom validation message on a control.

Native validation is particularly convenient when the form does not require complex application-level validation.

# 🗁 Resetting Uncontrolled Forms

Uncontrolled forms can be reset using the native form reset method.

```tsx
import { useRef } from "react";

function ProfileForm() {
  const formRef = useRef<HTMLFormElement>(null);

  function handleReset() {
    formRef.current?.reset();
  }

  return (
    <form ref={formRef}>
      <label htmlFor="name">Name</label>

      <input
        id="name"
        name="name"
        defaultValue="Muhammad"
      />

      <label htmlFor="email">Email</label>

      <input
        id="email"
        name="email"
        type="email"
        defaultValue="user@example.com"
      />

      <button type="reset">Reset</button>

      <button type="button" onClick={handleReset}>
        Reset Programmatically
      </button>
    </form>
  );
}
```

Calling `form.reset()` restores controls to their default values.

It does not reset arbitrary React state, validation messages stored in React, or unrelated application data.

# 🗁 Handling Uncontrolled Form Submission State

Uncontrolled input values do not require React state, but application-level submission status can still be managed with React state.

For example:

```tsx
import { useState } from "react";
import type { FormEvent } from "react";

function FeedbackForm() {
  const [loading, setLoading] = useState(false);
  const [message, setMessage] = useState("");

  async function handleSubmit(event: FormEvent<HTMLFormElement>) {
    event.preventDefault();

    const form = event.currentTarget;
    const formData = new FormData(form);

    setLoading(true);
    setMessage("");

    try {
      const response = await fetch("/api/feedback", {
        method: "POST",
        body: formData
      });

      if (!response.ok) {
        throw new Error("Unable to submit feedback.");
      }

      setMessage("Feedback submitted successfully.");
      form.reset();
    } catch {
      setMessage("Something went wrong. Please try again.");
    } finally {
      setLoading(false);
    }
  }

  return (
    <form onSubmit={handleSubmit}>
      <label htmlFor="feedback">Your Feedback</label>

      <textarea
        id="feedback"
        name="feedback"
        required
      />

      <button type="submit" disabled={loading}>
        {loading ? "Submitting..." : "Submit Feedback"}
      </button>

      {message && <p role="status">{message}</p>}
    </form>
  );
}
```

This illustrates an important distinction:

* Input values are maintained by the DOM.
* Loading and status messages are maintained by React state.

An uncontrolled form does not mean that the entire component must avoid React state.

# 🗁 Uncontrolled Forms with React 19 Actions

React 19 supports function-based form actions.

A function supplied to the form's `action` prop receives the submitted FormData.

```tsx
async function submitContactForm(formData: FormData) {
  const name = formData.get("name");
  const email = formData.get("email");
  const message = formData.get("message");

  console.log({
    name,
    email,
    message
  });
}

function ContactForm() {
  return (
    <form action={submitContactForm}>
      <label htmlFor="name">Name</label>
      <input id="name" name="name" required />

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

      <button type="submit">Send</button>
    </form>
  );
}
```

This approach avoids manually creating a submit handler and calling `preventDefault()`.

React handles the form action workflow.

In frameworks such as Next.js, form actions can also connect to Server Functions.

For action results and pending states, React provides:

* `useActionState`: Manages state associated with an action.
* `useFormStatus`: Exposes the status of a parent form submission.

`useFormStatus` is imported from `react-dom` and must be used inside a component rendered within the form it tracks.

These features are covered in the React and Next.js documentation sections.

# 🗁 Common Uncontrolled Form Mistakes

### 🖆 Using value Instead of defaultValue

Incorrect:

```tsx
function UsernameForm() {
  return <input name="username" value="guest" />;
}
```

This supplies a controlled value without an `onChange` handler.

Better:

```tsx
function UsernameForm() {
  return <input name="username" defaultValue="guest" />;
}
```

Use `value` when React state controls the input.

Use `defaultValue` when the DOM manages its current value.

### 🖆 Forgetting the Name Attribute

Incorrect:

```tsx
<input type="text" id="username" />
```

Better:

```tsx
<input
  type="text"
  id="username"
  name="username"
/>
```

FormData relies on the `name` attribute to identify submitted values.

### 🖆 Reading Values Before Submission

Uncontrolled forms do not automatically provide current input values through React state.

Use a ref or FormData when you need to read those values.

### 🖆 Using One Ref for Every Field

A single ref to a form element is often more useful than maintaining a separate ref for every input.

```tsx
const formRef = useRef<HTMLFormElement>(null);

function handleSubmit() {
  if (!formRef.current) return;

  const formData = new FormData(formRef.current);
}
```

### 🖆 Expecting React to Re-render on Input Changes

Changing an uncontrolled input's DOM value does not trigger a React re-render.

If the interface must update immediately based on the input value, consider a controlled input or explicitly manage the relevant state.

### 🖆 Trying to Control File Input Values

Do not attempt to assign an arbitrary file path to a file input.

Read selected files from `input.files` or FormData.

### 🖆 Confusing Form Reset with Application Reset

`form.reset()` restores DOM controls to their default values.

It does not reset separate React state, server data, or external application state.

### 🖆 Assuming FormData Includes Every Field

FormData only includes successful controls.

Remember:

* Unnamed controls are excluded.
* Disabled controls are excluded.
* Unchecked checkboxes are excluded.
* Unselected radio buttons are excluded.
* Repeated keys require `getAll()` when every value matters.

# 🗁 Uncontrolled Form Best Practices

* Use `defaultValue` for initial text input values.
* Use `defaultChecked` for initial checkbox and radio selection.
* Use `useRef` when direct access to a particular DOM element is required.
* Prefer FormData for collecting multiple form values.
* Give every submitted control a meaningful `name`.
* Use native HTML validation where appropriate.
* Keep submission status and application feedback in React state.
* Use native form reset behavior when it matches the required experience.
* Handle file inputs through the DOM or FormData.
* Avoid mixing controlled and uncontrolled value management.
* Use controlled forms when the interface depends on real-time field values.
* Preserve semantic HTML and accessible labels.
* Validate submitted values on the server.

# 🗁 Practical Exercises

### 🖆 Exercise: Build an Uncontrolled Login Form

Create a login form containing:

* Email.
* Password.
* Remember me checkbox.
* Submit button.

Requirements:

* Do not use React state for input values.
* Use `useRef` or FormData to read values.
* Handle submission with `onSubmit`.
* Display submitted values in the console.
* Use appropriate HTML validation.

### 🖆 Exercise: Build a Registration Form with FormData

Create a registration form containing:

* Full name.
* Email.
* Password.
* Country dropdown.
* Account type radio buttons.
* Skills checkboxes.

Requirements:

* Use uncontrolled inputs.
* Collect values with FormData.
* Use `get()` for individual values.
* Use `getAll()` for multiple selections.
* Convert the appropriate data into a JavaScript object.

### 🖆 Exercise: Build a File Upload Form

Create an upload form containing:

* Document title.
* File input.
* Description.
* Multiple file selection.

Requirements:

* Use uncontrolled inputs.
* Collect files with FormData.
* Display selected file names after submission.
* Use `multipart/form-data` when using native HTML submission.
* Validate uploaded content on the backend.

### 🖆 Exercise: Compare Controlled and Uncontrolled Forms

Build two versions of the same contact form.

Requirements:

* Version A uses React state.
* Version B uses FormData.
* Both collect the same information.
* Both perform validation.
* Both display loading and success messages.
* Compare implementation complexity and behavior.

### 🖆 Exercise: Build a Reusable Form Submission Utility

Create a reusable TypeScript function that accepts an HTML form element and returns its submitted data.

Requirements:

* Use FormData.
* Preserve repeated field values.
* Handle File objects.
* Avoid silently overwriting repeated keys.
* Define appropriate TypeScript types.

# 🗁 Key Takeaways

* Uncontrolled forms use the DOM as the source of truth for input values.
* `defaultValue` defines an input's initial value.
* `defaultChecked` defines an initial checkbox or radio selection.
* `useRef` provides direct access to DOM elements.
* FormData provides an efficient way to collect values from multiple controls.
* `get()` reads the first value associated with a key.
* `getAll()` reads all values associated with a key.
* File inputs naturally work with the uncontrolled approach.
* Native HTML validation can handle common form constraints.
* `form.reset()` restores controls to their initial values.
* React state can still manage loading, error, and success information.
* React 19 form actions can receive FormData directly.
* Uncontrolled forms are often simpler for straightforward submission workflows.
* Controlled forms are more suitable when the interface must respond to every input change.
* Both approaches can be used effectively in production React applications.

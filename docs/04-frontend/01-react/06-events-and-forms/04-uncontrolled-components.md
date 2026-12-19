# Uncontrolled Components

Uncontrolled components are form elements whose current values are managed by the DOM rather than directly by React state.

Instead of updating React state every time a user changes an input, the browser maintains the input's current value. React can access that value when needed, usually through a ref or the browser's native form APIs.

Uncontrolled components are useful for simple forms, file inputs, integrating with non-React libraries, and situations where continuous synchronization with React state is unnecessary.

# 🗁 What Are Uncontrolled Components?

An uncontrolled component allows the DOM to manage an input's current value.

React can provide an initial value using `defaultValue` or `defaultChecked`, but it does not control subsequent changes.

Example:

```jsx
function NameInput() {
  return (
    <input
      type="text"
      defaultValue="John"
    />
  );
}
```

Here:

* `defaultValue` provides the initial input value.
* The browser manages subsequent user changes.
* React does not maintain the current value in component state.

The data flow is:

```text
React provides initial value
          |
          v
DOM initializes input
          |
          v
User changes input
          |
          v
DOM maintains current value
          |
          v
React reads value when needed
```

This differs from controlled components, where React state continuously determines the displayed input value.

# 🗁 defaultValue vs value

React provides two important props for initializing or controlling input values.

| Prop | Purpose | Behavior |
| --- | --- | --- |
| `value` | Controls the current input value | Controlled component |
| `defaultValue` | Provides the initial input value | Uncontrolled component |

Uncontrolled example:

```jsx
function UsernameInput() {
  return (
    <input
      type="text"
      defaultValue="developer"
    />
  );
}
```

Controlled example:

```jsx
import { useState } from "react";

function UsernameInput() {
  const [username, setUsername] = useState("developer");

  return (
    <input
      type="text"
      value={username}
      onChange={(event) => setUsername(event.target.value)}
    />
  );
}
```

The important distinction is that changing the `defaultValue` prop after initialization does not control or synchronize the current DOM value.

# 🗁 Reading Input Values with useRef

The `useRef` Hook provides a way to access DOM elements directly.

It is commonly used with uncontrolled inputs.

```jsx
import { useRef } from "react";

function NameForm() {
  const nameRef = useRef(null);

  function handleSubmit(event) {
    event.preventDefault();

    const name = nameRef.current.value;

    console.log("Name:", name);
  }

  return (
    <form onSubmit={handleSubmit}>
      <input
        type="text"
        ref={nameRef}
        defaultValue="John"
      />

      <button type="submit">
        Submit
      </button>
    </form>
  );
}
```

Understanding the code:

* `useRef(null)` creates a ref object.
* `ref={nameRef}` connects the ref to the input element.
* `nameRef.current` references the DOM input.
* `nameRef.current.value` reads its current value.

Changing the input does not trigger a React state update.

# 🗁 Multiple Uncontrolled Inputs

A form can contain multiple uncontrolled inputs, each with its own ref.

```jsx
import { useRef } from "react";

function RegistrationForm() {
  const nameRef = useRef(null);
  const emailRef = useRef(null);
  const passwordRef = useRef(null);

  function handleSubmit(event) {
    event.preventDefault();

    const formData = {
      name: nameRef.current.value,
      email: emailRef.current.value,
      password: passwordRef.current.value,
    };

    console.log(formData);
  }

  return (
    <form onSubmit={handleSubmit}>
      <input
        ref={nameRef}
        type="text"
        placeholder="Name"
      />

      <input
        ref={emailRef}
        type="email"
        placeholder="Email"
      />

      <input
        ref={passwordRef}
        type="password"
        placeholder="Password"
      />

      <button type="submit">
        Register
      </button>
    </form>
  );
}
```

This approach is straightforward for a small number of fields.

However, creating many refs individually can become cumbersome in large forms.

For forms containing multiple fields, the native `FormData` API provides another useful approach.

# 🗁 Reading Form Values with FormData

The browser provides the `FormData` API for collecting form values.

It works with form controls that have a `name` attribute.

```jsx
function ContactForm() {
  function handleSubmit(event) {
    event.preventDefault();

    const formData = new FormData(event.currentTarget);

    const data = {
      name: formData.get("name"),
      email: formData.get("email"),
      message: formData.get("message"),
    };

    console.log(data);
  }

  return (
    <form onSubmit={handleSubmit}>
      <input
        name="name"
        type="text"
        placeholder="Name"
      />

      <input
        name="email"
        type="email"
        placeholder="Email"
      />

      <textarea
        name="message"
        placeholder="Message"
      />

      <button type="submit">
        Send Message
      </button>
    </form>
  );
}
```

The important operations are:

```jsx
const formData = new FormData(event.currentTarget);
```

Creates a `FormData` object from the form.

```jsx
formData.get("email");
```

Retrieves the value associated with the specified field name.

This approach avoids creating a separate ref for every input.

**Useful FormData methods:**

| Method | Description |
| --- | --- |
| `get(name)` | Returns the first value for a field |
| `getAll(name)` | Returns all values for a field |
| `has(name)` | Checks whether a field exists |
| `set(name, value)` | Sets or replaces a field value |
| `append(name, value)` | Adds another value |
| `delete(name)` | Removes a field |
| `entries()` | Returns field name and value pairs |
| `keys()` | Returns field names |
| `values()` | Returns field values |

# 🗁 Converting FormData into an Object

You can convert a `FormData` object into a plain JavaScript object.

```jsx
function handleSubmit(event) {
  event.preventDefault();

  const formData = new FormData(event.currentTarget);

  const data = Object.fromEntries(formData.entries());

  console.log(data);
}
```

For example, a form containing:

```text
name = John
email = john@example.com
role = developer
```

Produces:

```javascript
{
  name: "John",
  email: "john@example.com",
  role: "developer"
}
```

`Object.fromEntries()` keeps one value per property. If a form contains multiple values with the same name, use `formData.getAll()` or another suitable transformation.

# 🗁 Uncontrolled Textareas

A textarea can be uncontrolled by using `defaultValue`.

```jsx
function MessageForm() {
  function handleSubmit(event) {
    event.preventDefault();

    const formData = new FormData(event.currentTarget);

    console.log(formData.get("message"));
  }

  return (
    <form onSubmit={handleSubmit}>
      <textarea
        name="message"
        defaultValue="Hello, React!"
        rows={5}
      />

      <button type="submit">
        Submit
      </button>
    </form>
  );
}
```

The browser maintains the current textarea value after initialization.

React reads the value when the form is submitted.

# 🗁 Uncontrolled Select Elements

A select element can use `defaultValue` to initialize its selected option.

```jsx
function CountryForm() {
  function handleSubmit(event) {
    event.preventDefault();

    const formData = new FormData(event.currentTarget);

    console.log(formData.get("country"));
  }

  return (
    <form onSubmit={handleSubmit}>
      <select
        name="country"
        defaultValue="bd"
      >
        <option value="bd">Bangladesh</option>
        <option value="us">United States</option>
        <option value="uk">United Kingdom</option>
      </select>

      <button type="submit">
        Submit
      </button>
    </form>
  );
}
```

The browser manages the selected option after initialization.

# 🗁 Uncontrolled Checkboxes

Checkboxes can use `defaultChecked` to provide their initial selection state.

```jsx
function TermsForm() {
  function handleSubmit(event) {
    event.preventDefault();

    const formData = new FormData(event.currentTarget);

    console.log(formData.get("terms"));
  }

  return (
    <form onSubmit={handleSubmit}>
      <label>
        <input
          type="checkbox"
          name="terms"
          value="accepted"
          defaultChecked={false}
        />

        Accept terms and conditions
      </label>

      <button type="submit">
        Submit
      </button>
    </form>
  );
}
```

The checkbox's current selection is managed by the DOM.

When a checkbox is checked, its name and value are included in `FormData`. When unchecked, the field is omitted.

# 🗁 Uncontrolled Radio Buttons

Radio buttons can use `defaultChecked` to specify their initial selection.

```jsx
function PaymentForm() {
  function handleSubmit(event) {
    event.preventDefault();

    const formData = new FormData(event.currentTarget);

    console.log(formData.get("payment"));
  }

  return (
    <form onSubmit={handleSubmit}>
      <label>
        <input
          type="radio"
          name="payment"
          value="card"
          defaultChecked
        />
        Card
      </label>

      <label>
        <input
          type="radio"
          name="payment"
          value="cash"
        />
        Cash
      </label>

      <label>
        <input
          type="radio"
          name="payment"
          value="mobile-banking"
        />
        Mobile Banking
      </label>

      <button type="submit">
        Submit
      </button>
    </form>
  );
}
```

The browser maintains the selected option.

Radio buttons in the same group must share the same `name`.

# 🗁 Uncontrolled File Inputs

File inputs are a particularly important use case for uncontrolled components.

Browsers do not allow applications to programmatically assign arbitrary selected files to a file input.

Use a ref or form event to access the selected files.

```jsx
import { useRef } from "react";

function FileUpload() {
  const fileRef = useRef(null);

  function handleSubmit(event) {
    event.preventDefault();

    const file = fileRef.current.files?.[0];

    if (!file) {
      console.log("No file selected");
      return;
    }

    console.log("File name:", file.name);
    console.log("File size:", file.size);
    console.log("File type:", file.type);
  }

  return (
    <form onSubmit={handleSubmit}>
      <input
        ref={fileRef}
        type="file"
        accept="image/*"
      />

      <button type="submit">
        Upload
      </button>
    </form>
  );
}
```

The `files` property provides a `FileList` containing the selected files.

Useful `File` properties include:

| Property | Description |
| --- | --- |
| `name` | Original file name |
| `size` | File size in bytes |
| `type` | MIME type |
| `lastModified` | Last modification timestamp |

For multiple file selection:

```jsx
<input
  type="file"
  multiple
  accept="image/*"
/>
```

You can retrieve all selected files through:

```jsx
const files = fileRef.current.files;
```

# 🗁 Resetting Uncontrolled Forms

Uncontrolled forms can be reset using the browser's native form reset functionality.

```jsx
function ContactForm() {
  function handleSubmit(event) {
    event.preventDefault();

    const formData = new FormData(event.currentTarget);

    console.log(Object.fromEntries(formData.entries()));
  }

  return (
    <form onSubmit={handleSubmit}>
      <input
        name="name"
        defaultValue="John"
      />

      <input
        name="email"
        defaultValue="john@example.com"
      />

      <button type="submit">
        Submit
      </button>

      <button type="reset">
        Reset
      </button>
    </form>
  );
}
```

The reset button restores the form controls to their initial default values.

You can also reset the form programmatically:

```jsx
function handleReset(event) {
  event.currentTarget.form.reset();
}
```

When a button is inside a form, its `type` should be specified intentionally. Use `type="reset"` for native form reset behavior and `type="button"` for other actions.

# 🗁 Validation with Uncontrolled Components

Uncontrolled inputs can use built-in HTML validation.

```jsx
function RegistrationForm() {
  function handleSubmit(event) {
    event.preventDefault();

    const formData = new FormData(event.currentTarget);

    console.log(Object.fromEntries(formData.entries()));
  }

  return (
    <form onSubmit={handleSubmit}>
      <input
        name="username"
        required
        minLength={3}
        placeholder="Username"
      />

      <input
        name="email"
        type="email"
        required
        placeholder="Email"
      />

      <input
        name="password"
        type="password"
        minLength={8}
        required
        placeholder="Password"
      />

      <button type="submit">
        Register
      </button>
    </form>
  );
}
```

The browser validates the fields before allowing a normal form submission.

You can also access the Constraint Validation API through DOM references.

```jsx
function EmailForm() {
  const emailRef = useRef(null);

  function handleCheck() {
    const email = emailRef.current;

    if (email.checkValidity()) {
      console.log("Valid email");
    } else {
      console.log(email.validationMessage);
    }
  }

  return (
    <div>
      <input
        ref={emailRef}
        type="email"
        required
      />

      <button type="button" onClick={handleCheck}>
        Validate
      </button>
    </div>
  );
}
```

Useful validation methods include:

* `checkValidity()`
* `reportValidity()`
* `setCustomValidity()`

For complex validation, application-level validation or a suitable form library may still be necessary.

# 🗁 Dynamically Updating Initial Values

The `defaultValue` prop initializes an uncontrolled input. It does not continuously synchronize the input with changing React props.

Consider:

```jsx
function UsernameInput({ initialName }) {
  return (
    <input
      defaultValue={initialName}
    />
  );
}
```

If `initialName` changes after the input has mounted, the current input value does not automatically update.

When a completely new form instance is required, React's `key` prop can reset the component:

```jsx
function UserEditor({ user }) {
  return (
    <UsernameInput
      key={user.id}
      initialName={user.name}
    />
  );
}
```

When the user ID changes, React creates a new component instance and initializes the input again.

Use this technique when the intended behavior is to reset the entire input component for a different record.

# 🗁 Uncontrolled Components with React Refs

Refs are useful when React needs direct access to a DOM element.

Common use cases include:

* Reading input values.
* Focusing an input.
* Selecting text.
* Accessing selected files.
* Measuring DOM elements.
* Integrating third-party libraries.

Example of focusing an input:

```jsx
import { useRef } from "react";

function SearchForm() {
  const searchRef = useRef(null);

  function handleFocus() {
    searchRef.current.focus();
  }

  return (
    <div>
      <input
        ref={searchRef}
        type="search"
        placeholder="Search..."
      />

      <button onClick={handleFocus}>
        Focus Search
      </button>
    </div>
  );
}
```

Refs provide access to DOM elements without requiring a state update.

Changing a ref's `.current` value does not trigger a React render.

# 🗁 Integrating with Third-Party Libraries

Uncontrolled components can be useful when integrating React with libraries that directly manipulate DOM elements.

For example, a third-party date picker may manage its own internal input value.

```jsx
import { useEffect, useRef } from "react";

function DateInput() {
  const inputRef = useRef(null);

  useEffect(() => {
    const input = inputRef.current;

    function handleDateChange() {
      console.log("Selected:", input.value);
    }

    input.addEventListener("change", handleDateChange);

    return () => {
      input.removeEventListener("change", handleDateChange);
    };
  }, []);

  return (
    <input
      ref={inputRef}
      type="date"
      defaultValue="2026-01-01"
    />
  );
}
```

This example demonstrates native DOM event integration.

For a real third-party date picker, follow that library's lifecycle and cleanup requirements.

Avoid having React and an external library independently control the same DOM property without a clear ownership strategy.

# 🗁 Controlled vs Uncontrolled Components

Both approaches are useful, but they solve different problems.

| Feature | Controlled | Uncontrolled |
| --- | --- | --- |
| Value ownership | React state | DOM |
| Initialization | `value` | `defaultValue` |
| Checkbox initialization | `checked` | `defaultChecked` |
| Value access | State | Ref or FormData |
| Real-time synchronization | Direct | Requires event handling |
| Validation integration | Easy to coordinate with state | Uses DOM APIs or form libraries |
| Reset behavior | Update React state | Native form reset |
| File input | Selected files cannot be controlled normally | Natural fit |
| Best suited for | Dynamic and interactive forms | Simple forms and DOM integrations |

**Choose controlled components when:**

* The interface depends on current input values.
* Real-time validation is required.
* Fields depend on one another.
* Input values must synchronize with other application state.
* You need precise control over the form's displayed values.

**Choose uncontrolled components when:**

* You only need values during submission.
* Native browser form behavior is sufficient.
* You are handling file inputs.
* You are integrating with DOM-based libraries.
* You want to use native form APIs without maintaining every field in React state.

# 🗁 Common Uncontrolled Component Mistakes

| Mistake | Problem | Better approach |
| --- | --- | --- |
| Using `value` without state synchronization | Input becomes controlled or read-only | Use `defaultValue` for uncontrolled inputs |
| Expecting `defaultValue` to update continuously | Current DOM value remains independent | Use controlled state or remount intentionally |
| Forgetting to attach a ref | Cannot access the intended DOM element | Connect the ref using `ref` |
| Accessing `ref.current` before mounting | Ref may be `null` | Access it after mounting or in an event |
| Forgetting `name` attributes | FormData cannot identify unnamed controls | Add meaningful field names |
| Expecting unchecked checkboxes in FormData | Unchecked fields are omitted | Handle missing values explicitly |
| Trying to control file selections | Browser restricts programmatic assignment | Use file input events or refs |
| Mixing DOM and React ownership | Values can become inconsistent | Establish clear ownership for each field |

# 🗁 Best Practices

* Use `defaultValue` and `defaultChecked` to initialize uncontrolled inputs.
* Use refs when direct DOM access is necessary.
* Prefer `FormData` for collecting values from forms with many fields.
* Add meaningful `name` attributes to form controls.
* Handle missing checkbox and radio values appropriately.
* Use native form validation when it satisfies the requirements.
* Use native form reset behavior when appropriate.
* Treat file inputs as DOM-managed elements.
* Avoid reading refs during rendering.
* Keep DOM manipulation isolated when integrating third-party libraries.
* Do not mix controlled and uncontrolled ownership for the same input.

# 🗁 Practice Exercises

**Exercise: Contact Form**

Create an uncontrolled form containing:

* Name.
* Email.
* Subject.
* Message.

Use `FormData` to collect and display the submitted values.

**Exercise: File Upload**

Build a file selection component that:

* Supports multiple files.
* Displays file names.
* Displays file sizes.
* Displays MIME types.
* Allows the form to be reset.

**Exercise: Registration Form**

Create an uncontrolled registration form with:

* Username.
* Email.
* Password.
* Account type.
* Terms acceptance checkbox.

Use browser validation and `FormData` to process the submission.

**Exercise: Focus Management**

Build a search component that:

* Uses `useRef`.
* Focuses the search input when a button is clicked.
* Selects the existing input text.
* Clears the input when requested.

**Exercise: Controlled vs Uncontrolled Comparison**

Build two versions of the same contact form.

* First version: use React state.
* Second version: use refs and `FormData`.

Compare their implementation, value management, validation, and reset behavior.

# 🗁 Key Takeaways

* Uncontrolled components allow the DOM to manage current input values.
* `defaultValue` and `defaultChecked` provide initial values.
* `useRef` allows React to access DOM elements directly.
* `FormData` provides an efficient way to collect multiple form values.
* Uncontrolled text inputs, textareas, selects, checkboxes, and radio buttons are supported.
* File inputs are naturally handled as DOM-managed elements.
* Native browser validation and form reset behavior can simplify implementation.
* Changing `defaultValue` does not continuously synchronize an input.
* Controlled and uncontrolled components are both valid approaches.
* Choose the approach based on the application's interaction and state-management requirements.

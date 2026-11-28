# Controlled Components

Controlled components are React components whose form element values are controlled by React state.

Instead of allowing an input element to maintain its own independent value, React state becomes the single source of truth for that value.

Whenever a user interacts with the input, an event handler updates the state. React then renders the input using the updated state.

Controlled components are fundamental to building predictable forms, validation systems, search interfaces, filters, and interactive user interfaces.

# 🗁 What Are Controlled Components?

A controlled component is an input element whose value is explicitly managed through React state.

Example:

```jsx
import { useState } from "react";

function NameInput() {
  const [name, setName] = useState("");

  return (
    <input
      type="text"
      value={name}
      onChange={(event) => setName(event.target.value)}
    />
  );
}
```

In this example:

* `useState` stores the input value.
* `value={name}` connects React state to the input.
* `onChange` detects user input.
* `setName` updates the state.
* React renders the input with the updated value.

The data flow is:

```text
User types into input
        |
        v
onChange event executes
        |
        v
State updates
        |
        v
React renders component
        |
        v
Input displays updated value
```

React controls the input's displayed value throughout this process.

# 🗁 Single Source of Truth

One of the main advantages of controlled components is that React state becomes the authoritative source of the input value.

Consider:

```jsx
const [email, setEmail] = useState("");

<input
  type="email"
  value={email}
  onChange={(event) => setEmail(event.target.value)}
/>
```

The input does not independently determine its current value. It displays the value supplied by React.

This makes it easier to:

* Validate input.
* Transform input values.
* Display conditional UI.
* Reset forms.
* Submit form data.
* Synchronize related fields.
* Implement dynamic form behavior.

# 🗁 Controlled Text Inputs

Text inputs are among the most common controlled components.

```jsx
import { useState } from "react";

function UsernameInput() {
  const [username, setUsername] = useState("");

  function handleChange(event) {
    setUsername(event.target.value);
  }

  return (
    <div>
      <label htmlFor="username">
        Username
      </label>

      <input
        id="username"
        type="text"
        value={username}
        onChange={handleChange}
        placeholder="Enter username"
      />

      <p>Username: {username}</p>
    </div>
  );
}
```

The input and displayed text remain synchronized because both use the same state value.

For controlled text inputs, provide a string value rather than switching between `undefined` or `null` and a string.

# 🗁 Controlled Textareas

A React `textarea` can also be controlled using the `value` prop.

```jsx
import { useState } from "react";

function MessageForm() {
  const [message, setMessage] = useState("");

  return (
    <div>
      <textarea
        value={message}
        onChange={(event) => setMessage(event.target.value)}
        placeholder="Write your message..."
        rows={5}
      />

      <p>Characters: {message.length}</p>
    </div>
  );
}
```

Unlike traditional HTML, React controls the current textarea content through `value` rather than relying on children between the opening and closing tags.

# 🗁 Controlled Select Elements

Select elements can be controlled using the `value` prop.

```jsx
import { useState } from "react";

function CountrySelector() {
  const [country, setCountry] = useState("bd");

  return (
    <div>
      <label htmlFor="country">
        Select Country
      </label>

      <select
        id="country"
        value={country}
        onChange={(event) => setCountry(event.target.value)}
      >
        <option value="bd">Bangladesh</option>
        <option value="us">United States</option>
        <option value="uk">United Kingdom</option>
      </select>

      <p>Selected: {country}</p>
    </div>
  );
}
```

React controls the selected option using the select element's `value`.

For a controlled select, do not use `selected` on individual options. Set the value on the parent `select` element instead.

# 🗁 Controlled Checkboxes

Checkboxes use the `checked` prop rather than `value` to control their checked state.

```jsx
import { useState } from "react";

function TermsCheckbox() {
  const [accepted, setAccepted] = useState(false);

  return (
    <label>
      <input
        type="checkbox"
        checked={accepted}
        onChange={(event) => setAccepted(event.target.checked)}
      />

      I accept the terms and conditions
    </label>
  );
}
```

The important distinction is:

* `checked` represents whether the checkbox is selected.
* `event.target.checked` reads the new checked state.
* `value` represents the checkbox's associated form value.

For checkbox state, use `event.target.checked` rather than `event.target.value`.

# 🗁 Controlled Radio Buttons

Radio buttons allow users to select one option from a group.

```jsx
import { useState } from "react";

function PaymentMethod() {
  const [payment, setPayment] = useState("card");

  return (
    <div>
      <label>
        <input
          type="radio"
          name="payment"
          value="card"
          checked={payment === "card"}
          onChange={(event) => setPayment(event.target.value)}
        />

        Card
      </label>

      <label>
        <input
          type="radio"
          name="payment"
          value="cash"
          checked={payment === "cash"}
          onChange={(event) => setPayment(event.target.value)}
        />

        Cash
      </label>

      <label>
        <input
          type="radio"
          name="payment"
          value="mobile-banking"
          checked={payment === "mobile-banking"}
          onChange={(event) => setPayment(event.target.value)}
        />

        Mobile Banking
      </label>

      <p>Payment method: {payment}</p>
    </div>
  );
}
```

All radio buttons share one state variable.

The `checked` expression determines which option is selected.

# 🗁 Controlled Number Inputs

Number inputs can also be controlled using React state.

```jsx
import { useState } from "react";

function QuantityInput() {
  const [quantity, setQuantity] = useState("1");

  return (
    <div>
      <input
        type="number"
        min="1"
        value={quantity}
        onChange={(event) => setQuantity(event.target.value)}
      />

      <p>Quantity: {quantity}</p>
    </div>
  );
}
```

An important detail: `event.target.value` is a string, even when the input type is `number`.

If numerical calculations are required, convert the value explicitly:

```jsx
const numericQuantity = Number(quantity);
```

However, keeping the input's editing value as a string can be useful because users may temporarily enter an empty value while editing.

# 🗁 Controlled File Inputs

File inputs are different from ordinary text inputs.

Browsers restrict programmatic assignment of a file input's selected files for security reasons.

A file input should generally be treated as uncontrolled for its selected file value.

You can still handle file selection using an event handler:

```jsx
function FileUpload() {
  function handleChange(event) {
    const file = event.target.files?.[0];

    if (file) {
      console.log(file.name);
    }
  }

  return (
    <input
      type="file"
      onChange={handleChange}
    />
  );
}
```

You can store the selected `File` object in React state for displaying metadata or managing an upload workflow.

```jsx
import { useState } from "react";

function FileUpload() {
  const [file, setFile] = useState(null);

  function handleChange(event) {
    setFile(event.target.files?.[0] ?? null);
  }

  return (
    <div>
      <input
        type="file"
        onChange={handleChange}
      />

      {file && <p>Selected: {file.name}</p>}
    </div>
  );
}
```

The file input itself remains uncontrolled even though the selected `File` object is stored in React state.

# 🗁 Managing Multiple Controlled Inputs

A form often contains several input fields.

You can manage them using separate state variables:

```jsx
import { useState } from "react";

function RegistrationForm() {
  const [name, setName] = useState("");
  const [email, setEmail] = useState("");
  const [password, setPassword] = useState("");

  return (
    <form>
      <input
        value={name}
        onChange={(event) => setName(event.target.value)}
        placeholder="Name"
      />

      <input
        type="email"
        value={email}
        onChange={(event) => setEmail(event.target.value)}
        placeholder="Email"
      />

      <input
        type="password"
        value={password}
        onChange={(event) => setPassword(event.target.value)}
        placeholder="Password"
      />
    </form>
  );
}
```

This approach is simple and appropriate for smaller forms.

For larger forms, a single state object can be easier to maintain.

# 🗁 Managing Form State with an Object

Instead of maintaining separate state variables, group related form values into one object.

```jsx
import { useState } from "react";

function RegistrationForm() {
  const [formData, setFormData] = useState({
    name: "",
    email: "",
    password: "",
  });

  function handleChange(event) {
    const { name, value } = event.target;

    setFormData((previousData) => ({
      ...previousData,
      [name]: value,
    }));
  }

  return (
    <form>
      <input
        name="name"
        value={formData.name}
        onChange={handleChange}
        placeholder="Name"
      />

      <input
        name="email"
        type="email"
        value={formData.email}
        onChange={handleChange}
        placeholder="Email"
      />

      <input
        name="password"
        type="password"
        value={formData.password}
        onChange={handleChange}
        placeholder="Password"
      />

      <pre>{JSON.stringify(formData, null, 2)}</pre>
    </form>
  );
}
```

The handler uses the input's `name` attribute to identify which field should be updated.

The computed property:

```jsx
[name]: value
```

updates the corresponding property dynamically.

The spread operator:

```jsx
...previousData
```

preserves the other form values.

React state objects should be updated immutably rather than modified directly.

# 🗁 Handling Different Input Types with One Handler

A shared handler can manage text inputs, checkboxes, and other ordinary form controls.

```jsx
import { useState } from "react";

function SettingsForm() {
  const [formData, setFormData] = useState({
    username: "",
    email: "",
    notifications: false,
    role: "user",
  });

  function handleChange(event) {
    const { name, value, type, checked } = event.target;

    setFormData((previousData) => ({
      ...previousData,
      [name]: type === "checkbox" ? checked : value,
    }));
  }

  return (
    <form>
      <input
        name="username"
        value={formData.username}
        onChange={handleChange}
        placeholder="Username"
      />

      <input
        name="email"
        type="email"
        value={formData.email}
        onChange={handleChange}
        placeholder="Email"
      />

      <label>
        <input
          name="notifications"
          type="checkbox"
          checked={formData.notifications}
          onChange={handleChange}
        />

        Enable notifications
      </label>

      <select
        name="role"
        value={formData.role}
        onChange={handleChange}
      >
        <option value="user">User</option>
        <option value="admin">Admin</option>
      </select>

      <pre>{JSON.stringify(formData, null, 2)}</pre>
    </form>
  );
}
```

This pattern is useful when multiple fields follow a consistent naming convention.

For more complicated input types, use specialized handlers when that makes the code clearer.

# 🗁 Controlled Components and Validation

Controlled components make validation easier because the current input values are available in React state.

For example:

```jsx
import { useState } from "react";

function EmailForm() {
  const [email, setEmail] = useState("");

  const isValid = /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email);

  function handleChange(event) {
    setEmail(event.target.value);
  }

  return (
    <div>
      <input
        type="email"
        value={email}
        onChange={handleChange}
        placeholder="Enter email"
      />

      {email && !isValid && (
        <p role="alert">
          Please enter a valid email address.
        </p>
      )}

      {email && isValid && (
        <p>Email format looks valid.</p>
      )}
    </div>
  );
}
```

The validation result is derived from the current email value.

There is no need to maintain a separate state variable for `isValid` unless there is a specific reason to store it.

Controlled components support:

* Required-field validation.
* Email format validation.
* Password strength indicators.
* Character limits.
* Conditional fields.
* Cross-field validation.
* Real-time feedback.

For production applications, use suitable validation rules and libraries when the form becomes complex.

# 🗁 Controlled Components and Conditional Rendering

Input values can determine which elements appear in the interface.

```jsx
import { useState } from "react";

function AccountForm() {
  const [accountType, setAccountType] = useState("personal");

  return (
    <div>
      <label htmlFor="accountType">
        Account Type
      </label>

      <select
        id="accountType"
        value={accountType}
        onChange={(event) => setAccountType(event.target.value)}
      >
        <option value="personal">Personal</option>
        <option value="business">Business</option>
      </select>

      {accountType === "business" && (
        <input
          type="text"
          placeholder="Company Name"
        />
      )}
    </div>
  );
}
```

When the user selects Business, React renders the company name field.

This pattern is useful for dynamic forms and conditional application interfaces.

# 🗁 Resetting Controlled Inputs

A controlled input can be reset by updating its corresponding React state.

```jsx
import { useState } from "react";

function ContactForm() {
  const initialState = {
    name: "",
    email: "",
    message: "",
  };

  const [formData, setFormData] = useState(initialState);

  function handleChange(event) {
    const { name, value } = event.target;

    setFormData((previousData) => ({
      ...previousData,
      [name]: value,
    }));
  }

  function handleReset() {
    setFormData(initialState);
  }

  return (
    <form>
      <input
        name="name"
        value={formData.name}
        onChange={handleChange}
        placeholder="Name"
      />

      <input
        name="email"
        value={formData.email}
        onChange={handleChange}
        placeholder="Email"
      />

      <textarea
        name="message"
        value={formData.message}
        onChange={handleChange}
        placeholder="Message"
      />

      <button type="button" onClick={handleReset}>
        Reset
      </button>
    </form>
  );
}
```

Because React owns the input values, resetting the state automatically updates the displayed fields.

A native form reset can also be used, but controlled inputs must remain synchronized with React state.

# 🗁 Controlled Components and Form Submission

Controlled form values can be collected directly from state when the user submits the form.

```jsx
import { useState } from "react";

function LoginForm() {
  const [formData, setFormData] = useState({
    email: "",
    password: "",
  });

  function handleChange(event) {
    const { name, value } = event.target;

    setFormData((previousData) => ({
      ...previousData,
      [name]: value,
    }));
  }

  function handleSubmit(event) {
    event.preventDefault();

    console.log("Submitting:", formData);
  }

  return (
    <form onSubmit={handleSubmit}>
      <input
        name="email"
        type="email"
        value={formData.email}
        onChange={handleChange}
        required
      />

      <input
        name="password"
        type="password"
        value={formData.password}
        onChange={handleChange}
        required
      />

      <button type="submit">
        Login
      </button>
    </form>
  );
}
```

The `formData` object contains the current values of all controlled fields.

This makes it straightforward to validate and prepare data before submitting it to an API.

# 🗁 Controlled Components and Derived State

Not every value needs its own state variable.

When a value can be calculated from existing state, derive it during rendering.

```jsx
import { useState } from "react";

function CharacterCounter() {
  const [message, setMessage] = useState("");

  const remainingCharacters = 100 - message.length;

  return (
    <div>
      <textarea
        value={message}
        onChange={(event) => setMessage(event.target.value)}
        maxLength={100}
      />

      <p>
        Remaining characters: {remainingCharacters}
      </p>
    </div>
  );
}
```

Here, `remainingCharacters` is derived from `message`.

Maintaining both values independently would create unnecessary synchronization work.

# 🗁 Controlled vs Uncontrolled Components

Controlled and uncontrolled components are two approaches to managing form values.

| Feature | Controlled | Uncontrolled |
| --- | --- | --- |
| Value ownership | React state | DOM element |
| Main value prop | `value` or `checked` | `defaultValue` or `defaultChecked` |
| Change handling | Usually `onChange` | Not required for basic value storage |
| Reading current value | React state | DOM reference or form data |
| Real-time validation | Straightforward | Requires additional event handling |
| Conditional UI | Straightforward | Requires reading and coordinating DOM values |
| State synchronization | Managed by React | Managed by the browser |
| Typical use | Interactive forms | Simple forms and file inputs |

Example of a controlled input:

```jsx
<input
  value={name}
  onChange={(event) => setName(event.target.value)}
/>
```

Example of an uncontrolled input:

```jsx
<input
  defaultValue="John"
/>
```

In the uncontrolled example, the browser manages the current input value after initialization.

Both approaches are valid. Choose based on the requirements of the form.

# 🗁 Performance Considerations

Controlled components update React state as input values change.

This means React may render the component on each relevant input update.

For most forms, this behavior is entirely appropriate.

However, large forms can require additional performance considerations.

Useful techniques include:

* Keep form state close to the components that need it.
* Avoid placing frequently changing input state in a large global Context.
* Split large forms into smaller components.
* Avoid unnecessary expensive calculations during rendering.
* Derive values instead of maintaining redundant state.
* Use suitable form libraries for complex forms.
* Profile before introducing memoization.

For example, an individual search input generally does not need to update the entire application's global state on every keystroke.

# 🗁 Common Controlled Component Mistakes

| Mistake | Problem | Better approach |
| --- | --- | --- |
| Providing `value` without `onChange` | Input becomes read-only | Update state through `onChange` |
| Using `value` for checkbox state | Does not control checked status | Use `checked` |
| Reading checkbox `value` as its selection state | Returns the associated value, not whether it is checked | Use `event.target.checked` |
| Mutating form state | React may not detect the intended update | Create a new state object |
| Switching between `undefined` and a string | Causes controlled/uncontrolled transitions | Initialize with an appropriate value |
| Storing derived values separately | Creates synchronization problems | Calculate them from existing state |
| Treating file inputs as ordinary controlled inputs | Browser restricts setting selected files | Handle file selection through events |
| Storing every input in global state | Creates unnecessary application-wide updates | Keep form state local when possible |
| Forgetting input names | Shared change handlers cannot identify fields | Add appropriate `name` attributes |

# 🗁 Best Practices

* Use React state as the source of truth for controlled input values.
* Always pair controlled text inputs with an appropriate change handler.
* Use `checked` for controlled checkboxes and radio buttons.
* Use `event.target.checked` to read checkbox selection state.
* Keep input values consistently typed.
* Use a shared state object for related form fields when appropriate.
* Update state immutably.
* Derive values instead of duplicating state.
* Use controlled inputs when real-time validation or conditional behavior is required.
* Keep frequently changing form state local when possible.
* Treat file inputs as a special case.
* Use form libraries when complex validation and form lifecycle management justify them.

# 🗁 Practice Exercises

**Exercise: User Registration Form**

Build a controlled registration form containing:

* Full name.
* Email.
* Password.
* Confirm password.
* Account type.
* Terms and conditions checkbox.

Keep all form values in React state.

**Exercise: Live Search**

Create a search input that:

* Stores the current query.
* Filters a product list.
* Displays matching results immediately.
* Shows a message when no results are found.
* Provides a clear button.

**Exercise: Dynamic Form**

Create a form with personal and business account types.

When Business is selected, display additional company fields.

**Exercise: Form Validation**

Build a controlled form that validates:

* Required fields.
* Email format.
* Minimum password length.
* Password confirmation.
* Terms acceptance.

Display validation feedback beside the relevant fields.

**Exercise: Product Editor**

Build a controlled product editor with:

* Product name.
* Price.
* Category.
* Description.
* Availability checkbox.

Support editing existing values, resetting changes, and displaying a live preview.

# 🗁 Key Takeaways

* Controlled components use React state to manage form values.
* The `value` prop controls text inputs, textareas, and select elements.
* The `checked` prop controls checkbox and radio selection.
* `onChange` handlers synchronize user input with React state.
* Controlled components make validation and conditional rendering easier.
* Multiple form fields can be managed with separate state variables or one state object.
* File inputs require special handling because their selected values cannot be controlled like ordinary inputs.
* Derived values should generally be calculated rather than stored independently.
* Controlled and uncontrolled components serve different requirements.
* Good controlled component design makes forms predictable, testable, and maintainable.

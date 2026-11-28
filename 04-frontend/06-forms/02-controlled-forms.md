# Controlled Forms

A controlled form is a form whose input values are managed by application state rather than being maintained exclusively by the browser's DOM.

In React, a controlled input receives its current value through a React state variable and updates that state through an event handler.

React becomes the source of truth for the input value.

```text
User types into an input
          ↓
onChange event fires
          ↓
React event handler executes
          ↓
State is updated
          ↓
React renders the component
          ↓
Input displays the updated value
```

This approach makes form data predictable and easy to integrate with application logic.

Controlled forms are particularly useful when building:

* Registration forms.
* Login forms.
* Search interfaces.
* Checkout forms.
* Multi-step forms.
* Dynamic forms.
* Forms with conditional fields.
* Forms with real-time validation.

# 🗁 Understanding the Controlled Input Pattern

A controlled input requires two important properties:

* `value`: Connects the input to React state.
* `onChange`: Updates React state when the user changes the input.

```tsx
import { useState } from "react";

function UsernameForm() {
  const [username, setUsername] = useState("");

  return (
    <div>
      <label htmlFor="username">Username</label>

      <input
        id="username"
        type="text"
        value={username}
        onChange={(event) => setUsername(event.target.value)}
      />

      <p>Username: {username}</p>
    </div>
  );
}

export default UsernameForm;
```

Explanation:

* `useState("")` initializes the username state.
* `value={username}` makes React state control the input.
* `onChange` receives the change event.
* `event.target.value` contains the current input value.
* `setUsername()` updates the state.
* React renders the updated value.

The input value and React state remain synchronized.

# 🗁 Controlled vs Uncontrolled Inputs

React supports both controlled and uncontrolled form inputs.

| Feature | Controlled | Uncontrolled |
| --- | --- | --- |
| Source of truth | React state | DOM |
| Current value | State variable | DOM element |
| Value access | State | Ref or FormData |
| Change handling | Usually `onChange` | Optional |
| Real-time updates | Straightforward | Requires reading the DOM |
| Validation integration | Easy to centralize | Often handled through native constraints or explicit reads |
| Typical use | Dynamic and interactive forms | Simple forms and native form workflows |

Controlled forms are useful when the application needs to react to every input change.

Uncontrolled forms are useful when the browser can manage input values and the application only needs them during submission.

The uncontrolled approach is covered in the next document.

# 🗁 Managing Multiple Form Fields

Most forms contain multiple input fields.

A common approach is to manage all field values in one state object.

```tsx
import { useState } from "react";

function RegistrationForm() {
  const [formData, setFormData] = useState({
    name: "",
    email: "",
    password: ""
  });

  return (
    <form>
      <input
        type="text"
        name="name"
        value={formData.name}
        onChange={(event) =>
          setFormData({
            ...formData,
            name: event.target.value
          })
        }
      />

      <input
        type="email"
        name="email"
        value={formData.email}
        onChange={(event) =>
          setFormData({
            ...formData,
            email: event.target.value
          })
        }
      />

      <input
        type="password"
        name="password"
        value={formData.password}
        onChange={(event) =>
          setFormData({
            ...formData,
            password: event.target.value
          })
        }
      />
    </form>
  );
}
```

Each field reads its value from the corresponding property in the state object.

However, repeating the state update logic for every field creates unnecessary code.

A reusable change handler provides a cleaner solution.

# 🗁 Reusable Change Handler

React change events expose the input element through `event.target`.

The target contains useful properties:

* `name`: The input's name.
* `value`: Its current value.
* `type`: Its input type.
* `checked`: Its checked state for checkboxes and radio buttons.

These properties allow one handler to manage multiple fields.

```tsx
import { useState } from "react";
import type { ChangeEvent } from "react";

function RegistrationForm() {
  const [formData, setFormData] = useState({
    name: "",
    email: "",
    password: ""
  });

  function handleChange(event: ChangeEvent<HTMLInputElement>) {
    const { name, value } = event.target;

    setFormData((previousData) => ({
      ...previousData,
      [name]: value
    }));
  }

  return (
    <form>
      <input
        type="text"
        name="name"
        value={formData.name}
        onChange={handleChange}
      />

      <input
        type="email"
        name="email"
        value={formData.email}
        onChange={handleChange}
      />

      <input
        type="password"
        name="password"
        value={formData.password}
        onChange={handleChange}
      />
    </form>
  );
}
```

Important concepts:

**Computed property names**

```javascript
[name]: value
```

This dynamically updates the property whose name matches the input's `name` attribute.

**Functional state updates**

```javascript
setFormData((previousData) => ({
  ...previousData,
  [name]: value
}));
```

This uses the previous state to produce the next state.

It is a reliable pattern when the next state depends on the previous state.

**Object spreading**

```javascript
...previousData
```

This preserves the other fields while updating the selected property.

Without spreading the previous object, updating one field would replace the entire state object.

# 🗁 Handling Different Input Types

Not every form control uses the same property to represent its current value.

Text-like inputs use `value`, while checkboxes use `checked`.

A reusable handler must account for these differences.

### 🖆 Text Inputs

```tsx
<input
  type="text"
  name="username"
  value={formData.username}
  onChange={handleChange}
/>
```

Read the value using:

```javascript
event.target.value
```

### 🖆 Email Inputs

```tsx
<input
  type="email"
  name="email"
  value={formData.email}
  onChange={handleChange}
/>
```

Email inputs also use `value`.

### 🖆 Password Inputs

```tsx
<input
  type="password"
  name="password"
  value={formData.password}
  onChange={handleChange}
/>
```

Password inputs are controlled like ordinary text inputs.

### 🖆 Number Inputs

The DOM input's `value` property is a string, even when its type is `number`.

```tsx
<input
  type="number"
  name="age"
  value={formData.age}
  onChange={handleChange}
/>
```

If the application needs a numeric value, convert it explicitly.

```tsx
function handleAgeChange(
  event: ChangeEvent<HTMLInputElement>
) {
  const age = event.target.valueAsNumber;

  setAge(Number.isNaN(age) ? "" : age);
}
```

A common alternative is to store numeric input values as strings while the user is editing them, then convert them during validation or submission.

This avoids problems with empty values and partially entered numbers.

### 🖆 Checkbox Inputs

Checkboxes use the `checked` property.

```tsx
import { useState } from "react";

function NewsletterForm() {
  const [subscribed, setSubscribed] = useState(false);

  return (
    <label>
      <input
        type="checkbox"
        checked={subscribed}
        onChange={(event) => setSubscribed(event.target.checked)}
      />

      Subscribe to newsletter
    </label>
  );
}
```

Important distinction:

```javascript
event.target.value
```

Returns the checkbox's configured value.

```javascript
event.target.checked
```

Returns whether the checkbox is currently selected.

For a controlled checkbox, use `checked` rather than `value` to control its selected state.

### 🖆 Multiple Checkboxes

When checkboxes represent independent selections, an array or a `Set` can store the selected values.

```tsx
import { useState } from "react";

function SkillsForm() {
  const [skills, setSkills] = useState<string[]>([]);

  function handleSkillChange(
    event: React.ChangeEvent<HTMLInputElement>
  ) {
    const { value, checked } = event.target;

    setSkills((previousSkills) =>
      checked
        ? [...previousSkills, value]
        : previousSkills.filter((skill) => skill !== value)
    );
  }

  return (
    <div>
      <label>
        <input
          type="checkbox"
          value="html"
          checked={skills.includes("html")}
          onChange={handleSkillChange}
        />
        HTML
      </label>

      <label>
        <input
          type="checkbox"
          value="css"
          checked={skills.includes("css")}
          onChange={handleSkillChange}
        />
        CSS
      </label>

      <label>
        <input
          type="checkbox"
          value="react"
          checked={skills.includes("react")}
          onChange={handleSkillChange}
        />
        React
      </label>

      <p>Selected skills: {skills.join(", ")}</p>
    </div>
  );
}
```

This approach:

* Adds a selected value when checked.
* Removes a value when unchecked.
* Keeps the selected values in React state.
* Prevents duplicate selections when each option has a unique value.

### 🖆 Radio Inputs

Radio buttons use `checked` to represent their selected state.

A shared state variable stores the selected option.

```tsx
import { useState } from "react";

function PlanForm() {
  const [plan, setPlan] = useState("basic");

  return (
    <fieldset>
      <legend>Select a plan</legend>

      <label>
        <input
          type="radio"
          name="plan"
          value="basic"
          checked={plan === "basic"}
          onChange={(event) => setPlan(event.target.value)}
        />
        Basic
      </label>

      <label>
        <input
          type="radio"
          name="plan"
          value="premium"
          checked={plan === "premium"}
          onChange={(event) => setPlan(event.target.value)}
        />
        Premium
      </label>

      <p>Selected plan: {plan}</p>
    </fieldset>
  );
}
```

The radio button is checked when its value matches the state variable.

Radio buttons belonging to one logical group should share the same `name`.

### 🖆 Select Inputs

A controlled select element uses `value`.

```tsx
import { useState } from "react";

function CountryForm() {
  const [country, setCountry] = useState("bd");

  return (
    <div>
      <label htmlFor="country">Country</label>

      <select
        id="country"
        value={country}
        onChange={(event) => setCountry(event.target.value)}
      >
        <option value="bd">Bangladesh</option>
        <option value="us">United States</option>
        <option value="uk">United Kingdom</option>
      </select>

      <p>Selected country: {country}</p>
    </div>
  );
}
```

For a multiple-select control, React expects an array of selected values.

```tsx
import { useState } from "react";

function TechnologyForm() {
  const [technologies, setTechnologies] = useState<string[]>([]);

  return (
    <div>
      <label htmlFor="technologies">Technologies</label>

      <select
        id="technologies"
        multiple
        value={technologies}
        onChange={(event) => {
          const selected = Array.from(
            event.target.selectedOptions,
            (option) => option.value
          );

          setTechnologies(selected);
        }}
      >
        <option value="react">React</option>
        <option value="next">Next.js</option>
        <option value="vue">Vue</option>
        <option value="angular">Angular</option>
      </select>
    </div>
  );
}
```

### 🖆 Textarea

A controlled textarea uses `value` and `onChange`.

```tsx
import { useState } from "react";

function MessageForm() {
  const [message, setMessage] = useState("");

  return (
    <div>
      <label htmlFor="message">Message</label>

      <textarea
        id="message"
        value={message}
        onChange={(event) => setMessage(event.target.value)}
        rows={5}
      />

      <p>Characters: {message.length}</p>
    </div>
  );
}
```

React treats textarea as a controlled input when its `value` is provided.

### 🖆 File Inputs

File inputs are different from ordinary controlled inputs.

Browsers do not allow applications to programmatically set an arbitrary file path or non-empty file value.

Read the selected files through the input's `files` property.

```tsx
import { useState } from "react";

function FileUpload() {
  const [file, setFile] = useState<File | null>(null);

  return (
    <div>
      <input
        type="file"
        accept="image/*"
        onChange={(event) => {
          setFile(event.target.files?.[0] ?? null);
        }}
      />

      {file && <p>Selected file: {file.name}</p>}
    </div>
  );
}
```

For file inputs, React state can store selected `File` objects, but the input itself should generally remain uncontrolled.

# 🗁 Controlled Form with TypeScript

TypeScript improves form development by defining the expected structure of form state and event types.

```tsx
import { useState } from "react";
import type { ChangeEvent, FormEvent } from "react";

type RegistrationData = {
  name: string;
  email: string;
  password: string;
};

function RegistrationForm() {
  const [formData, setFormData] = useState<RegistrationData>({
    name: "",
    email: "",
    password: ""
  });

  function handleChange(event: ChangeEvent<HTMLInputElement>) {
    const { name, value } = event.target;

    setFormData((previousData) => ({
      ...previousData,
      [name]: value
    }));
  }

  function handleSubmit(event: FormEvent<HTMLFormElement>) {
    event.preventDefault();

    console.log(formData);
  }

  return (
    <form onSubmit={handleSubmit}>
      <label htmlFor="name">Name</label>
      <input
        id="name"
        name="name"
        value={formData.name}
        onChange={handleChange}
        required
      />

      <label htmlFor="email">Email</label>
      <input
        id="email"
        name="email"
        type="email"
        value={formData.email}
        onChange={handleChange}
        required
      />

      <label htmlFor="password">Password</label>
      <input
        id="password"
        name="password"
        type="password"
        value={formData.password}
        onChange={handleChange}
        required
      />

      <button type="submit">Register</button>
    </form>
  );
}

export default RegistrationForm;
```

For a strictly typed implementation, the `name` property can be restricted to the keys of `RegistrationData` rather than accepting arbitrary strings.

```tsx
type RegistrationField = keyof RegistrationData;

function updateField(
  name: RegistrationField,
  value: string
) {
  setFormData((previousData) => ({
    ...previousData,
    [name]: value
  }));
}
```

This prevents accidentally updating a property that does not exist in the form state type.

# 🗁 Handling Form Submission

A controlled form commonly uses the `onSubmit` event.

```tsx
import { useState } from "react";
import type { FormEvent } from "react";

function LoginForm() {
  const [email, setEmail] = useState("");
  const [password, setPassword] = useState("");

  function handleSubmit(event: FormEvent<HTMLFormElement>) {
    event.preventDefault();

    const credentials = {
      email,
      password
    };

    console.log(credentials);
  }

  return (
    <form onSubmit={handleSubmit}>
      <label htmlFor="email">Email</label>

      <input
        id="email"
        type="email"
        value={email}
        onChange={(event) => setEmail(event.target.value)}
        required
      />

      <label htmlFor="password">Password</label>

      <input
        id="password"
        type="password"
        value={password}
        onChange={(event) => setPassword(event.target.value)}
        required
      />

      <button type="submit">Login</button>
    </form>
  );
}
```

Why use `onSubmit` instead of a button's `onClick`?

* It handles mouse and keyboard submission.
* Pressing Enter can submit the form.
* Native HTML validation runs before the submit event.
* It keeps submission logic associated with the form.
* It supports multiple submit buttons.

For most forms, handle submission on the `<form>` element rather than attaching the primary submission logic exclusively to the button.

# 🗁 Resetting Controlled Forms

A controlled form must reset React state as well as its visible inputs.

Changing only the DOM does not reliably reset the source of truth.

```tsx
import { useState } from "react";

function ContactForm() {
  const initialValues = {
    name: "",
    email: "",
    message: ""
  };

  const [formData, setFormData] = useState(initialValues);

  function handleReset() {
    setFormData(initialValues);
  }

  return (
    <form>
      <input
        name="name"
        value={formData.name}
        onChange={(event) =>
          setFormData((previous) => ({
            ...previous,
            name: event.target.value
          }))
        }
      />

      <input
        name="email"
        type="email"
        value={formData.email}
        onChange={(event) =>
          setFormData((previous) => ({
            ...previous,
            email: event.target.value
          }))
        }
      />

      <textarea
        name="message"
        value={formData.message}
        onChange={(event) =>
          setFormData((previous) => ({
            ...previous,
            message: event.target.value
          }))
        }
      />

      <button type="button" onClick={handleReset}>
        Clear Form
      </button>
    </form>
  );
}
```

The button uses `type="button"` because the purpose is to clear the form, not submit it.

For more complex forms, reset values, validation errors, touched fields, and submission status together.

# 🗁 Controlled Form Validation

Controlled forms make it straightforward to validate values as users interact with fields.

Validation can happen at different times:

* On every change.
* On blur.
* During submission.
* After a failed submission.
* After a dependent field changes.

The right strategy depends on the form's complexity and user experience requirements.

### 🖆 Basic Validation

```tsx
import { useState } from "react";

function EmailForm() {
  const [email, setEmail] = useState("");

  const isValid = /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email);

  return (
    <div>
      <label htmlFor="email">Email</label>

      <input
        id="email"
        type="email"
        value={email}
        onChange={(event) => setEmail(event.target.value)}
      />

      {email && !isValid && (
        <p>Please enter a valid email address.</p>
      )}
    </div>
  );
}
```

This example provides immediate feedback.

However, the regular expression is only an application-level format check. It does not establish that an email address exists.

### 🖆 Validation with Error State

A more structured implementation stores validation errors separately from field values.

```tsx
import { useState } from "react";
import type { FormEvent } from "react";

function RegistrationForm() {
  const [email, setEmail] = useState("");
  const [error, setError] = useState("");

  function handleEmailChange(value: string) {
    setEmail(value);

    if (!value) {
      setError("Email is required.");
    } else if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(value)) {
      setError("Enter a valid email address.");
    } else {
      setError("");
    }
  }

  function handleSubmit(event: FormEvent<HTMLFormElement>) {
    event.preventDefault();

    if (!email || error) {
      return;
    }

    console.log("Submitted:", email);
  }

  return (
    <form onSubmit={handleSubmit}>
      <label htmlFor="email">Email</label>

      <input
        id="email"
        type="email"
        value={email}
        onChange={(event) => handleEmailChange(event.target.value)}
        aria-invalid={Boolean(error)}
        aria-describedby={error ? "email-error" : undefined}
        required
      />

      {error && (
        <p id="email-error" role="alert">
          {error}
        </p>
      )}

      <button type="submit">Register</button>
    </form>
  );
}
```

This example illustrates a simple validation pattern. In production applications, validation should be organized so that the same rules are applied consistently during input changes and submission.

# 🗁 Touched and Dirty State

Two useful concepts in form development are touched and dirty.

### 🖆 Touched

A field is touched when the user has interacted with it, commonly by focusing and then leaving it.

Touched state helps avoid displaying validation errors before the user has had a chance to interact with a field.

```tsx
import { useState } from "react";

function EmailField() {
  const [email, setEmail] = useState("");
  const [touched, setTouched] = useState(false);

  const error = !email
    ? "Email is required."
    : !/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email)
      ? "Enter a valid email."
      : "";

  return (
    <div>
      <label htmlFor="email">Email</label>

      <input
        id="email"
        value={email}
        onChange={(event) => setEmail(event.target.value)}
        onBlur={() => setTouched(true)}
      />

      {touched && error && <p>{error}</p>}
    </div>
  );
}
```

### 🖆 Dirty

A field is dirty when its current value differs from its initial value.

```tsx
const initialEmail = "";

const [email, setEmail] = useState(initialEmail);

const isDirty = email !== initialEmail;
```

Dirty state can help determine whether a form has unsaved changes.

For multiple fields, compare the current form state with the initial form values.

# 🗁 Dynamic and Conditional Fields

Controlled forms are particularly useful when one field determines whether another field should appear.

```tsx
import { useState } from "react";

function EmploymentForm() {
  const [employmentType, setEmploymentType] = useState("employee");
  const [company, setCompany] = useState("");

  return (
    <form>
      <label htmlFor="employment">Employment Type</label>

      <select
        id="employment"
        value={employmentType}
        onChange={(event) => setEmploymentType(event.target.value)}
      >
        <option value="employee">Employee</option>
        <option value="freelancer">Freelancer</option>
      </select>

      {employmentType === "employee" && (
        <div>
          <label htmlFor="company">Company Name</label>

          <input
            id="company"
            value={company}
            onChange={(event) => setCompany(event.target.value)}
          />
        </div>
      )}
    </form>
  );
}
```

This pattern is useful for:

* Employment forms.
* Checkout workflows.
* Conditional profile fields.
* Payment methods.
* Surveys.
* Multi-step registration.

When a field becomes hidden, decide whether its value should be retained, cleared, or excluded from submission. Do not leave stale values in the payload unintentionally.

# 🗁 Controlled Forms with API Requests

A controlled form can submit its state to a backend API.

```tsx
import { useState } from "react";
import type { FormEvent } from "react";

type LoginData = {
  email: string;
  password: string;
};

function LoginForm() {
  const [formData, setFormData] = useState<LoginData>({
    email: "",
    password: ""
  });

  const [loading, setLoading] = useState(false);
  const [error, setError] = useState("");
  const [success, setSuccess] = useState(false);

  async function handleSubmit(event: FormEvent<HTMLFormElement>) {
    event.preventDefault();

    setLoading(true);
    setError("");
    setSuccess(false);

    try {
      const response = await fetch("/api/login", {
        method: "POST",
        headers: {
          "Content-Type": "application/json"
        },
        body: JSON.stringify(formData)
      });

      if (!response.ok) {
        throw new Error("Unable to log in.");
      }

      setSuccess(true);
    } catch (error) {
      setError(
        error instanceof Error
          ? error.message
          : "Something went wrong."
      );
    } finally {
      setLoading(false);
    }
  }

  return (
    <form onSubmit={handleSubmit}>
      <label htmlFor="email">Email</label>

      <input
        id="email"
        type="email"
        value={formData.email}
        onChange={(event) =>
          setFormData((previous) => ({
            ...previous,
            email: event.target.value
          }))
        }
        required
      />

      <label htmlFor="password">Password</label>

      <input
        id="password"
        type="password"
        value={formData.password}
        onChange={(event) =>
          setFormData((previous) => ({
            ...previous,
            password: event.target.value
          }))
        }
        required
      />

      <button type="submit" disabled={loading}>
        {loading ? "Logging in..." : "Login"}
      </button>

      {error && <p role="alert">{error}</p>}

      {success && <p role="status">Login successful.</p>}
    </form>
  );
}
```

This example demonstrates:

* Form state management.
* Submission handling.
* Loading state.
* Error handling.
* Success feedback.
* Preventing repeated submissions while a request is in progress.

The backend must still validate credentials, enforce authentication rules, and apply appropriate security protections.

# 🗁 Avoiding Controlled Input Pitfalls

### 🖆 Do Not Mix Controlled and Uncontrolled Behavior

Incorrect:

```tsx
<input
  value={username}
  defaultValue="guest"
/>
```

An input should not use both `value` and `defaultValue` to define its value.

Use `value` for a controlled input or `defaultValue` for an uncontrolled input.

### 🖆 Avoid Undefined Initial Values

Incorrect:

```tsx
const [email, setEmail] = useState<string | undefined>();
```

Using this state directly as an input value can cause a transition between uncontrolled and controlled behavior.

Better:

```tsx
const [email, setEmail] = useState("");
```

For a controlled text input, use a string throughout its lifetime.

### 🖆 Avoid Mutating State Directly

Incorrect:

```tsx
formData.email = "new@example.com";
setFormData(formData);
```

This mutates the existing state object and keeps the same object reference.

Better:

```tsx
setFormData((previous) => ({
  ...previous,
  email: "new@example.com"
}));
```

React state should be updated immutably.

### 🖆 Avoid Unnecessary State

If a value can be calculated from existing state, derive it rather than storing a duplicate.

```tsx
const [password, setPassword] = useState("");

const passwordLength = password.length;
const isLongEnough = passwordLength >= 8;
```

There is no need to maintain separate state variables for `passwordLength` and `isLongEnough` unless there is a specific reason.

### 🖆 Avoid Overcomplicated Change Handlers

A generic handler is useful, but different input types have different semantics.

Do not assume that every control can be handled correctly using `event.target.value`.

Use `checked` for checkboxes, selected options for multi-select controls, and `files` for file inputs.

### 🖆 Avoid Updating State with Stale Values

When an update depends on previous state, prefer a functional update.

```tsx
setFormData((previous) => ({
  ...previous,
  name: "Updated Name"
}));
```

This makes the update independent of a potentially stale render-time value.

# 🗁 Controlled Form Best Practices

* Keep form state close to the component that owns the form.
* Use clear and consistent field names.
* Initialize controlled text inputs with empty strings.
* Use `value` for text-like inputs and selects.
* Use `checked` for checkboxes and radio buttons.
* Handle file inputs through `files`.
* Use immutable state updates.
* Prefer functional updates when the next value depends on previous state.
* Keep validation rules separate from presentation when they become complex.
* Track touched and dirty state when the user experience requires it.
* Derive values instead of duplicating state.
* Disable submission while an operation is in progress when appropriate.
* Display useful loading, success, and error feedback.
* Preserve semantic HTML and accessible labels.
* Validate data on the server.
* Avoid storing sensitive information in unnecessary long-lived client state.

# 🗁 Practical Exercises

### 🖆 Exercise: Build a Controlled Login Form

Create a login form with:

* Email.
* Password.
* Remember me checkbox.
* Submit button.

Requirements:

* Use `useState`.
* Control every editable field.
* Handle form submission through `onSubmit`.
* Display entered email below the form.
* Display whether Remember me is selected.
* Prevent submission when required values are missing.

### 🖆 Exercise: Build a Registration Form

Create a registration form with:

* Full name.
* Email.
* Password.
* Confirm password.
* Country dropdown.
* Account type radio buttons.
* Skills checkboxes.

Requirements:

* Use a single state object for related fields.
* Implement a reusable change handler where appropriate.
* Handle checkboxes separately.
* Validate password confirmation.
* Display validation errors.
* Reset all fields after a successful simulated submission.

### 🖆 Exercise: Build a Conditional Form

Create an employment form.

Requirements:

* Add Employee and Freelancer options.
* Show a company field for employees.
* Show a portfolio URL field for freelancers.
* Manage conditional values correctly.
* Validate fields according to the selected employment type.

### 🖆 Exercise: Build a Form with API Submission

Create a contact form.

Requirements:

* Name, email, and message fields.
* Controlled input values.
* Loading state.
* Error state.
* Success state.
* Submit data using `fetch()`.
* Prevent repeated submissions while loading.

### 🖆 Exercise: Build a Reusable Form Field

Create a reusable React input component that accepts:

* `id`
* `name`
* `label`
* `type`
* `value`
* `onChange`
* `required`
* `error`

Requirements:

* Use TypeScript.
* Associate labels correctly.
* Display validation messages.
* Support accessibility attributes.
* Keep the component reusable without coupling it to a specific form.

# 🗁 Key Takeaways

* Controlled forms use React state as the source of truth for input values.
* `value` controls text-like inputs and select elements.
* `checked` controls checkboxes and radio buttons.
* `onChange` synchronizes user input with React state.
* Multiple fields can be managed through one state object.
* Computed property names make reusable change handlers possible.
* Functional state updates help avoid stale-state problems.
* File inputs require special handling through the DOM `files` property.
* Controlled forms make validation, conditional fields, and real-time feedback easier to implement.
* Form submission is commonly handled through the form's `onSubmit` event.
* Resetting a controlled form requires updating React state.
* Touched and dirty state help create better validation and unsaved-change experiences.
* React state should be updated immutably.
* Client-side validation improves usability but does not replace server-side validation.

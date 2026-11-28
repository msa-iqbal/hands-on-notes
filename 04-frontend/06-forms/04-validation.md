# Form Validation

Form validation is the process of checking user-provided data to ensure that it meets the application's requirements before it is accepted or processed.

Validation helps prevent incomplete, incorrectly formatted, inconsistent, or unacceptable data from entering an application.

For example, a registration form might require:

* A non-empty username.
* A valid email address.
* A password that meets minimum length requirements.
* A password confirmation that matches the original password.
* An accepted privacy policy.

Without validation, users could submit incomplete or invalid information, leading to application errors and poor data quality.

Form validation is commonly performed at two levels:

* Client-side validation: Checks data in the browser before sending it to the server.
* Server-side validation: Checks submitted data on the backend before accepting or processing it.

Both are important. Client-side validation improves user experience, while server-side validation enforces the application's actual data requirements.

# 🗁 Why Form Validation Matters

Form validation serves several purposes.

**Data integrity**

Ensures that submitted values follow expected formats and business rules.

**User experience**

Provides immediate feedback when users enter incorrect or incomplete information.

**Application reliability**

Reduces errors caused by unexpected or malformed input.

**Security**

Helps enforce input constraints and reject unacceptable data. However, validation alone does not prevent attacks such as SQL injection or cross-site scripting.

**Business rules**

Ensures that submitted information follows application-specific requirements.

Examples:

* A user must be at least 18 years old.
* A discount code must be valid.
* A product quantity must be greater than zero.
* A booking date must be in the future.
* A password confirmation must match the password.

# 🗁 Types of Form Validation

### 🖆 Client-Side Validation

Client-side validation runs in the user's browser.

It can be implemented using:

* HTML validation attributes.
* JavaScript validation.
* React state and validation functions.
* Form libraries.
* Schema validation libraries.

Example:

```html
<form>
  <label for="email">Email</label>

  <input
    id="email"
    name="email"
    type="email"
    required
  />

  <button type="submit">Submit</button>
</form>
```

The browser checks whether the email field is empty or has an invalid email format before normal form submission.

Advantages:

* Immediate feedback.
* Reduced unnecessary server requests.
* Better user experience.
* Less backend processing for obviously invalid input.

Limitations:

* Users can bypass browser-side checks.
* JavaScript can be disabled.
* Requests can be sent directly to an API.
* Client-side rules can be modified by the user.

### 🖆 Server-Side Validation

Server-side validation runs on the backend after receiving submitted data.

Example using JavaScript:

```javascript
function validateRegistration(data) {
  const errors = {};

  if (!data.username || data.username.trim().length < 3) {
    errors.username = "Username must contain at least 3 characters.";
  }

  if (!data.email || !/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(data.email)) {
    errors.email = "Enter a valid email address.";
  }

  if (!data.password || data.password.length < 8) {
    errors.password = "Password must contain at least 8 characters.";
  }

  return errors;
}
```

The backend should perform its own validation even when the frontend already validates the same fields.

Advantages:

* Enforces rules regardless of browser behavior.
* Protects application data integrity.
* Prevents clients from bypassing important business constraints.
* Provides a central validation boundary for API consumers.

### 🖆 Client-Side vs Server-Side Validation

| Feature | Client-side | Server-side |
| --- | --- | --- |
| Execution | Browser | Backend |
| Feedback | Usually immediate | Requires a response |
| Can be bypassed | Yes | Not by bypassing the browser |
| Main purpose | User experience | Data integrity and enforcement |
| Network request | Not required for local checks | Required to reach the server |
| Trust level | Untrusted | Authoritative when correctly implemented |

A production application should use both.

# 🗁 HTML5 Built-in Validation

HTML provides native validation features that allow browsers to check common input constraints without requiring custom JavaScript.

### 🖆 required

Makes a field mandatory.

```html
<input
  type="text"
  name="username"
  required
/>
```

The browser prevents normal form submission when the field is empty.

### 🖆 type

Specifies the expected input format.

```html
<input type="email" name="email" required />
<input type="url" name="website" />
<input type="number" name="age" />
```

Browsers validate supported input types according to their built-in rules.

### 🖆 minlength and maxlength

Define minimum and maximum text lengths.

```html
<input
  type="text"
  name="username"
  minlength="3"
  maxlength="20"
/>
```

### 🖆 min and max

Define numeric or date boundaries.

```html
<input
  type="number"
  name="age"
  min="18"
  max="100"
/>
```

Date example:

```html
<input
  type="date"
  name="birthDate"
  min="1900-01-01"
  max="2026-12-31"
/>
```

The date boundaries should be generated from the application's actual requirements rather than hardcoded to an outdated year.

### 🖆 step

Defines the permitted increment for numeric, date, and time-related controls.

```html
<input
  type="number"
  name="price"
  min="0"
  max="1000"
  step="0.01"
/>
```

### 🖆 pattern

Defines a regular expression that the input value must match.

```html
<input
  type="text"
  name="username"
  pattern="[A-Za-z0-9_]{3,20}"
  title="Use 3 to 20 letters, numbers, or underscores."
  required
/>
```

The pattern is matched against the entire value.

The `pattern` attribute uses JavaScript regular-expression syntax with browser-defined pattern handling. It should not be treated as a substitute for comprehensive backend validation.

### 🖆 multiple

Allows multiple values for supported input types, such as email and file.

```html
<input
  type="email"
  name="emails"
  multiple
/>
```

### 🖆 accept

Provides file selection hints.

```html
<input
  type="file"
  name="document"
  accept=".pdf,.doc,.docx"
/>
```

This does not validate file contents or guarantee file safety.

### 🖆 disabled and readonly

These attributes affect interaction and submission differently.

* `disabled`: Prevents interaction and excludes the control from normal form submission.
* `readonly`: Prevents editing but normally includes the control's value in form submission.

Neither attribute should be treated as a security mechanism.

# 🗁 Native Constraint Validation

Browsers implement the HTML Constraint Validation API.

This API exposes information about whether an input satisfies its constraints.

Important methods and properties include:

| API | Purpose |
| --- | --- |
| `checkValidity()` | Checks whether a control or form is valid |
| `reportValidity()` | Checks validity and requests browser feedback |
| `setCustomValidity()` | Sets a custom validation error |
| `validity` | Provides detailed validity information |
| `validationMessage` | Returns the browser's validation message |
| `willValidate` | Indicates whether a control participates in constraint validation |

### 🖆 checkValidity()

Returns `true` when the element satisfies its validation constraints.

```javascript
const emailInput = document.querySelector("#email");

if (emailInput.checkValidity()) {
  console.log("Email is valid");
} else {
  console.log("Email is invalid");
}
```

### 🖆 reportValidity()

Checks validity and asks the browser to display its validation feedback.

```javascript
const form = document.querySelector("#registration");

form.reportValidity();
```

### 🖆 setCustomValidity()

Allows JavaScript to define a custom validation message.

```javascript
const passwordInput = document.querySelector("#password");

passwordInput.setCustomValidity("Password does not meet the requirements.");
```

An empty string clears the custom error.

```javascript
passwordInput.setCustomValidity("");
```

A custom validation message makes the control invalid until it is cleared.

### 🖆 The validity Property

The `validity` property provides detailed information about validation failures.

```javascript
const input = document.querySelector("#username");

console.log(input.validity.valueMissing);
console.log(input.validity.tooShort);
console.log(input.validity.tooLong);
console.log(input.validity.patternMismatch);
console.log(input.validity.valid);
```

Useful validity flags include:

* `valueMissing`: A required field is empty.
* `typeMismatch`: The value does not match the expected type.
* `patternMismatch`: The value does not match the specified pattern.
* `tooShort`: The value is shorter than the minimum length.
* `tooLong`: The value exceeds the maximum length.
* `rangeUnderflow`: The value is below the minimum.
* `rangeOverflow`: The value exceeds the maximum.
* `stepMismatch`: The value does not follow the configured step.
* `badInput`: The browser cannot convert the entered value into the expected format.
* `customError`: A custom validation error exists.
* `valid`: All applicable constraints are satisfied.

# 🗁 Styling Valid and Invalid Inputs

CSS provides pseudo-classes for styling controls according to their validation state.

### 🖆 :valid

Matches controls that satisfy their validation constraints.

```css
input:valid {
  border-color: green;
}
```

### 🖆 :invalid

Matches controls that currently violate their validation constraints.

```css
input:invalid {
  border-color: red;
}
```

Using `:invalid` directly can show errors before users interact with a form.

A better approach may be to use interaction-aware selectors where supported.

### 🖆 :user-invalid

Matches invalid controls after the user has interacted with them according to browser behavior.

```css
input:user-invalid {
  border-color: red;
}
```

Support and exact interaction timing vary across browsers.

### 🖆 :focus

Provides visible feedback when an input receives focus.

```css
input:focus {
  outline: 2px solid royalblue;
  outline-offset: 2px;
}
```

Validation styles should remain accessible, with text messages and clear focus indicators rather than relying only on color.

# 🗁 JavaScript Form Validation

HTML validation covers common constraints, but many applications require custom rules.

JavaScript can validate values before submitting them.

### 🖆 Required Field Validation

```javascript
function validateName(name) {
  if (!name.trim()) {
    return "Name is required.";
  }

  return "";
}

console.log(validateName(""));
console.log(validateName("Muhammad"));
```

### 🖆 Email Validation

```javascript
function validateEmail(email) {
  if (!email.trim()) {
    return "Email is required.";
  }

  const emailPattern = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;

  if (!emailPattern.test(email)) {
    return "Enter a valid email address.";
  }

  return "";
}
```

This is a practical format check, not proof that an address exists or can receive messages.

### 🖆 Password Validation

```javascript
function validatePassword(password) {
  if (!password) {
    return "Password is required.";
  }

  if (password.length < 8) {
    return "Password must contain at least 8 characters.";
  }

  if (!/[A-Z]/.test(password)) {
    return "Password must contain an uppercase letter.";
  }

  if (!/[a-z]/.test(password)) {
    return "Password must contain a lowercase letter.";
  }

  if (!/[0-9]/.test(password)) {
    return "Password must contain a number.";
  }

  return "";
}
```

Password policies should be designed according to the application's security requirements. Avoid introducing arbitrary complexity rules that make passwords harder to use without providing meaningful security benefits.

### 🖆 Password Confirmation

```javascript
function validatePasswordConfirmation(password, confirmPassword) {
  if (!confirmPassword) {
    return "Please confirm your password.";
  }

  if (password !== confirmPassword) {
    return "Passwords do not match.";
  }

  return "";
}
```

### 🖆 Number Range Validation

```javascript
function validateAge(age) {
  const value = Number(age);

  if (age.trim() === "") {
    return "Age is required.";
  }

  if (!Number.isFinite(value)) {
    return "Age must be a valid number.";
  }

  if (value < 18 || value > 100) {
    return "Age must be between 18 and 100.";
  }

  return "";
}
```

Explicitly checking empty values avoids accidentally treating an empty string as zero.

# 🗁 Centralized Validation

When a form has several fields, separate validation logic from the component's presentation.

A centralized validation function accepts form values and returns an object containing errors.

```javascript
function validateRegistration(values) {
  const errors = {};

  if (!values.name.trim()) {
    errors.name = "Name is required.";
  }

  if (!values.email.trim()) {
    errors.email = "Email is required.";
  } else if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(values.email)) {
    errors.email = "Enter a valid email address.";
  }

  if (!values.password) {
    errors.password = "Password is required.";
  } else if (values.password.length < 8) {
    errors.password = "Password must contain at least 8 characters.";
  }

  if (values.password !== values.confirmPassword) {
    errors.confirmPassword = "Passwords do not match.";
  }

  return errors;
}
```

Example usage:

```javascript
const values = {
  name: "Muhammad",
  email: "invalid-email",
  password: "123",
  confirmPassword: "456"
};

const errors = validateRegistration(values);

console.log(errors);
```

Possible result:

```javascript
{
  email: "Enter a valid email address.",
  password: "Password must contain at least 8 characters.",
  confirmPassword: "Passwords do not match."
}
```

Centralized validation offers several advantages:

* Rules are easier to understand.
* Validation logic can be reused.
* Components remain less complicated.
* Rules can be tested independently.
* Submission and real-time validation can share the same logic.

# 🗁 React Form Validation

React applications commonly use state to store validation errors.

A basic validation workflow looks like this:

```text
User enters data
       ↓
React updates form values
       ↓
Validation function checks values
       ↓
Errors are generated
       ↓
React displays feedback
       ↓
User corrects invalid fields
       ↓
Form is submitted
```

### 🖆 Basic React Validation

```tsx
import { useState } from "react";
import type { FormEvent } from "react";

function RegistrationForm() {
  const [email, setEmail] = useState("");
  const [error, setError] = useState("");

  function validateEmail(value: string) {
    if (!value.trim()) {
      return "Email is required.";
    }

    if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(value)) {
      return "Enter a valid email address.";
    }

    return "";
  }

  function handleSubmit(event: FormEvent<HTMLFormElement>) {
    event.preventDefault();

    const validationError = validateEmail(email);

    setError(validationError);

    if (validationError) {
      return;
    }

    console.log("Submitted:", email);
  }

  return (
    <form onSubmit={handleSubmit} noValidate>
      <label htmlFor="email">Email</label>

      <input
        id="email"
        type="email"
        value={email}
        onChange={(event) => {
          setEmail(event.target.value);
          setError(validateEmail(event.target.value));
        }}
        aria-invalid={Boolean(error)}
        aria-describedby={error ? "email-error" : undefined}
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

The `noValidate` attribute disables the browser's automatic form validation UI so the example can demonstrate custom React validation.

It does not disable the Constraint Validation API itself.

In this example, React controls the validation workflow.

For a production form, consider when errors should appear. Showing errors immediately on every keystroke can be distracting, particularly before a user has finished entering a value.

# 🗁 Tracking Validation Errors

For multiple fields, use an error object.

```tsx
import { useState } from "react";
import type { FormEvent } from "react";

type FormValues = {
  name: string;
  email: string;
  password: string;
};

type FormErrors = Partial<Record<keyof FormValues, string>>;

function RegistrationForm() {
  const [values, setValues] = useState<FormValues>({
    name: "",
    email: "",
    password: ""
  });

  const [errors, setErrors] = useState<FormErrors>({});

  function validate(values: FormValues): FormErrors {
    const errors: FormErrors = {};

    if (!values.name.trim()) {
      errors.name = "Name is required.";
    }

    if (!values.email.trim()) {
      errors.email = "Email is required.";
    } else if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(values.email)) {
      errors.email = "Enter a valid email.";
    }

    if (values.password.length < 8) {
      errors.password = "Password must contain at least 8 characters.";
    }

    return errors;
  }

  function handleSubmit(event: FormEvent<HTMLFormElement>) {
    event.preventDefault();

    const validationErrors = validate(values);

    setErrors(validationErrors);

    if (Object.keys(validationErrors).length > 0) {
      return;
    }

    console.log("Valid form:", values);
  }

  return (
    <form onSubmit={handleSubmit} noValidate>
      <label htmlFor="name">Name</label>

      <input
        id="name"
        value={values.name}
        onChange={(event) =>
          setValues((previous) => ({
            ...previous,
            name: event.target.value
          }))
        }
        aria-invalid={Boolean(errors.name)}
        aria-describedby={errors.name ? "name-error" : undefined}
      />

      {errors.name && (
        <p id="name-error">{errors.name}</p>
      )}

      <label htmlFor="email">Email</label>

      <input
        id="email"
        type="email"
        value={values.email}
        onChange={(event) =>
          setValues((previous) => ({
            ...previous,
            email: event.target.value
          }))
        }
        aria-invalid={Boolean(errors.email)}
        aria-describedby={errors.email ? "email-error" : undefined}
      />

      {errors.email && (
        <p id="email-error">{errors.email}</p>
      )}

      <label htmlFor="password">Password</label>

      <input
        id="password"
        type="password"
        value={values.password}
        onChange={(event) =>
          setValues((previous) => ({
            ...previous,
            password: event.target.value
          }))
        }
        aria-invalid={Boolean(errors.password)}
        aria-describedby={errors.password ? "password-error" : undefined}
      />

      {errors.password && (
        <p id="password-error">{errors.password}</p>
      )}

      <button type="submit">Register</button>
    </form>
  );
}
```

The `FormErrors` type allows each field to have an optional error message.

`Object.keys(validationErrors).length` checks whether any validation errors exist.

This is a useful foundation for larger forms.

# 🗁 Validation Timing Strategies

Validation timing determines when users see validation feedback.

### 🖆 On Change

Validation runs whenever an input changes.

```tsx
onChange={(event) => {
  const value = event.target.value;

  setEmail(value);
  setEmailError(validateEmail(value));
}}
```

Advantages:

* Immediate feedback.
* Errors disappear as values become valid.
* Useful for interactive fields.

Disadvantages:

* Can show errors too early.
* May interrupt the user's typing experience.
* Can become expensive when validation involves complex operations.

### 🖆 On Blur

Validation runs when a user leaves a field.

```tsx
<input
  value={email}
  onChange={(event) => setEmail(event.target.value)}
  onBlur={() => setEmailError(validateEmail(email))}
/>
```

Advantages:

* Allows users to finish typing.
* Avoids showing errors immediately.
* Useful for field-level validation.

### 🖆 On Submit

Validation runs when the user submits the form.

```tsx
function handleSubmit(event: FormEvent<HTMLFormElement>) {
  event.preventDefault();

  const errors = validate(values);

  setErrors(errors);

  if (Object.keys(errors).length === 0) {
    submitForm(values);
  }
}
```

Advantages:

* Simple implementation.
* Avoids interrupting users during input.
* Useful for straightforward forms.

Disadvantages:

* Users may discover many errors at once.
* Large forms can require substantial correction.

### 🖆 Hybrid Validation

Many applications combine these strategies:

* Validate on submit initially.
* Mark fields as touched.
* Revalidate fields on change after they have been touched.
* Validate on blur when useful.

This provides feedback without immediately overwhelming users.

# 🗁 Touched and Dirty State in Validation

Touched and dirty state help determine when validation messages should appear.

**Touched**

A field has been interacted with, commonly by focusing and leaving it.

**Dirty**

A field's current value differs from its initial value.

Example:

```tsx
import { useState } from "react";

function EmailField() {
  const [email, setEmail] = useState("");
  const [touched, setTouched] = useState(false);

  const error =
    !email.trim()
      ? "Email is required."
      : !/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email)
        ? "Enter a valid email."
        : "";

  const showError = touched && Boolean(error);

  return (
    <div>
      <label htmlFor="email">Email</label>

      <input
        id="email"
        type="email"
        value={email}
        onChange={(event) => setEmail(event.target.value)}
        onBlur={() => setTouched(true)}
        aria-invalid={showError}
        aria-describedby={showError ? "email-error" : undefined}
      />

      {showError && (
        <p id="email-error">{error}</p>
      )}
    </div>
  );
}
```

For a complete form, touched state is usually maintained per field.

Dirty state is useful for:

* Showing unsaved-change indicators.
* Enabling or disabling save buttons.
* Preventing unnecessary updates.
* Confirming navigation away from modified forms.

# 🗁 Cross-Field Validation

Some validation rules depend on multiple fields.

Password confirmation is a common example.

```tsx
function validatePasswords(password: string, confirmPassword: string) {
  if (!password) {
    return "Password is required.";
  }

  if (!confirmPassword) {
    return "Please confirm your password.";
  }

  if (password !== confirmPassword) {
    return "Passwords do not match.";
  }

  return "";
}
```

Other examples include:

* Start date must be earlier than end date.
* Minimum order quantity must not exceed maximum quantity.
* A delivery address is required when delivery is selected.
* A payment reference is required for a particular payment method.

Cross-field validation should run whenever a relevant dependency changes and during submission.

# 🗁 Asynchronous Validation

Some validation rules require communication with a server.

Examples:

* Checking username availability.
* Checking whether an invitation code is valid.
* Verifying a discount code.
* Checking whether a particular resource can be reserved.

Example:

```tsx
async function checkUsernameAvailability(username: string) {
  const response = await fetch(
    `/api/usernames/availability?username=${encodeURIComponent(username)}`
  );

  if (!response.ok) {
    throw new Error("Unable to check username availability.");
  }

  const result: { available: boolean } = await response.json();

  return result.available;
}
```

A React component can call this function when appropriate.

```tsx
import { useState } from "react";

function UsernameField() {
  const [username, setUsername] = useState("");
  const [message, setMessage] = useState("");

  async function handleCheck() {
    if (!username.trim()) {
      setMessage("Username is required.");
      return;
    }

    setMessage("Checking availability...");

    try {
      const available = await checkUsernameAvailability(username);

      setMessage(
        available
          ? "Username is available."
          : "Username is already taken."
      );
    } catch {
      setMessage("Unable to verify username.");
    }
  }

  return (
    <div>
      <label htmlFor="username">Username</label>

      <input
        id="username"
        value={username}
        onChange={(event) => setUsername(event.target.value)}
      />

      <button type="button" onClick={handleCheck}>
        Check Availability
      </button>

      <p role="status">{message}</p>
    </div>
  );
}
```

Production asynchronous validation should also account for:

* Debouncing frequent requests.
* Cancelling outdated requests.
* Avoiding race conditions.
* Handling network failures.
* Rechecking critical rules during final submission.

A previous response must not overwrite a newer result for a different input value.

# 🗁 Custom Validation with setCustomValidity

The Constraint Validation API can support application-specific rules.

```html
<form id="password-form">
  <label for="password">Password</label>

  <input
    id="password"
    name="password"
    type="password"
    minlength="8"
    required
  />

  <button type="submit">Submit</button>
</form>
```

JavaScript:

```javascript
const passwordInput = document.querySelector("#password");

passwordInput.addEventListener("input", () => {
  if (passwordInput.value.includes(" ")) {
    passwordInput.setCustomValidity(
      "Password cannot contain spaces."
    );
  } else {
    passwordInput.setCustomValidity("");
  }
});
```

The custom message must be cleared when the input becomes valid.

Otherwise, the browser continues to treat the field as invalid.

# 🗁 Custom Error Messages and Accessibility

Validation feedback should be understandable and accessible.

A good error message should:

* Identify the affected field.
* Explain what is wrong.
* Describe how to correct it.
* Be associated with the relevant input.
* Be available to assistive technologies.

Example:

```tsx
<label htmlFor="email">Email Address</label>

<input
  id="email"
  type="email"
  aria-invalid="true"
  aria-describedby="email-error"
/>

<p id="email-error">
  Enter an email address in the format name@example.com.
</p>
```

Important accessibility attributes:

| Attribute | Purpose |
| --- | --- |
| `aria-invalid` | Indicates that the current value is invalid |
| `aria-describedby` | Associates an input with descriptive or error text |
| `aria-errormessage` | References an element containing the error message |
| `aria-live` | Announces dynamic content changes |
| `role="alert"` | Identifies important content that should be announced promptly |

Avoid announcing every minor keystroke as an urgent alert. Use live announcements carefully so they do not overwhelm screen-reader users.

For forms with many errors, consider displaying an error summary near the beginning of the form and linking each error to its corresponding field.

# 🗁 Schema-Based Validation

As forms grow, writing individual validation functions can become difficult to maintain.

Schema validation libraries allow developers to define validation rules in a reusable structure.

Popular libraries include:

* Zod.
* Yup.
* Valibot.
* Joi.

Example using Zod:

```typescript
import { z } from "zod";

const registrationSchema = z.object({
  name: z.string().trim().min(1, "Name is required."),

  email: z
    .string()
    .email("Enter a valid email address."),

  password: z
    .string()
    .min(8, "Password must contain at least 8 characters."),

  confirmPassword: z.string()
}).refine(
  (data) => data.password === data.confirmPassword,
  {
    message: "Passwords do not match.",
    path: ["confirmPassword"]
  }
);
```

Validate data:

```typescript
const result = registrationSchema.safeParse({
  name: "Muhammad",
  email: "user@example.com",
  password: "secure123",
  confirmPassword: "secure123"
});

if (result.success) {
  console.log("Valid data:", result.data);
} else {
  console.log("Validation errors:", result.error.issues);
}
```

`safeParse()` returns a result object instead of throwing an exception for ordinary validation failures.

Schema validation is especially useful when:

* Several forms share validation rules.
* Forms contain nested objects.
* Cross-field rules are required.
* TypeScript types should be inferred from validation schemas.
* Frontend and backend validation should share a common definition.

Schema validation is covered in greater detail in the next document.

# 🗁 Validation with React Form Libraries

React form libraries provide reusable tools for managing values, errors, touched state, and submission.

Popular options include:

* React Hook Form.
* Formik.
* TanStack Form.

These libraries reduce the amount of manual form-management code.

Example using React Hook Form:

```tsx
import { useForm } from "react-hook-form";

type LoginData = {
  email: string;
  password: string;
};

function LoginForm() {
  const {
    register,
    handleSubmit,
    formState: { errors }
  } = useForm<LoginData>();

  function onSubmit(data: LoginData) {
    console.log(data);
  }

  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      <label htmlFor="email">Email</label>

      <input
        id="email"
        type="email"
        {...register("email", {
          required: "Email is required.",
          pattern: {
            value: /^[^\s@]+@[^\s@]+\.[^\s@]+$/,
            message: "Enter a valid email."
          }
        })}
      />

      {errors.email && (
        <p>{errors.email.message}</p>
      )}

      <label htmlFor="password">Password</label>

      <input
        id="password"
        type="password"
        {...register("password", {
          required: "Password is required.",
          minLength: {
            value: 8,
            message: "Password must contain at least 8 characters."
          }
        })}
      />

      {errors.password && (
        <p>{errors.password.message}</p>
      )}

      <button type="submit">Login</button>
    </form>
  );
}
```

The library handles much of the registration, validation, and submission workflow.

More advanced integrations with schema validation are covered in the schema validation document.

# 🗁 Validation and Security

Validation is an important part of secure application development, but it is only one layer of protection.

### 🖆 Always Validate on the Server

Never assume data received from a browser is valid.

An attacker can:

* Disable JavaScript.
* Modify HTML attributes.
* Change request payloads.
* Submit requests directly through scripts.
* Bypass the application's frontend entirely.

The backend must enforce all important validation and business rules.

### 🖆 Use Appropriate Output Encoding

Valid input can still contain characters that need safe handling when displayed.

Escape or encode untrusted values according to their output context to prevent injection vulnerabilities.

### 🖆 Prevent SQL Injection

Do not construct SQL queries by concatenating untrusted input.

Use parameterized queries or an ORM that safely binds values.

### 🖆 Protect State-Changing Requests

Use appropriate CSRF protections for cookie-authenticated applications, such as anti-CSRF tokens and suitable cookie policies.

### 🖆 Validate Uploaded Files

Do not trust:

* File extensions.
* Client-provided MIME types.
* The HTML `accept` attribute.
* User-provided filenames.

Validate file size, actual file content, allowed formats, storage location, and access permissions on the server.

### 🖆 Avoid Sensitive Data in URLs

GET requests commonly place submitted values in query strings.

Do not send passwords, authentication tokens, or other sensitive values through query parameters.

Use HTTPS and appropriate request methods and authentication protections.

# 🗁 Common Form Validation Mistakes

### 🖆 Relying Only on Client-Side Validation

Frontend validation can be bypassed.

Always validate important data on the backend.

### 🖆 Showing Errors Too Early

Displaying errors before users interact with a field can create a frustrating experience.

Use touched state, blur validation, or submission-based validation where appropriate.

### 🖆 Using the Same Error for Every Failure

A useful message explains what needs to change.

Avoid vague messages such as:

```text
Invalid input.
```

Prefer:

```text
Password must contain at least 8 characters.
```

### 🖆 Duplicating Validation Rules

Maintaining separate, inconsistent rules across several components can lead to bugs.

Centralize validation logic or use shared schemas where appropriate.

### 🖆 Validating Only Individual Fields

Some business rules depend on multiple values.

Validate relationships between fields, such as password confirmation and date ranges.

### 🖆 Forgetting Server Errors

A value can pass frontend validation but still be rejected by the backend.

Display server-side validation errors clearly and associate them with the appropriate fields.

### 🖆 Ignoring Accessibility

Validation messages should be connected to their inputs and available to keyboard and screen-reader users.

### 🖆 Treating Regular Expressions as Complete Validation

A regular expression can check a particular format, but it cannot establish whether an email exists, a username is available, or a business operation is permitted.

Use server-side checks when external facts or business rules must be verified.

# 🗁 Form Validation Best Practices

* Use HTML validation attributes for straightforward constraints.
* Implement custom validation for application-specific rules.
* Always validate submitted data on the backend.
* Centralize validation logic as forms become more complex.
* Use clear, actionable error messages.
* Choose validation timing carefully.
* Track touched state when appropriate.
* Validate relationships between dependent fields.
* Handle asynchronous validation and race conditions.
* Use schema validation for complex forms.
* Associate error messages with their fields.
* Provide keyboard-accessible feedback.
* Do not rely only on color to communicate errors.
* Preserve valid user input when submission fails.
* Display server-side validation errors.
* Validate files on the server.
* Avoid placing sensitive information in query strings.

# 🗁 Practical Exercises

### 🖆 Exercise: Build an HTML5 Validated Registration Form

Create a registration form containing:

* Username.
* Email.
* Password.
* Age.
* Website.

Requirements:

* Use `required`.
* Use `type`.
* Use `minlength` and `maxlength`.
* Use `min` and `max`.
* Use `pattern` where appropriate.
* Test the browser's native validation messages.

### 🖆 Exercise: Build a JavaScript Validation Utility

Create reusable functions for:

* Required values.
* Email format.
* Password length.
* Password confirmation.
* Numeric ranges.
* URL format.

Requirements:

* Return meaningful error messages.
* Return an empty string or another clearly defined success result for valid values.
* Test valid and invalid inputs.
* Keep validation logic independent of the DOM.

### 🖆 Exercise: Build a React Registration Form

Create a controlled registration form.

Requirements:

* Store field values in React state.
* Store validation errors separately.
* Validate on submission.
* Display field-level errors.
* Use `aria-invalid` and `aria-describedby`.
* Prevent invalid submission.

### 🖆 Exercise: Implement Hybrid Validation

Improve the registration form.

Requirements:

* Validate on submit initially.
* Track touched fields.
* Revalidate touched fields when their values change.
* Avoid displaying errors before interaction.
* Preserve user-entered values after failed submission.

### 🖆 Exercise: Implement Cross-Field Validation

Create a booking form.

Requirements:

* Start date.
* End date.
* Number of guests.

Validation rules:

* Start date must not be in the past.
* End date must be later than the start date.
* Number of guests must be at least one.
* Validate dependent fields whenever relevant values change.

### 🖆 Exercise: Implement Asynchronous Validation

Create a username availability checker.

Requirements:

* Accept a username.
* Validate its basic format locally.
* Check availability through an API.
* Display loading, available, and unavailable states.
* Handle network errors.
* Prevent outdated responses from replacing newer results.

### 🖆 Exercise: Integrate a Validation Library

Use Zod with React Hook Form.

Requirements:

* Define a registration schema.
* Validate email and password.
* Confirm password equality.
* Display schema errors.
* Infer TypeScript types from the schema.
* Prevent invalid submission.

# 🗁 Key Takeaways

* Form validation ensures that user input meets expected requirements.
* Client-side validation improves user experience.
* Server-side validation enforces data integrity and business rules.
* HTML provides built-in validation through attributes such as `required`, `type`, `min`, `max`, `minlength`, `maxlength`, and `pattern`.
* The Constraint Validation API provides methods such as `checkValidity()`, `reportValidity()`, and `setCustomValidity()`.
* JavaScript supports custom and cross-field validation.
* React applications commonly manage validation errors through state.
* Validation can run on change, blur, submission, or a combination of these strategies.
* Touched and dirty state help determine when feedback should appear.
* Asynchronous validation requires careful handling of network requests and outdated responses.
* Schema libraries such as Zod provide structured validation.
* Form libraries simplify complex validation workflows.
* Accessible error messages should be associated with their corresponding inputs.
* Validation is one part of application security, not a replacement for secure backend design.
* Every important rule must be enforced on the server.

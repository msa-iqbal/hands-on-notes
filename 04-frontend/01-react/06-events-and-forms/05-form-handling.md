# Form Handling

Form handling is the process of collecting, validating, managing, and submitting user input in an application.

In React, forms are commonly used for:

* User registration and login.
* Contact forms.
* Search interfaces.
* Profile updates.
* Payment information.
* File uploads.
* Settings and configuration.
* Data creation and editing.

Effective form handling involves more than reading input values. A complete form workflow must manage input data, validation, submission, loading states, server responses, errors, and successful completion.

# 🗁 Form Handling Workflow

A typical React form follows this lifecycle:

```text
User enters information
          |
          v
Form values are collected
          |
          v
Client-side validation
          |
          v
Is the form valid?
      /       \
    No         Yes
    |           |
    v           v
Show errors   Submit data
                |
                v
          Show loading state
                |
                v
          Send request
                |
                v
          Receive response
                |
          +-----+-----+
          |           |
        Success      Error
          |           |
          v           v
      Show result  Show error
          |
          v
      Reset form
      if appropriate
```

# 🗁 Basic Form Structure

A React form uses the standard HTML `form` element.

The `onSubmit` event handles form submission.

```jsx
function ContactForm() {
  function handleSubmit(event) {
    event.preventDefault();

    console.log("Form submitted");
  }

  return (
    <form onSubmit={handleSubmit}>
      <label htmlFor="name">
        Name
      </label>

      <input
        id="name"
        name="name"
        type="text"
      />

      <button type="submit">
        Submit
      </button>
    </form>
  );
}

export default ContactForm;
```

Important concepts:

* `onSubmit` handles form submission.
* `event.preventDefault()` prevents the browser's default page navigation.
* `name` identifies the field when collecting form data.
* `type="submit"` makes the button submit the form.
* `htmlFor` connects a label to its corresponding input.

Using a form's submit event is preferable to handling submission only through a button's click event. It also supports keyboard-based submission.

# 🗁 Controlled Form Handling

Controlled forms use React state as the source of truth for input values.

Every input receives a `value` or `checked` prop and updates the corresponding state through an event handler.

```jsx
import { useState } from "react";

function ContactForm() {
  const [form, setForm] = useState({
    name: "",
    email: "",
    message: "",
  });

  function handleChange(event) {
    const { name, value } = event.target;

    setForm((previousForm) => ({
      ...previousForm,
      [name]: value,
    }));
  }

  function handleSubmit(event) {
    event.preventDefault();

    console.log(form);
  }

  return (
    <form onSubmit={handleSubmit}>
      <input
        name="name"
        value={form.name}
        onChange={handleChange}
        placeholder="Name"
      />

      <input
        name="email"
        type="email"
        value={form.email}
        onChange={handleChange}
        placeholder="Email"
      />

      <textarea
        name="message"
        value={form.message}
        onChange={handleChange}
        placeholder="Message"
      />

      <button type="submit">
        Send
      </button>
    </form>
  );
}
```

This pattern is useful when form values must be available throughout the component lifecycle.

For example, you can use the current state to:

* Display character counts.
* Validate fields as users type.
* Enable or disable buttons.
* Show conditional fields.
* Calculate derived values.

# 🗁 Handling Multiple Input Types

A form can contain different input types, and each type has its own value representation.

**Text inputs**

```jsx
<input
  name="username"
  type="text"
  value={form.username}
  onChange={handleChange}
/>
```

The value is a string.

**Email inputs**

```jsx
<input
  name="email"
  type="email"
  value={form.email}
  onChange={handleChange}
/>
```

The value is also a string. The browser can provide basic email-format validation.

**Number inputs**

```jsx
<input
  name="age"
  type="number"
  value={form.age}
  onChange={handleChange}
/>
```

The DOM input value is still a string. Convert it when numeric calculations are required.

```javascript
const age = Number(form.age);
```

**Checkboxes**

```jsx
<input
  name="newsletter"
  type="checkbox"
  checked={form.newsletter}
  onChange={(event) => {
    setForm((previousForm) => ({
      ...previousForm,
      newsletter: event.target.checked,
    }));
  }}
/>
```

Checkboxes use the `checked` property, which is a boolean.

**Select elements**

```jsx
<select
  name="role"
  value={form.role}
  onChange={handleChange}
>
  <option value="">Select a role</option>
  <option value="developer">Developer</option>
  <option value="designer">Designer</option>
</select>
```

The selected option is represented by a string unless you explicitly convert it.

**Radio buttons**

```jsx
<label>
  <input
    type="radio"
    name="accountType"
    value="personal"
    checked={form.accountType === "personal"}
    onChange={handleChange}
  />
  Personal
</label>

<label>
  <input
    type="radio"
    name="accountType"
    value="business"
    checked={form.accountType === "business"}
    onChange={handleChange}
  />
  Business
</label>
```

Radio buttons in the same group share a name. The state stores the selected value.

# 🗁 Form State Architecture

A form's state should represent the information needed to operate the form.

For a simple registration form:

```jsx
const initialForm = {
  name: "",
  email: "",
  password: "",
  confirmPassword: "",
  role: "",
  acceptTerms: false,
};
```

You can maintain the complete form in one state object:

```jsx
const [form, setForm] = useState(initialForm);
```

A shared change handler can update most input types:

```jsx
function handleChange(event) {
  const { name, value, type, checked } = event.target;

  setForm((previousForm) => ({
    ...previousForm,
    [name]: type === "checkbox" ? checked : value,
  }));
}
```

For a checkbox, the handler stores `checked` instead of `value`.

This keeps the state structure consistent.

**Separate form data from form status**

Do not place every form-related value into the same object without a reason.

For example:

```jsx
const [form, setForm] = useState(initialForm);

const [errors, setErrors] = useState({});

const [status, setStatus] = useState("idle");
```

The responsibilities are:

| State | Responsibility |
| --- | --- |
| `form` | User-entered information |
| `errors` | Validation messages |
| `status` | Submission lifecycle |

This separation makes the form easier to maintain.

# 🗁 Form Validation

Validation checks whether user input satisfies the application's requirements.

There are two common validation layers:

* Client-side validation.
* Server-side validation.

Client-side validation improves usability. Server-side validation enforces rules at the API or backend boundary.

Never rely exclusively on browser-side validation for data integrity or security.

**Required field validation**

```jsx
function validateForm(form) {
  const errors = {};

  if (!form.name.trim()) {
    errors.name = "Name is required";
  }

  if (!form.email.trim()) {
    errors.email = "Email is required";
  }

  if (!form.password) {
    errors.password = "Password is required";
  }

  return errors;
}
```

The function returns an object containing validation errors.

If the object is empty, no validation errors were found.

**Email validation**

```jsx
function isValidEmail(email) {
  return /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email);
}
```

Use this as a basic client-side format check, not as proof that an email address exists or can receive messages.

**Password validation**

```jsx
function validatePassword(password) {
  return password.length >= 8;
}
```

**Password confirmation**

```jsx
if (form.password !== form.confirmPassword) {
  errors.confirmPassword = "Passwords do not match";
}
```

**Complete validation function**

```jsx
function validateForm(form) {
  const errors = {};

  if (!form.name.trim()) {
    errors.name = "Name is required";
  }

  if (!form.email.trim()) {
    errors.email = "Email is required";
  } else if (!isValidEmail(form.email)) {
    errors.email = "Enter a valid email address";
  }

  if (form.password.length < 8) {
    errors.password = "Password must contain at least 8 characters";
  }

  if (form.password !== form.confirmPassword) {
    errors.confirmPassword = "Passwords do not match";
  }

  if (!form.role) {
    errors.role = "Select an account type";
  }

  if (!form.acceptTerms) {
    errors.acceptTerms = "You must accept the terms";
  }

  return errors;
}
```

# 🗁 Displaying Validation Errors

Validation errors should appear close to their corresponding fields.

```jsx
function NameField({ value, onChange, error }) {
  return (
    <div>
      <label htmlFor="name">
        Name
      </label>

      <input
        id="name"
        name="name"
        value={value}
        onChange={onChange}
        aria-invalid={Boolean(error)}
        aria-describedby={error ? "name-error" : undefined}
      />

      {error && (
        <p id="name-error" role="alert">
          {error}
        </p>
      )}
    </div>
  );
}
```

Important accessibility attributes:

* `aria-invalid` communicates whether the field contains invalid input.
* `aria-describedby` associates the field with its error message.
* `role="alert"` announces important dynamically displayed feedback to assistive technologies.

Avoid relying exclusively on color to communicate validation status.

# 🗁 Complete Form Validation Example

The following example combines controlled state, shared input handling, validation, error messages, and submission.

```jsx
import { useState } from "react";

const initialForm = {
  name: "",
  email: "",
  password: "",
  confirmPassword: "",
};

function validateForm(form) {
  const errors = {};

  if (!form.name.trim()) {
    errors.name = "Name is required";
  }

  if (!form.email.trim()) {
    errors.email = "Email is required";
  } else if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(form.email)) {
    errors.email = "Enter a valid email";
  }

  if (form.password.length < 8) {
    errors.password = "Password must be at least 8 characters";
  }

  if (form.password !== form.confirmPassword) {
    errors.confirmPassword = "Passwords do not match";
  }

  return errors;
}

function RegistrationForm() {
  const [form, setForm] = useState(initialForm);
  const [errors, setErrors] = useState({});
  const [success, setSuccess] = useState(false);

  function handleChange(event) {
    const { name, value } = event.target;

    setForm((previousForm) => ({
      ...previousForm,
      [name]: value,
    }));

    setSuccess(false);
  }

  function handleSubmit(event) {
    event.preventDefault();

    const validationErrors = validateForm(form);

    setErrors(validationErrors);

    if (Object.keys(validationErrors).length > 0) {
      setSuccess(false);
      return;
    }

    console.log("Registration data:", form);

    setSuccess(true);
  }

  return (
    <form onSubmit={handleSubmit} noValidate>
      <div>
        <label htmlFor="name">Name</label>

        <input
          id="name"
          name="name"
          value={form.name}
          onChange={handleChange}
          aria-invalid={Boolean(errors.name)}
          aria-describedby={errors.name ? "name-error" : undefined}
        />

        {errors.name && (
          <p id="name-error" role="alert">
            {errors.name}
          </p>
        )}
      </div>

      <div>
        <label htmlFor="email">Email</label>

        <input
          id="email"
          name="email"
          type="email"
          value={form.email}
          onChange={handleChange}
          aria-invalid={Boolean(errors.email)}
          aria-describedby={errors.email ? "email-error" : undefined}
        />

        {errors.email && (
          <p id="email-error" role="alert">
            {errors.email}
          </p>
        )}
      </div>

      <div>
        <label htmlFor="password">Password</label>

        <input
          id="password"
          name="password"
          type="password"
          value={form.password}
          onChange={handleChange}
          aria-invalid={Boolean(errors.password)}
          aria-describedby={errors.password ? "password-error" : undefined}
        />

        {errors.password && (
          <p id="password-error" role="alert">
            {errors.password}
          </p>
        )}
      </div>

      <div>
        <label htmlFor="confirmPassword">
          Confirm Password
        </label>

        <input
          id="confirmPassword"
          name="confirmPassword"
          type="password"
          value={form.confirmPassword}
          onChange={handleChange}
          aria-invalid={Boolean(errors.confirmPassword)}
          aria-describedby={
            errors.confirmPassword ? "confirmPassword-error" : undefined
          }
        />

        {errors.confirmPassword && (
          <p id="confirmPassword-error" role="alert">
            {errors.confirmPassword}
          </p>
        )}
      </div>

      <button type="submit">
        Register
      </button>

      {success && (
        <p role="status">
          Registration form is valid.
        </p>
      )}
    </form>
  );
}

export default RegistrationForm;
```

The `noValidate` attribute disables the browser's automatic form-validation UI so the example can demonstrate custom validation. It does not remove the need for server-side validation.

# 🗁 Form Submission

Form submission usually involves sending collected data to an API.

A basic asynchronous submission handler:

```jsx
async function handleSubmit(event) {
  event.preventDefault();

  const response = await fetch("/api/users", {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
    },
    body: JSON.stringify(form),
  });

  const result = await response.json();

  console.log(result);
}
```

This sends JSON to the API endpoint.

For production applications, submission logic should also handle loading states, unsuccessful HTTP responses, network errors, and server validation errors.

Remember that `fetch()` does not reject its promise merely because the server responds with an HTTP error status such as `400` or `500`. Check `response.ok`.

# 🗁 Managing Submission States

A form submission is asynchronous. Users should receive feedback while a request is being processed.

A useful submission lifecycle is:

| Status | Meaning |
| --- | --- |
| `idle` | No submission is in progress |
| `submitting` | Request is being processed |
| `success` | Submission completed successfully |
| `error` | Submission failed |

Example:

```jsx
import { useState } from "react";

function ContactForm() {
  const [form, setForm] = useState({
    name: "",
    email: "",
  });

  const [status, setStatus] = useState("idle");
  const [error, setError] = useState("");

  function handleChange(event) {
    const { name, value } = event.target;

    setForm((previousForm) => ({
      ...previousForm,
      [name]: value,
    }));
  }

  async function handleSubmit(event) {
    event.preventDefault();

    setStatus("submitting");
    setError("");

    try {
      const response = await fetch("/api/contact", {
        method: "POST",
        headers: {
          "Content-Type": "application/json",
        },
        body: JSON.stringify(form),
      });

      if (!response.ok) {
        throw new Error("Unable to submit the form");
      }

      setStatus("success");
    } catch (error) {
      setStatus("error");
      setError(error.message);
    }
  }

  return (
    <form onSubmit={handleSubmit}>
      <input
        name="name"
        value={form.name}
        onChange={handleChange}
        placeholder="Name"
        required
      />

      <input
        name="email"
        type="email"
        value={form.email}
        onChange={handleChange}
        placeholder="Email"
        required
      />

      <button
        type="submit"
        disabled={status === "submitting"}
      >
        {status === "submitting" ? "Submitting..." : "Submit"}
      </button>

      {status === "success" && (
        <p role="status">Form submitted successfully.</p>
      )}

      {status === "error" && (
        <p role="alert">{error}</p>
      )}
    </form>
  );
}
```

Disabling the submit button during submission helps prevent accidental repeated submissions from the interface. The backend should still enforce appropriate duplicate-submission or idempotency behavior where necessary.

# 🗁 Handling Server Validation Errors

Client-side validation cannot guarantee that submitted information will be accepted.

The server may reject data because:

* An email address is already registered.
* A username is unavailable.
* A resource no longer exists.
* A business rule is violated.
* The user's session has expired.
* The submitted data is invalid.

A typical API response might contain:

```json
{
  "message": "Validation failed",
  "errors": {
    "email": "Email is already registered",
    "username": "Username is unavailable"
  }
}
```

You can map server errors into React state:

```jsx
const [errors, setErrors] = useState({});

async function handleSubmit(event) {
  event.preventDefault();

  setErrors({});

  try {
    const response = await fetch("/api/register", {
      method: "POST",
      headers: {
        "Content-Type": "application/json",
      },
      body: JSON.stringify(form),
    });

    const result = await response.json();

    if (!response.ok) {
      if (result.errors) {
        setErrors(result.errors);
      } else {
        setErrors({
          form: result.message || "Submission failed",
        });
      }

      return;
    }

    console.log("Registration successful");
  } catch {
    setErrors({
      form: "Network error. Please try again.",
    });
  }
}
```

Display a field-level error:

```jsx
{errors.email && (
  <p role="alert">
    {errors.email}
  </p>
)}
```

Display a form-level error:

```jsx
{errors.form && (
  <p role="alert">
    {errors.form}
  </p>
)}
```

The exact response structure depends on the backend API contract.

# 🗁 Resetting Form State

For controlled forms, resetting the DOM alone is not enough because React state remains the source of truth.

Reset the React state explicitly:

```jsx
const initialForm = {
  name: "",
  email: "",
};

const [form, setForm] = useState(initialForm);

function handleReset() {
  setForm(initialForm);
}
```

A complete reset may also clear errors and submission feedback:

```jsx
function resetForm() {
  setForm(initialForm);
  setErrors({});
  setStatus("idle");
  setError("");
}
```

For uncontrolled forms, native `form.reset()` restores DOM controls to their initial default values.

When a form mixes controlled and uncontrolled fields, reset each ownership system appropriately.

# 🗁 FormData for Uncontrolled Submission

Not every React form needs controlled state.

For forms that only need values at submission time, `FormData` is often sufficient.

```jsx
function ContactForm() {
  async function handleSubmit(event) {
    event.preventDefault();

    const formData = new FormData(event.currentTarget);

    const payload = {
      name: formData.get("name"),
      email: formData.get("email"),
      message: formData.get("message"),
    };

    console.log(payload);
  }

  return (
    <form onSubmit={handleSubmit}>
      <input
        name="name"
        placeholder="Name"
        required
      />

      <input
        name="email"
        type="email"
        placeholder="Email"
        required
      />

      <textarea
        name="message"
        placeholder="Message"
        required
      />

      <button type="submit">
        Send
      </button>
    </form>
  );
}
```

This approach avoids maintaining a separate React state value for every input.

# 🗁 Handling File Uploads

File uploads require special handling because file inputs expose selected files through the `files` property.

A `FormData` object can include files directly.

```jsx
function FileUploadForm() {
  async function handleSubmit(event) {
    event.preventDefault();

    const formData = new FormData(event.currentTarget);

    try {
      const response = await fetch("/api/upload", {
        method: "POST",
        body: formData,
      });

      if (!response.ok) {
        throw new Error("File upload failed");
      }

      console.log("Upload successful");
    } catch (error) {
      console.error(error);
    }
  }

  return (
    <form onSubmit={handleSubmit}>
      <input
        type="file"
        name="files"
        multiple
        accept="image/*"
      />

      <button type="submit">
        Upload Files
      </button>
    </form>
  );
}
```

Important details:

* `FormData` can contain text fields and files.
* Use `multiple` when selecting more than one file.
* The backend must support the corresponding multipart request.
* Do not manually set the `Content-Type` header to `multipart/form-data` when using browser `FormData` with `fetch()`. The browser must generate the multipart boundary.

# 🗁 Form Handling with Validation Libraries

As forms become larger, manual state and validation management can become repetitive.

Form libraries provide abstractions for:

* Field registration.
* Form state.
* Validation.
* Error handling.
* Submission.
* Reset behavior.
* Field-level subscriptions.

Common libraries include:

| Library | Main purpose |
| --- | --- |
| React Hook Form | Efficient form state and validation management |
| Formik | Form state, validation, and submission |
| Zod | Schema-based data validation |
| Yup | Schema-based validation |
| Valibot | Modular schema validation |

These tools have different responsibilities.

For example, React Hook Form manages form interactions, while Zod defines validation schemas. They can be integrated to provide a structured form workflow.

A simple Zod schema:

```jsx
import { z } from "zod";

const registrationSchema = z.object({
  name: z.string().min(1, "Name is required"),
  email: z.email("Enter a valid email"),
  password: z.string().min(8, "Password must be at least 8 characters"),
});
```

Validate submitted data:

```jsx
const result = registrationSchema.safeParse(form);

if (!result.success) {
  console.log(result.error.issues);
} else {
  console.log(result.data);
}
```

The schema defines the data requirements independently of the UI.

This separation is useful when validation rules are shared between multiple forms or application layers.

# 🗁 Form Handling Architecture

In larger applications, form handling should have clear responsibilities.

A practical structure might look like this:

```text
src/
├── features/
│   └── registration/
│       ├── components/
│       │   ├── RegistrationForm.jsx
│       │   └── RegistrationFields.jsx
│       │
│       ├── schemas/
│       │   └── registration.schema.js
│       │
│       ├── services/
│       │   └── registration.service.js
│       │
│       └── utils/
│           └── registration.validation.js
│
└── shared/
    └── components/
        └── FormField.jsx
```

Possible responsibilities:

* `RegistrationForm.jsx`: form state and submission lifecycle.
* `RegistrationFields.jsx`: input rendering.
* `registration.schema.js`: validation rules.
* `registration.service.js`: API communication.
* `registration.validation.js`: additional validation helpers.
* `FormField.jsx`: reusable field presentation.

This is an example architecture, not a mandatory folder structure.

Keep the architecture proportional to the complexity of the form.

# 🗁 Accessibility Best Practices

Accessible forms should be usable through keyboards, screen readers, and other assistive technologies.

Important practices:

* Give every input an associated label.
* Use meaningful field names.
* Group related controls with `fieldset` and `legend`.
* Use appropriate input types.
* Associate error messages with their fields.
* Set `aria-invalid` when a field is invalid.
* Provide clear success and failure feedback.
* Preserve keyboard navigation.
* Avoid relying only on placeholder text as a label.
* Move focus appropriately when submission fails, especially in long forms.

Example:

```jsx
<fieldset>
  <legend>Account Type</legend>

  <label>
    <input
      type="radio"
      name="accountType"
      value="personal"
    />
    Personal
  </label>

  <label>
    <input
      type="radio"
      name="accountType"
      value="business"
    />
    Business
  </label>
</fieldset>
```

# 🗁 Common Form Handling Mistakes

| Mistake | Problem | Better approach |
| --- | --- | --- |
| Missing `event.preventDefault()` | Browser performs normal navigation | Prevent default when handling submission in React |
| Using click events instead of form submission | Keyboard submission may be missed | Use `onSubmit` |
| Missing input names | FormData cannot retrieve expected fields | Add `name` attributes |
| Not validating on the server | Invalid data can reach backend logic | Validate at the API boundary |
| Ignoring loading states | Users may submit repeatedly | Track submission status |
| Ignoring API errors | Failed submissions appear successful | Check `response.ok` and handle errors |
| Resetting only DOM values in controlled forms | React state remains unchanged | Reset React state |
| Storing derived values unnecessarily | State becomes harder to synchronize | Calculate derived values |
| Manually setting multipart Content-Type | Multipart boundary may be missing | Let the browser set it |
| Showing errors without field associations | Accessibility suffers | Use labels and `aria-describedby` |

# 🗁 Best Practices

* Use semantic HTML forms.
* Handle submission through `onSubmit`.
* Choose controlled or uncontrolled inputs according to the requirements.
* Keep form data separate from submission status and validation errors.
* Use reusable validation functions or schemas.
* Provide immediate and understandable feedback.
* Validate data on both client and server.
* Handle loading, success, and error states.
* Prevent accidental duplicate submissions.
* Use `FormData` for native form collection and file uploads.
* Keep API communication separate from presentation when the form becomes complex.
* Make forms accessible and keyboard-friendly.
* Reset form state intentionally after successful submission.

# 🗁 Practice Exercises

**Exercise: Login Form**

Build a login form containing:

* Email.
* Password.
* Remember me checkbox.

Requirements:

* Validate required fields.
* Validate email format.
* Display field-level errors.
* Display a loading state.
* Handle API success and failure responses.

**Exercise: Registration Form**

Build a complete registration form containing:

* Full name.
* Email.
* Password.
* Confirm password.
* Account type.
* Terms acceptance.

Requirements:

* Use controlled inputs.
* Implement reusable validation.
* Display server validation errors.
* Reset the form after successful registration.

**Exercise: Contact Form**

Build an uncontrolled contact form using `FormData`.

Requirements:

* Name.
* Email.
* Subject.
* Message.
* Native browser validation.
* Display submitted information.

**Exercise: Profile Update Form**

Build a profile editing form containing:

* Name.
* Email.
* Bio.
* Profile picture.

Requirements:

* Initialize fields with existing user information.
* Validate input.
* Upload the profile picture.
* Handle loading and error states.
* Reset to the original values.

**Exercise: Reusable Form Field**

Create a reusable `FormField` component that supports:

* Label.
* Input type.
* Value.
* Change handler.
* Placeholder.
* Required state.
* Error message.
* Accessibility attributes.

Use it in multiple forms.

# 🗁 Key Takeaways

* Form handling includes collecting, validating, submitting, and managing user input.
* React supports both controlled and uncontrolled form strategies.
* Controlled forms use React state as their source of truth.
* Uncontrolled forms rely on DOM values and APIs such as `FormData`.
* Client-side validation improves usability.
* Server-side validation enforces data integrity.
* Submission states provide feedback during asynchronous operations.
* Server errors should be mapped into useful field-level or form-level messages.
* Form libraries can simplify complex validation and state management.
* Accessible forms require proper labels, error associations, and keyboard support.
* A well-designed form separates data, validation, submission, and presentation responsibilities.

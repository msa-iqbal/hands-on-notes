# Add Form Validation

Form validation ensures that user-submitted information meets the application's expected format and business rules before it is processed.

Frontend validation improves usability by providing immediate feedback. Backend validation remains essential because frontend validation can be bypassed.

Common validation requirements include:

* Required fields.
* Email format.
* Minimum and maximum length.
* Password strength.
* Password confirmation.
* Numeric ranges.
* Phone number format.
* Conditional validation.
* Custom business rules.
* Server-side validation errors.

This recipe demonstrates how to implement form validation in a React application using native HTML validation, custom validation logic, and React Hook Form with Zod.

# 🗁 Prerequisites

* A working React project.
* Basic knowledge of React components and hooks.
* Familiarity with JavaScript.
* Understanding of HTML forms and input elements.

# 🗁 Form Validation Workflow

```mermaid
flowchart TD
    A["User Enters Form Data"] --> B["Submit Form"]
    B --> C["Frontend Validation"]
    C --> D{"Valid?"}
    D -->|No| E["Display Validation Errors"]
    E --> A
    D -->|Yes| F["Send Request to Backend"]
    F --> G["Backend Validation"]
    G --> H{"Valid?"}
    H -->|No| I["Return Server Errors"]
    I --> E
    H -->|Yes| J["Process and Save Data"]
    J --> K["Return Success Response"]
    K --> L["Display Success Message"]
```

# 🗁 Understand Validation Approaches

React applications commonly use three approaches.

| Approach | Description | Suitable for |
|---|---|---|
| Native HTML validation | Browser-provided constraints | Simple forms |
| Custom React validation | Manually implemented validation logic | Small or specialized forms |
| Validation libraries | Reusable schemas and form state management | Medium and large applications |

Choose an approach based on form complexity, maintainability, accessibility, and testing requirements.

# 🗁 Native HTML Validation

HTML provides built-in validation attributes.

Example:

```jsx
function ContactForm() {
  function handleSubmit(event) {
    event.preventDefault();

    const formData = new FormData(event.currentTarget);

    console.log(Object.fromEntries(formData.entries()));
  }

  return (
    <form onSubmit={handleSubmit}>
      <div>
        <label htmlFor="name">Name</label>

        <input
          id="name"
          name="name"
          type="text"
          required
          minLength={3}
          maxLength={50}
        />
      </div>

      <div>
        <label htmlFor="email">Email</label>

        <input
          id="email"
          name="email"
          type="email"
          required
        />
      </div>

      <div>
        <label htmlFor="age">Age</label>

        <input
          id="age"
          name="age"
          type="number"
          min={18}
          max={100}
          required
        />
      </div>

      <button type="submit">Submit</button>
    </form>
  );
}

export default ContactForm;
```

Useful HTML validation attributes:

| Attribute | Purpose |
|---|---|
| `required` | Makes a field mandatory |
| `minLength` | Defines minimum text length |
| `maxLength` | Defines maximum text length |
| `min` | Defines minimum numeric or date value |
| `max` | Defines maximum numeric or date value |
| `pattern` | Defines a regular expression constraint |
| `type="email"` | Validates email input syntax |
| `type="url"` | Validates URL input syntax |
| `step` | Defines permitted numeric increments |

Native validation is convenient, but complex business rules require additional logic.

# 🗁 Implement Custom Validation

Create a validation function that checks the form values and returns an object containing validation errors.

```javascript
function validateForm(values) {
  const errors = {};

  if (!values.name.trim()) {
    errors.name = "Name is required.";
  } else if (values.name.trim().length < 3) {
    errors.name = "Name must contain at least 3 characters.";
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

export default validateForm;
```

The function returns an empty object when all fields pass validation.

# 🗁 Create a Form with Custom Validation

Create `src/components/RegisterForm.jsx`:

```jsx
import { useState } from "react";
import validateForm from "../utils/validateForm";

function RegisterForm() {
  const [values, setValues] = useState({
    name: "",
    email: "",
    password: "",
    confirmPassword: "",
  });

  const [errors, setErrors] = useState({});
  const [submitted, setSubmitted] = useState(false);

  function handleChange(event) {
    const { name, value } = event.target;

    setValues((previous) => ({
      ...previous,
      [name]: value,
    }));
  }

  async function handleSubmit(event) {
    event.preventDefault();

    const validationErrors = validateForm(values);

    setErrors(validationErrors);

    if (Object.keys(validationErrors).length > 0) {
      setSubmitted(false);
      return;
    }

    try {
      // Submit validated data to the backend.
      console.log("Form submitted:", values);

      setSubmitted(true);
    } catch {
      setSubmitted(false);
    }
  }

  return (
    <form onSubmit={handleSubmit} noValidate>
      <div>
        <label htmlFor="name">Name</label>

        <input
          id="name"
          name="name"
          value={values.name}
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
          value={values.email}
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
          value={values.password}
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
        <label htmlFor="confirmPassword">Confirm Password</label>

        <input
          id="confirmPassword"
          name="confirmPassword"
          type="password"
          value={values.confirmPassword}
          onChange={handleChange}
          aria-invalid={Boolean(errors.confirmPassword)}
          aria-describedby={
            errors.confirmPassword ? "confirm-password-error" : undefined
          }
        />

        {errors.confirmPassword && (
          <p id="confirm-password-error" role="alert">
            {errors.confirmPassword}
          </p>
        )}
      </div>

      <button type="submit">Register</button>

      {submitted && (
        <p role="status">Registration form submitted successfully.</p>
      )}
    </form>
  );
}

export default RegisterForm;
```

The `noValidate` attribute disables automatic browser validation so that the custom validation function controls the validation process.

For production applications, replace the example `console.log` with an actual API request and handle backend validation errors.

# 🗁 Validate Fields While Typing

Validation can run when a user changes an input.

For example:

```jsx
function handleChange(event) {
  const { name, value } = event.target;

  const updatedValues = {
    ...values,
    [name]: value,
  };

  setValues(updatedValues);

  const validationErrors = validateForm(updatedValues);

  setErrors((previous) => ({
    ...previous,
    [name]: validationErrors[name],
  }));
}
```

This approach provides immediate feedback, but it can produce an inconsistent experience when validation depends on multiple fields.

For example, changing the password should also revalidate the password confirmation field.

For more complex forms, use a dedicated form library.

# 🗁 Install React Hook Form and Zod

React Hook Form manages form state and submission with minimal unnecessary re-rendering.

Zod provides schema-based validation.

Install both packages:

```bash
npm install react-hook-form zod @hookform/resolvers
```

Package responsibilities:

| Package | Responsibility |
|---|---|
| `react-hook-form` | Form state, registration, validation integration, submission |
| `zod` | Validation schemas and data parsing |
| `@hookform/resolvers` | Connects Zod schemas to React Hook Form |

# 🗁 Create a Zod Validation Schema

Create `src/schemas/registerSchema.js`:

```javascript
import { z } from "zod";

const passwordSchema = z
  .string()
  .min(8, "Password must contain at least 8 characters.")
  .regex(/[A-Z]/, "Password must contain an uppercase letter.")
  .regex(/[a-z]/, "Password must contain a lowercase letter.")
  .regex(/[0-9]/, "Password must contain a number.");

export const registerSchema = z
  .object({
    name: z
      .string()
      .trim()
      .min(3, "Name must contain at least 3 characters.")
      .max(50, "Name cannot exceed 50 characters."),

    email: z
      .string()
      .trim()
      .email("Enter a valid email address."),

    password: passwordSchema,

    confirmPassword: z
      .string()
      .min(1, "Please confirm your password."),
  })
  .refine(
    (values) => values.password === values.confirmPassword,
    {
      message: "Passwords do not match.",
      path: ["confirmPassword"],
    }
  );
```

The schema defines validation rules in one reusable location.

The `.refine()` method adds a custom validation rule that compares two fields.

# 🗁 Implement React Hook Form

Create `src/components/RegisterForm.jsx`:

```jsx
import { useForm } from "react-hook-form";
import { zodResolver } from "@hookform/resolvers/zod";

import { registerSchema } from "../schemas/registerSchema";
import api from "../services/api";

function RegisterForm() {
  const {
    register,
    handleSubmit,
    formState: {
      errors,
      isSubmitting,
      isSubmitSuccessful,
    },
  } = useForm({
    resolver: zodResolver(registerSchema),
    mode: "onBlur",
    defaultValues: {
      name: "",
      email: "",
      password: "",
      confirmPassword: "",
    },
  });

  async function onSubmit(values) {
    const { confirmPassword, ...userData } = values;

    await api.post("/auth/register", userData);
  }

  return (
    <form onSubmit={handleSubmit(onSubmit)} noValidate>
      <div>
        <label htmlFor="name">Name</label>

        <input
          id="name"
          {...register("name")}
          aria-invalid={Boolean(errors.name)}
          aria-describedby={errors.name ? "name-error" : undefined}
        />

        {errors.name && (
          <p id="name-error" role="alert">
            {errors.name.message}
          </p>
        )}
      </div>

      <div>
        <label htmlFor="email">Email</label>

        <input
          id="email"
          type="email"
          {...register("email")}
          aria-invalid={Boolean(errors.email)}
          aria-describedby={errors.email ? "email-error" : undefined}
        />

        {errors.email && (
          <p id="email-error" role="alert">
            {errors.email.message}
          </p>
        )}
      </div>

      <div>
        <label htmlFor="password">Password</label>

        <input
          id="password"
          type="password"
          {...register("password")}
          aria-invalid={Boolean(errors.password)}
          aria-describedby={errors.password ? "password-error" : undefined}
        />

        {errors.password && (
          <p id="password-error" role="alert">
            {errors.password.message}
          </p>
        )}
      </div>

      <div>
        <label htmlFor="confirmPassword">Confirm Password</label>

        <input
          id="confirmPassword"
          type="password"
          {...register("confirmPassword")}
          aria-invalid={Boolean(errors.confirmPassword)}
          aria-describedby={
            errors.confirmPassword ? "confirm-password-error" : undefined
          }
        />

        {errors.confirmPassword && (
          <p id="confirm-password-error" role="alert">
            {errors.confirmPassword.message}
          </p>
        )}
      </div>

      <button type="submit" disabled={isSubmitting}>
        {isSubmitting ? "Registering..." : "Register"}
      </button>

      {isSubmitSuccessful && (
        <p role="status">Registration completed successfully.</p>
      )}
    </form>
  );
}

export default RegisterForm;
```

`handleSubmit()` validates the form before invoking `onSubmit()`.

`zodResolver()` connects the Zod schema to React Hook Form.

`isSubmitting` tracks the submission process, while `errors` contains validation errors.

# 🗁 Understand Validation Modes

React Hook Form supports different validation modes.

| Mode | Behavior |
|---|---|
| `onSubmit` | Validates when the form is submitted |
| `onBlur` | Validates when an input loses focus |
| `onChange` | Validates whenever an input changes |
| `onTouched` | Validates after an input has been touched |
| `all` | Validates on both change and blur |

Example:

```javascript
const form = useForm({
  resolver: zodResolver(registerSchema),
  mode: "onBlur",
  reValidateMode: "onChange",
});
```

`mode` controls the initial validation behavior. `reValidateMode` controls revalidation after a submission.

# 🗁 Display Backend Validation Errors

Frontend validation cannot replace backend validation.

The backend may reject a request because:

* An email address is already registered.
* A username is unavailable.
* A business rule is violated.
* The submitted data is invalid.
* The user does not have permission to perform the operation.

React Hook Form provides `setError()` for displaying server-side errors.

```jsx
import { useForm } from "react-hook-form";
import { zodResolver } from "@hookform/resolvers/zod";

import { registerSchema } from "../schemas/registerSchema";
import api from "../services/api";

function RegisterForm() {
  const {
    register,
    handleSubmit,
    setError,
    formState: { errors, isSubmitting },
  } = useForm({
    resolver: zodResolver(registerSchema),
  });

  async function onSubmit(values) {
    try {
      const { confirmPassword, ...userData } = values;

      await api.post("/auth/register", userData);
    } catch (error) {
      const response = error.response?.data;

      if (response?.errors) {
        Object.entries(response.errors).forEach(([field, message]) => {
          setError(field, {
            type: "server",
            message: Array.isArray(message) ? message[0] : message,
          });
        });
      } else {
        setError("root.server", {
          type: "server",
          message: response?.message || "Registration failed.",
        });
      }
    }
  }

  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      <input {...register("email")} type="email" />

      {errors.email && (
        <p role="alert">{errors.email.message}</p>
      )}

      {errors.root?.server && (
        <p role="alert">{errors.root.server.message}</p>
      )}

      <button type="submit" disabled={isSubmitting}>
        Register
      </button>
    </form>
  );
}
```

The backend response format should be defined consistently so that the frontend can map validation errors to the appropriate fields.

# 🗁 Validate Conditional Fields

Some fields are required only when another field has a particular value.

For example, a company registration form may require a company name only when the account type is `business`.

```javascript
import { z } from "zod";

export const accountSchema = z
  .object({
    accountType: z.enum(["personal", "business"]),
    name: z.string().min(3, "Name is required."),
    companyName: z.string().optional(),
  })
  .superRefine((values, context) => {
    if (
      values.accountType === "business" &&
      !values.companyName?.trim()
    ) {
      context.addIssue({
        code: "custom",
        path: ["companyName"],
        message: "Company name is required for business accounts.",
      });
    }
  });
```

The `superRefine()` method supports more complex validation rules and can generate multiple validation issues.

# 🗁 Validate Numeric Values

HTML input elements with `type="number"` generally provide their values as strings.

Use Zod coercion when converting numeric form values:

```javascript
import { z } from "zod";

export const productSchema = z.object({
  name: z.string().min(1, "Product name is required."),

  price: z.coerce
    .number()
    .positive("Price must be greater than zero."),

  quantity: z.coerce
    .number()
    .int("Quantity must be a whole number.")
    .min(1, "Quantity must be at least 1."),
});
```

For more predictable numeric parsing, validate empty values separately when the field is optional or when empty strings should not become zero.

# 🗁 Validate Array Fields

Forms sometimes contain multiple values, such as selected categories or product tags.

```javascript
import { z } from "zod";

export const productSchema = z.object({
  name: z.string().min(1),

  categories: z
    .array(z.string())
    .min(1, "Select at least one category.")
    .max(5, "You can select up to five categories."),
});
```

This schema requires at least one category and limits the maximum selection count.

# 🗁 Organize Validation Schemas

For larger applications, keep validation schemas separate from components.

Recommended structure:

```text
src/
├── components/
│   └── forms/
│       ├── LoginForm.jsx
│       └── RegisterForm.jsx
├── schemas/
│   ├── authSchema.js
│   ├── productSchema.js
│   └── userSchema.js
├── services/
│   └── api.js
├── pages/
│   └── RegisterPage.jsx
└── App.jsx
```

Reusable schemas reduce duplication and keep form components focused on presentation and interaction.

# 🗁 Form Validation Best Practices

* Validate required fields before submitting data.
* Keep validation rules reusable.
* Use clear and actionable error messages.
* Associate labels with their inputs.
* Use `aria-invalid` to expose invalid input state.
* Associate error messages using `aria-describedby`.
* Use `role="alert"` for important validation feedback.
* Avoid displaying errors before users have interacted with a field unless appropriate.
* Preserve valid input when submission fails.
* Disable repeated submissions while a request is in progress.
* Validate data on both frontend and backend.
* Never trust client-side validation for security.
* Avoid unnecessarily complex regular expressions.
* Normalize and trim values where appropriate.
* Keep validation schemas close to the relevant domain.
* Test boundary conditions and invalid input.
* Do not expose internal backend exceptions to users.
* Validate file uploads, numeric ranges, and dates on the backend as well.

# 🗁 Testing Form Validation

Test the following scenarios:

| Test case | Expected result |
|---|---|
| Submit an empty form | Required-field errors appear |
| Enter an invalid email | Email validation error appears |
| Enter a short password | Password length error appears |
| Enter mismatched passwords | Confirmation error appears |
| Enter valid values | Submission proceeds |
| Submit an already registered email | Backend error appears |
| Submit invalid data directly to the API | Backend rejects the request |
| Submit repeatedly | Duplicate submissions are controlled |
| Navigate away and return | Form behavior follows the intended state-management design |

# 🗁 Troubleshooting

**Validation errors do not appear**

Check whether the form uses `handleSubmit()` and whether the correct validation schema is connected through `zodResolver()`.

**Zod validation does not work**

Verify that `zod`, `react-hook-form`, and `@hookform/resolvers` are installed and compatible.

**Number fields return strings**

Use `z.coerce.number()` or configure numeric conversion explicitly.

**Confirm password validation does not update**

Revalidate the confirmation field when the password changes. React Hook Form supports `trigger()` for programmatic validation.

```javascript
const {
  register,
  trigger,
} = useForm({
  resolver: zodResolver(registerSchema),
});

async function handlePasswordChange() {
  await trigger("confirmPassword");
}
```

**Backend errors are not displayed**

Check the API response structure and map server validation errors using `setError()`.

**Form submits multiple times**

Disable the submit button while `isSubmitting` is true and ensure the backend handles duplicate requests appropriately.

# 🗁 Verification Checklist

* [ ] Required fields are validated.
* [ ] Email format is validated.
* [ ] Password requirements are enforced.
* [ ] Password confirmation is checked.
* [ ] Validation messages are clear.
* [ ] Errors are associated with their respective inputs.
* [ ] Form submission is blocked when validation fails.
* [ ] Valid form data is submitted to the backend.
* [ ] Backend validation errors are displayed.
* [ ] Loading and submission states are handled.
* [ ] Conditional fields are validated where necessary.
* [ ] Numeric and array fields are validated correctly.
* [ ] Backend validation is implemented independently.
* [ ] Boundary conditions are tested.

# 🗁 Useful References

* [React Documentation](https://react.dev/)
* [React Hook Form Documentation](https://react-hook-form.com/)
* [Zod Documentation](https://zod.dev/)
* [React Hook Form Resolvers](https://github.com/react-hook-form/resolvers)
* [MDN Constraint Validation](https://developer.mozilla.org/en-US/docs/Web/HTML/Guides/Constraint_validation)
* [W3C Forms Accessibility](https://www.w3.org/WAI/tutorials/forms/)

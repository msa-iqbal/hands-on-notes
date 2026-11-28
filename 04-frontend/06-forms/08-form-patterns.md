# Form Patterns

Form patterns are reusable approaches for designing, organizing, validating, and submitting forms in frontend applications.

As applications grow, forms become more complex. A simple contact form may only need a few input fields, while a registration workflow may involve conditional fields, nested data, dynamic sections, asynchronous validation, file uploads, and multiple submission steps.

Understanding common form patterns helps developers build forms that are maintainable, reusable, accessible, and predictable.

# 🗁 What Are Form Patterns?

A form pattern is a repeatable solution to a common form-related problem.

Common form patterns include:

* Reusable form components.
* Controlled and uncontrolled form strategies.
* Schema-based validation.
* Form-level and field-level error handling.
* Dynamic fields and field arrays.
* Conditional fields.
* Multi-step forms.
* Dependent fields.
* Asynchronous validation.
* Optimistic submission.
* Form reset and dirty-state management.

The goal is not to make every form follow the same implementation. It is to choose an appropriate structure based on the form's complexity and requirements.

# 🗁 Basic Form Architecture

A typical form consists of several responsibilities:

```text
Form
 |
 +-- Form State
 |     |
 |     +-- Field Values
 |     +-- Touched Fields
 |     +-- Dirty State
 |     +-- Submission State
 |
 +-- Validation
 |     |
 |     +-- Field Validation
 |     +-- Form Validation
 |     +-- Server Validation
 |
 +-- User Interface
 |     |
 |     +-- Input Components
 |     +-- Error Messages
 |     +-- Submit Button
 |
 +-- Submission
       |
       +-- Prepare Data
       +-- Send Request
       +-- Handle Response
       +-- Update UI
```

Separating these responsibilities makes forms easier to test and maintain.

# 🗁 Reusable Form Components

Reusable form components reduce duplication and establish consistent behavior across an application.

A basic input component:

```tsx
import type {
  InputHTMLAttributes,
} from "react";

type TextInputProps = InputHTMLAttributes<HTMLInputElement> & {
  label: string;
  error?: string;
};

function TextInput({
  label,
  error,
  id,
  ...props
}: TextInputProps) {
  const inputId = id ?? props.name;

  return (
    <div>
      <label htmlFor={inputId}>
        {label}
      </label>

      <input
        {...props}
        id={inputId}
        aria-invalid={Boolean(error)}
        aria-describedby={
          error ? `${inputId}-error` : undefined
        }
      />

      {error && (
        <p id={`${inputId}-error`} role="alert">
          {error}
        </p>
      )}
    </div>
  );
}

export default TextInput;
```

Usage:

```tsx
function RegistrationForm() {
  return (
    <form>
      <TextInput
        name="name"
        label="Full Name"
        type="text"
        placeholder="Enter your name"
      />

      <TextInput
        name="email"
        label="Email Address"
        type="email"
        placeholder="Enter your email"
      />

      <TextInput
        name="password"
        label="Password"
        type="password"
      />

      <button type="submit">
        Register
      </button>
    </form>
  );
}
```

A reusable input should support the native attributes required by its use cases rather than exposing only a small set of hardcoded properties.

For larger applications, consider extracting reusable components for:

* Text inputs.
* Textareas.
* Select controls.
* Checkboxes.
* Radio groups.
* Date inputs.
* File inputs.
* Field groups.
* Error messages.
* Form descriptions.

Keep domain-specific validation and submission logic outside generic input components.

# 🗁 Controlled Form Pattern

Controlled forms use React state as the source of truth for input values.

```tsx
import { useState } from "react";

function LoginForm() {
  const [values, setValues] = useState({
    email: "",
    password: "",
  });

  function handleChange(
    event: React.ChangeEvent<HTMLInputElement>
  ) {
    const { name, value } = event.target;

    setValues((previous) => ({
      ...previous,
      [name]: value,
    }));
  }

  function handleSubmit(
    event: React.FormEvent<HTMLFormElement>
  ) {
    event.preventDefault();

    console.log(values);
  }

  return (
    <form onSubmit={handleSubmit}>
      <input
        name="email"
        type="email"
        value={values.email}
        onChange={handleChange}
      />

      <input
        name="password"
        type="password"
        value={values.password}
        onChange={handleChange}
      />

      <button type="submit">
        Login
      </button>
    </form>
  );
}
```

Advantages:

* Immediate access to input values.
* Straightforward conditional rendering.
* Easy integration with validation.
* Predictable React-driven updates.
* Convenient for dependent fields.

Disadvantages:

* Every input change can trigger a React state update.
* Large forms may require more state-management code.
* Incorrect state updates can overwrite other field values.

Controlled forms are useful when the application needs to react to input changes.

# 🗁 Uncontrolled Form Pattern

Uncontrolled forms allow the browser to manage input values.

Values are read through `FormData` or DOM refs when needed.

```tsx
function ContactForm() {
  function handleSubmit(
    event: React.FormEvent<HTMLFormElement>
  ) {
    event.preventDefault();

    const formData = new FormData(event.currentTarget);

    const values = {
      name: formData.get("name"),
      email: formData.get("email"),
      message: formData.get("message"),
    };

    console.log(values);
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

Advantages:

* Less React state-management code.
* Browser-native form behavior.
* Convenient for simple forms.
* Useful with native HTML validation.

Disadvantages:

* Values are not automatically available in React state.
* Conditional UI based on field values requires additional work.
* Validation feedback may require manual integration.

Uncontrolled forms are particularly useful when values are primarily needed at submission time.

# 🗁 Choosing Controlled vs Uncontrolled Forms

| Requirement | Controlled | Uncontrolled |
| --- | --- | --- |
| Live input-dependent UI | Excellent | Requires additional logic |
| Simple submission | Suitable | Excellent |
| Custom validation | Convenient | Possible |
| Native browser behavior | Possible | Natural fit |
| File inputs | Access through events or refs | Natural fit |
| Complex dependent fields | Convenient | More difficult |
| Large forms | May require optimization | Can reduce state overhead |

The two approaches can coexist in the same application. For example, a form may use controlled text inputs and an uncontrolled file input.

# 🗁 Centralized Form State

As forms grow, managing every field with separate state variables becomes difficult.

Instead, store related values in a single state object.

```tsx
import { useState } from "react";

type ProfileFormValues = {
  firstName: string;
  lastName: string;
  email: string;
  phone: string;
};

const initialValues: ProfileFormValues = {
  firstName: "",
  lastName: "",
  email: "",
  phone: "",
};

function ProfileForm() {
  const [values, setValues] =
    useState<ProfileFormValues>(initialValues);

  function updateField(
    name: keyof ProfileFormValues,
    value: string
  ) {
    setValues((previous) => ({
      ...previous,
      [name]: value,
    }));
  }

  return (
    <form>
      <input
        value={values.firstName}
        onChange={(event) =>
          updateField("firstName", event.target.value)
        }
        placeholder="First name"
      />

      <input
        value={values.lastName}
        onChange={(event) =>
          updateField("lastName", event.target.value)
        }
        placeholder="Last name"
      />

      <input
        value={values.email}
        onChange={(event) =>
          updateField("email", event.target.value)
        }
        placeholder="Email"
      />

      <input
        value={values.phone}
        onChange={(event) =>
          updateField("phone", event.target.value)
        }
        placeholder="Phone"
      />
    </form>
  );
}
```

This pattern makes it easier to:

* Initialize form values.
* Reset the form.
* Validate the complete form.
* Compare current values with initial values.
* Submit a structured payload.

For deeply nested forms, a dedicated form library or reducer may provide a cleaner abstraction.

# 🗁 Centralized Validation Pattern

Instead of embedding validation rules inside individual input components, define validation separately.

```typescript
type LoginValues = {
  email: string;
  password: string;
};

type LoginErrors = Partial<
  Record<keyof LoginValues, string>
>;

function validateLogin(
  values: LoginValues
): LoginErrors {
  const errors: LoginErrors = {};

  if (!values.email.trim()) {
    errors.email = "Email is required.";
  } else if (
    !/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(values.email)
  ) {
    errors.email = "Enter a valid email address.";
  }

  if (!values.password) {
    errors.password = "Password is required.";
  } else if (values.password.length < 8) {
    errors.password =
      "Password must contain at least 8 characters.";
  }

  return errors;
}
```

Use the validation function during submission:

```tsx
import { useState } from "react";

function LoginForm() {
  const [values, setValues] = useState({
    email: "",
    password: "",
  });

  const [errors, setErrors] = useState<
    Partial<Record<keyof typeof values, string>>
  >({});

  function handleSubmit(
    event: React.FormEvent<HTMLFormElement>
  ) {
    event.preventDefault();

    const validationErrors = validateLogin(values);

    setErrors(validationErrors);

    if (Object.keys(validationErrors).length > 0) {
      return;
    }

    console.log("Submit:", values);
  }

  return (
    <form onSubmit={handleSubmit}>
      <label htmlFor="email">
        Email
      </label>

      <input
        id="email"
        value={values.email}
        onChange={(event) =>
          setValues((previous) => ({
            ...previous,
            email: event.target.value,
          }))
        }
        aria-invalid={Boolean(errors.email)}
      />

      {errors.email && (
        <p role="alert">{errors.email}</p>
      )}

      <label htmlFor="password">
        Password
      </label>

      <input
        id="password"
        type="password"
        value={values.password}
        onChange={(event) =>
          setValues((previous) => ({
            ...previous,
            password: event.target.value,
          }))
        }
        aria-invalid={Boolean(errors.password)}
      />

      {errors.password && (
        <p role="alert">{errors.password}</p>
      )}

      <button type="submit">
        Login
      </button>
    </form>
  );
}
```

Centralized validation functions can be reused in multiple forms and tested independently.

# 🗁 Schema-Based Form Pattern

Schema-based validation defines validation rules in a structured schema rather than distributing them across individual components.

Libraries commonly used for this approach include:

* Zod.
* Yup.
* Valibot.
* Joi.

Example using Zod:

```typescript
import { z } from "zod";

const registrationSchema = z.object({
  name: z.string().min(2, "Name is too short."),

  email: z.email("Invalid email address."),

  password: z
    .string()
    .min(8, "Password must contain at least 8 characters."),

  confirmPassword: z.string(),
}).refine(
  (values) => values.password === values.confirmPassword,
  {
    message: "Passwords do not match.",
    path: ["confirmPassword"],
  }
);

type RegistrationValues = z.infer<
  typeof registrationSchema
>;
```

Validate values:

```typescript
const result = registrationSchema.safeParse({
  name: "Alex",
  email: "alex@example.com",
  password: "secure123",
  confirmPassword: "secure123",
});

if (result.success) {
  console.log(result.data);
} else {
  console.log(result.error.issues);
}
```

Schema-based validation is particularly useful when the same rules need to be applied consistently across multiple forms or application layers.

The backend must still perform its own validation, even if the frontend and backend share a schema definition.

# 🗁 Dynamic Form Fields

Dynamic forms allow users to add or remove fields while interacting with a form.

Examples include:

* Adding multiple phone numbers.
* Adding educational qualifications.
* Adding work experience.
* Adding product variants.
* Adding multiple addresses.

A simple dynamic field implementation:

```tsx
import { useState } from "react";

function DynamicForm() {
  const [emails, setEmails] = useState([""]);

  function addEmail() {
    setEmails((previous) => [...previous, ""]);
  }

  function removeEmail(index: number) {
    setEmails((previous) =>
      previous.filter((_, i) => i !== index)
    );
  }

  function updateEmail(
    index: number,
    value: string
  ) {
    setEmails((previous) =>
      previous.map((email, i) =>
        i === index ? value : email
      )
    );
  }

  return (
    <form>
      {emails.map((email, index) => (
        <div key={index}>
          <input
            type="email"
            value={email}
            onChange={(event) =>
              updateEmail(index, event.target.value)
            }
            placeholder="Email address"
          />

          <button
            type="button"
            onClick={() => removeEmail(index)}
            disabled={emails.length === 1}
          >
            Remove
          </button>
        </div>
      ))}

      <button
        type="button"
        onClick={addEmail}
      >
        Add Email
      </button>
    </form>
  );
}
```

For simple examples, an array index can work as a key when items are only appended or removed in ways that do not reorder stateful child components. In production dynamic lists, prefer stable identifiers.

An improved data structure:

```typescript
type EmailField = {
  id: string;
  value: string;
};

const initialEmails: EmailField[] = [
  {
    id: crypto.randomUUID(),
    value: "",
  },
];
```

Use the stable ID as the React key and when updating or removing a specific field.

# 🗁 Field Arrays with React Hook Form

For complex dynamic forms, React Hook Form provides `useFieldArray`.

Installation:

```bash
npm install react-hook-form
```

Example:

```tsx
import {
  useFieldArray,
  useForm,
} from "react-hook-form";

type FormValues = {
  contacts: {
    email: string;
  }[];
};

function ContactForm() {
  const {
    register,
    control,
    handleSubmit,
  } = useForm<FormValues>({
    defaultValues: {
      contacts: [{ email: "" }],
    },
  });

  const {
    fields,
    append,
    remove,
  } = useFieldArray({
    control,
    name: "contacts",
  });

  function onSubmit(values: FormValues) {
    console.log(values);
  }

  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      {fields.map((field, index) => (
        <div key={field.id}>
          <input
            type="email"
            {...register(`contacts.${index}.email`)}
            placeholder="Email address"
          />

          <button
            type="button"
            onClick={() => remove(index)}
            disabled={fields.length === 1}
          >
            Remove
          </button>
        </div>
      ))}

      <button
        type="button"
        onClick={() => append({ email: "" })}
      >
        Add Contact
      </button>

      <button type="submit">
        Save Contacts
      </button>
    </form>
  );
}
```

`useFieldArray` manages dynamic field collections and provides stable identifiers for rendering.

# 🗁 Conditional Form Fields

Conditional forms display fields based on other field values.

Example: show a company name field when the user selects a business account.

```tsx
import { useState } from "react";

function AccountForm() {
  const [accountType, setAccountType] =
    useState("personal");

  return (
    <form>
      <label htmlFor="accountType">
        Account Type
      </label>

      <select
        id="accountType"
        value={accountType}
        onChange={(event) =>
          setAccountType(event.target.value)
        }
      >
        <option value="personal">
          Personal
        </option>

        <option value="business">
          Business
        </option>
      </select>

      {accountType === "business" && (
        <div>
          <label htmlFor="company">
            Company Name
          </label>

          <input
            id="company"
            name="company"
            required
          />
        </div>
      )}
    </form>
  );
}
```

Important considerations:

* Determine whether hidden fields should retain their values.
* Validate only fields relevant to the selected option.
* Decide whether hidden fields should be submitted.
* Preserve user input when changing options if that matches the expected workflow.
* Enforce the same conditional rules on the backend.

Conditional rendering does not automatically remove a value from application state. If a field is hidden, its previous value may still exist in the form data.

# 🗁 Dependent Form Fields

Dependent fields derive their available options from another field.

Examples:

* Country and state.
* Category and subcategory.
* Department and employee.
* Product and variant.

Example:

```tsx
import { useState } from "react";

const locations = {
  Bangladesh: ["Dhaka", "Chattogram", "Sylhet"],
  India: ["Delhi", "Mumbai", "Kolkata"],
};

type Country = keyof typeof locations;

function LocationForm() {
  const [country, setCountry] =
    useState<Country>("Bangladesh");

  const [city, setCity] = useState("");

  function handleCountryChange(value: Country) {
    setCountry(value);
    setCity("");
  }

  return (
    <form>
      <label htmlFor="country">
        Country
      </label>

      <select
        id="country"
        value={country}
        onChange={(event) =>
          handleCountryChange(event.target.value as Country)
        }
      >
        {Object.keys(locations).map((item) => (
          <option key={item} value={item}>
            {item}
          </option>
        ))}
      </select>

      <label htmlFor="city">
        City
      </label>

      <select
        id="city"
        value={city}
        onChange={(event) =>
          setCity(event.target.value)
        }
      >
        <option value="">
          Select a city
        </option>

        {locations[country].map((item) => (
          <option key={item} value={item}>
            {item}
          </option>
        ))}
      </select>
    </form>
  );
}
```

When the parent selection changes, reset or recalculate dependent values to prevent invalid combinations.

For remote dependent options, fetch the available values from the server and handle loading, error, and stale-response states.

# 🗁 Multi-Step Forms

Multi-step forms divide a large form into smaller sections.

They are useful for:

* Registration workflows.
* Checkout processes.
* Job applications.
* Account onboarding.
* Complex data collection.

Example workflow:

```text
Personal Information
        |
        v
Contact Information
        |
        v
Account Details
        |
        v
Review Information
        |
        v
Submit
```

A basic implementation:

```tsx
import { useState } from "react";

function MultiStepForm() {
  const [step, setStep] = useState(0);

  const [values, setValues] = useState({
    name: "",
    email: "",
    password: "",
  });

  function updateField(
    name: keyof typeof values,
    value: string
  ) {
    setValues((previous) => ({
      ...previous,
      [name]: value,
    }));
  }

  function nextStep() {
    setStep((previous) =>
      Math.min(previous + 1, 2)
    );
  }

  function previousStep() {
    setStep((previous) =>
      Math.max(previous - 1, 0)
    );
  }

  function handleSubmit(
    event: React.FormEvent<HTMLFormElement>
  ) {
    event.preventDefault();

    if (step !== 2) return;

    console.log("Final values:", values);
  }

  return (
    <form onSubmit={handleSubmit}>
      <p>
        Step {step + 1} of 3
      </p>

      {step === 0 && (
        <div>
          <label htmlFor="name">
            Full Name
          </label>

          <input
            id="name"
            value={values.name}
            onChange={(event) =>
              updateField("name", event.target.value)
            }
          />
        </div>
      )}

      {step === 1 && (
        <div>
          <label htmlFor="email">
            Email
          </label>

          <input
            id="email"
            type="email"
            value={values.email}
            onChange={(event) =>
              updateField("email", event.target.value)
            }
          />
        </div>
      )}

      {step === 2 && (
        <div>
          <label htmlFor="password">
            Password
          </label>

          <input
            id="password"
            type="password"
            value={values.password}
            onChange={(event) =>
              updateField("password", event.target.value)
            }
          />

          <h3>Review</h3>

          <p>Name: {values.name}</p>
          <p>Email: {values.email}</p>
        </div>
      )}

      {step > 0 && (
        <button
          type="button"
          onClick={previousStep}
        >
          Previous
        </button>
      )}

      {step < 2 ? (
        <button
          type="button"
          onClick={nextStep}
        >
          Next
        </button>
      ) : (
        <button type="submit">
          Submit
        </button>
      )}
    </form>
  );
}
```

This demonstrates navigation and centralized values. A production multi-step form should validate each step before allowing the user to continue.

Important design considerations:

* Validate the current step before navigation.
* Preserve values when moving between steps.
* Support going backward and editing previous sections.
* Display overall progress.
* Provide a review step for important submissions.
* Prevent duplicate final submissions.
* Consider saving progress for long workflows.
* Make the current step clear to assistive technologies.

# 🗁 Multi-Step Form Validation

Each step can have its own validation schema.

```typescript
import { z } from "zod";

const personalSchema = z.object({
  name: z.string().min(2),
});

const contactSchema = z.object({
  email: z.email(),
});

const accountSchema = z.object({
  password: z.string().min(8),
});
```

Validate before moving forward:

```typescript
function validateStep(
  step: number,
  values: Record<string, unknown>
) {
  switch (step) {
    case 0:
      return personalSchema.safeParse(values);

    case 1:
      return contactSchema.safeParse(values);

    case 2:
      return accountSchema.safeParse(values);

    default:
      return {
        success: false as const,
      };
  }
}
```

For forms with complex cross-step rules, also validate the complete form before final submission.

# 🗁 Asynchronous Field Validation

Some validation rules require communication with a server.

Examples:

* Checking whether an email address is already registered.
* Checking username availability.
* Verifying a coupon code.
* Checking whether a resource identifier is available.

Example:

```typescript
async function checkUsername(username: string) {
  const response = await fetch(
    `/api/users/check-username?username=${encodeURIComponent(username)}`
  );

  if (!response.ok) {
    throw new Error("Could not check username.");
  }

  const result = await response.json();

  return result.available as boolean;
}
```

Use asynchronous validation carefully:

* Debounce frequent requests.
* Cancel obsolete requests when appropriate.
* Display loading feedback.
* Handle network failures.
* Avoid treating a failed availability request as proof that a value is valid.
* Revalidate on the server during final submission.

A request can become stale when the user changes a value before the previous request finishes. Use `AbortController` or request identifiers to prevent older responses from overwriting newer validation results.

# 🗁 Debounced Validation Pattern

Debouncing delays execution until the user stops making changes for a specified period.

A simple reusable function:

```typescript
function debounce<T extends (...args: never[]) => void>(
  callback: T,
  delay: number
) {
  let timeout: ReturnType<typeof setTimeout>;

  return (...args: Parameters<T>) => {
    clearTimeout(timeout);

    timeout = setTimeout(() => {
      callback(...args);
    }, delay);
  };
}
```

For React applications, a debounced effect or a reusable custom hook is often more appropriate because timers need cleanup when dependencies change or components unmount.

Debouncing reduces unnecessary requests, but it does not replace request cancellation or server-side validation.

# 🗁 Form Dirty State

A form is dirty when its current values differ from its initial values.

Dirty-state tracking is useful for:

* Detecting unsaved changes.
* Enabling or disabling save buttons.
* Warning before navigating away.
* Avoiding unnecessary API requests.
* Showing save indicators.

A simple comparison:

```typescript
function isFormDirty(
  currentValues: Record<string, unknown>,
  initialValues: Record<string, unknown>
) {
  return JSON.stringify(currentValues) !==
    JSON.stringify(initialValues);
}
```

This approach is suitable only for simple, consistently structured data. It is not a general deep-equality solution for files, dates, special objects, or complex nested values.

For complex forms, use a reliable deep comparison or a form library's dirty-state tracking.

# 🗁 Form Reset Pattern

Resetting a form restores its initial values and clears relevant interaction state.

```tsx
import { useState } from "react";

const initialValues = {
  name: "",
  email: "",
};

function ContactForm() {
  const [values, setValues] = useState(initialValues);

  function handleReset() {
    setValues(initialValues);
  }

  return (
    <form>
      <input
        value={values.name}
        onChange={(event) =>
          setValues((previous) => ({
            ...previous,
            name: event.target.value,
          }))
        }
        placeholder="Name"
      />

      <input
        value={values.email}
        onChange={(event) =>
          setValues((previous) => ({
            ...previous,
            email: event.target.value,
          }))
        }
        placeholder="Email"
      />

      <button type="button" onClick={handleReset}>
        Reset
      </button>
    </form>
  );
}
```

For uncontrolled native forms, `HTMLFormElement.reset()` restores controls to their default values.

For controlled forms, update React state as well. Otherwise, React may continue rendering the previous values.

# 🗁 Server Submission Pattern

A form submission should distinguish between validation errors, authentication failures, server errors, and network failures.

```typescript
type ApiError = {
  message?: string;
  errors?: Record<string, string>;
};

async function submitRegistration(values: {
  name: string;
  email: string;
  password: string;
}) {
  const response = await fetch("/api/register", {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
    },
    body: JSON.stringify(values),
  });

  const result = await response.json();

  if (!response.ok) {
    const error = result as ApiError;

    throw new Error(
      error.message ?? "Registration failed."
    );
  }

  return result;
}
```

The frontend should map server-provided field errors to the appropriate inputs and display a form-level error when the problem cannot be associated with a particular field.

Never assume that client validation guarantees server acceptance.

# 🗁 Optimistic Form Submission

Optimistic updates immediately reflect an expected result before the server confirms it.

For example, a comment form may display a new comment immediately while the request is processing.

```text
User submits comment
        |
        v
Display comment immediately
        |
        v
Send request to server
        |
        +---- Success
        |       |
        |       v
        |   Confirm comment
        |
        +---- Failure
                |
                v
          Roll back update
          Display error
```

Optimistic submission improves perceived responsiveness, but it requires a rollback strategy.

Use it when the operation is predictable and temporary inconsistency is acceptable. For high-risk operations, waiting for server confirmation may be preferable.

# 🗁 Form Libraries

As form complexity increases, managing values, validation, touched state, errors, and submission manually can become repetitive.

Common libraries include:

| Library | Primary purpose |
| --- | --- |
| React Hook Form | Performant React form state and validation |
| Formik | Form state, validation, and submission management |
| TanStack Form | Type-safe form state and validation |
| Zod | Runtime schema validation |
| Yup | Schema-based validation |
| Valibot | Modular schema validation |

These libraries solve different problems. Form state libraries manage interaction and submission, while schema libraries define validation rules. They can be integrated together.

**React Hook Form example**

```tsx
import { useForm } from "react-hook-form";

type LoginValues = {
  email: string;
  password: string;
};

function LoginForm() {
  const {
    register,
    handleSubmit,
    formState: { errors, isSubmitting },
  } = useForm<LoginValues>();

  async function onSubmit(values: LoginValues) {
    const response = await fetch("/api/login", {
      method: "POST",
      headers: {
        "Content-Type": "application/json",
      },
      body: JSON.stringify(values),
    });

    if (!response.ok) {
      throw new Error("Login failed.");
    }
  }

  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      <label htmlFor="email">
        Email
      </label>

      <input
        id="email"
        type="email"
        {...register("email", {
          required: "Email is required.",
        })}
      />

      {errors.email && (
        <p role="alert">{errors.email.message}</p>
      )}

      <label htmlFor="password">
        Password
      </label>

      <input
        id="password"
        type="password"
        {...register("password", {
          required: "Password is required.",
          minLength: {
            value: 8,
            message: "Minimum 8 characters required.",
          },
        })}
      />

      {errors.password && (
        <p role="alert">{errors.password.message}</p>
      )}

      <button
        type="submit"
        disabled={isSubmitting}
      >
        {isSubmitting ? "Submitting..." : "Login"}
      </button>
    </form>
  );
}
```

In production, also handle rejected submissions and display a suitable form-level error instead of allowing an unhandled promise rejection.

# 🗁 Accessibility Patterns

Forms must be usable by people who navigate with keyboards, screen readers, and other assistive technologies.

Important practices:

* Associate every input with a meaningful label.
* Group related controls with `fieldset` and `legend`.
* Explain required fields.
* Connect validation messages with `aria-describedby`.
* Set `aria-invalid` when a field contains an error.
* Make validation feedback understandable without relying on color alone.
* Provide a clear submission status.
* Ensure all actions are keyboard accessible.
* Move focus appropriately when a submission fails.
* Provide an error summary for long forms when useful.

Example:

```tsx
<fieldset>
  <legend>Contact Information</legend>

  <label htmlFor="email">
    Email Address
  </label>

  <input
    id="email"
    name="email"
    type="email"
    aria-invalid="true"
    aria-describedby="email-error"
  />

  <p id="email-error">
    Enter a valid email address.
  </p>
</fieldset>
```

# 🗁 Testing Form Patterns

Form tests should verify both behavior and user experience.

Important test cases include:

* Inputs accept user values.
* Required fields produce validation errors.
* Invalid data cannot be submitted.
* Valid data is submitted correctly.
* Server errors appear in the interface.
* Loading state prevents duplicate submission.
* Dynamic fields can be added and removed.
* Conditional fields appear when expected.
* Multi-step navigation preserves values.
* Reset restores the correct initial state.
* Keyboard navigation works correctly.
* File inputs enforce the expected client-side restrictions.

Prefer testing through user-visible behavior rather than depending heavily on component implementation details.

# 🗁 Best Practices

* Choose controlled or uncontrolled inputs based on actual requirements.
* Separate reusable input components from form-specific business logic.
* Keep validation rules centralized and testable.
* Use schema validation for complex data structures.
* Use stable identifiers for dynamic field collections.
* Preserve form values when navigating between steps.
* Validate each multi-step section before advancing.
* Reset dependent fields when their parent values change.
* Handle asynchronous validation and stale requests.
* Prevent duplicate submissions.
* Track dirty state when unsaved changes matter.
* Map server validation errors to their corresponding fields.
* Use optimistic updates only when rollback is practical.
* Keep form interactions accessible.
* Validate all submitted data on the backend.
* Introduce a form library when its abstractions reduce complexity.

# 🗁 Practice Exercises

**Exercise: Reusable input system**

Build reusable input, textarea, select, checkbox, and error-message components. Support labels, descriptions, native attributes, and validation errors.

**Exercise: Centralized form state**

Create a profile form with multiple fields using a centralized state object. Implement field updates, dirty-state detection, and reset functionality.

**Exercise: Schema validation**

Build a registration form using Zod. Validate email, password length, password confirmation, and required fields.

**Exercise: Dynamic fields**

Create a form that allows users to add, update, and remove multiple phone numbers. Use stable identifiers for every field.

**Exercise: Conditional fields**

Build a registration form that displays different fields based on account type. Ensure hidden fields are handled correctly during validation and submission.

**Exercise: Dependent fields**

Create country, state, and city selectors. Reset dependent selections whenever a parent selection changes.

**Exercise: Multi-step form**

Build a four-step onboarding workflow with progress indicators, step validation, backward navigation, and a final review screen.

**Exercise: Asynchronous validation**

Create a username availability checker with debouncing, loading feedback, request cancellation, and error handling.

**Exercise: Form library integration**

Implement the same registration form using React Hook Form and integrate Zod for schema validation.

**Exercise: Production form workflow**

Build a complete form with validation, server submission, field-level API errors, loading states, duplicate submission prevention, and accessible status announcements.

# 🗁 Key Takeaways

* Form patterns provide reusable solutions to common form-management problems.
* Controlled and uncontrolled forms are complementary approaches.
* Centralized state simplifies complex form workflows.
* Reusable components improve consistency and reduce duplication.
* Schema validation makes complex validation rules easier to organize.
* Dynamic and conditional fields require deliberate state management.
* Multi-step forms should preserve values and validate each step.
* Asynchronous validation needs loading, error, and stale-response handling.
* Dirty-state tracking helps detect unsaved changes.
* Form libraries can reduce complexity as application requirements grow.
* Accessibility and server-side validation are essential parts of production form design.

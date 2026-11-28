# Form State

Form state is the information and interaction state associated with a form.

It includes the values entered by users, validation results, submission status, errors, touched fields, dirty fields, and other information required to manage form interactions.

Forms are one of the most common sources of frontend state complexity.

Examples include:

* Login forms.
* Registration forms.
* Contact forms.
* Checkout forms.
* Profile editing forms.
* Search forms.
* Product creation forms.
* Multi-step application forms.
* File upload forms.

A well-designed form-state architecture makes forms easier to maintain, validate, test, and reuse.

# 🗁 What Is Form State?

Consider a registration form.

```text
       Registration Form
               |
       +-------+-------+
       |               |
       v               v
    User Input     Form Status
       |               |
       v               v
    Field Values    Validation
       |               |
       v               v
    Dirty Fields    Field Errors
       |               |
       +-------+-------+
               |
               v
          Submission
               |
       +-------+-------+
       |               |
       v               v
    Success          Failure
```

The form must track more than just input values.

For example:

```tsx
const formState = {
  values: {
    name: "Alex",
    email: "alex@example.com",
    password: "",
  },

  errors: {
    password: "Password is required",
  },

  touched: {
    name: true,
    email: true,
    password: true,
  },

  isSubmitting: false,
  isValid: false,
  isDirty: true,
};
```

This information allows the application to determine:

* What the user entered.
* Which fields have been interacted with.
* Which fields contain invalid values.
* Whether the form has changed.
* Whether submission is in progress.
* Whether submission should be allowed.

# 🗁 Types of Form State

Form state commonly contains several categories.

| State | Description |
| --- | --- |
| Values | Current field values |
| Initial values | Original values when the form was initialized |
| Errors | Validation errors associated with fields |
| Touched | Fields the user has interacted with |
| Dirty | Whether values differ from initial values |
| Valid | Whether the form currently passes validation |
| Submitting | Whether submission is in progress |
| Submitted | Whether submission has completed |
| Submission count | Number of submission attempts |
| Status | Additional form-level status information |

Not every form needs every category.

A simple search form may only require an input value and a submit handler.

A complex checkout form may need all of them.

# 🗁 Form State vs Component State

Form state is a specialized type of client-side state.

| General component state | Form state |
| --- | --- |
| Manages arbitrary UI information | Manages form interactions and values |
| Often contains independent values | Often contains related field values |
| May not require validation | Commonly requires validation |
| May not require submission logic | Usually has a submission lifecycle |
| Examples: modal visibility and tabs | Examples: field errors and dirty status |

For simple forms, ordinary React state may be sufficient.

For complex forms, a dedicated form-management library can reduce repetitive logic.

# 🗁 Controlled Form Inputs

A controlled input receives its current value from React state.

React becomes the source of truth for the input value.

Example:

```tsx
import { useState } from "react";

function LoginForm() {
  const [email, setEmail] = useState("");
  const [password, setPassword] = useState("");

  function handleSubmit(
    event: React.FormEvent<HTMLFormElement>
  ) {
    event.preventDefault();

    console.log({
      email,
      password,
    });
  }

  return (
    <form onSubmit={handleSubmit}>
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

      <button type="submit">
        Login
      </button>
    </form>
  );
}
```

Advantages include:

* Direct access to input values.
* Immediate validation.
* Conditional rendering.
* Easy form-state synchronization.
* Predictable input behavior.

Controlled inputs are particularly useful when the application needs to react to input changes.

# 🗁 Uncontrolled Form Inputs

Uncontrolled inputs manage their values through the DOM rather than React state.

React can access their values through form submission or refs.

Example:

```tsx
function ContactForm() {
  function handleSubmit(
    event: React.FormEvent<HTMLFormElement>
  ) {
    event.preventDefault();

    const formData = new FormData(event.currentTarget);

    const name = formData.get("name");
    const email = formData.get("email");

    console.log({
      name,
      email,
    });
  }

  return (
    <form onSubmit={handleSubmit}>
      <input
        name="name"
        placeholder="Name"
        required
      />

      <input
        type="email"
        name="email"
        placeholder="Email"
        required
      />

      <button type="submit">
        Submit
      </button>
    </form>
  );
}
```

Advantages include:

* Less React state management.
* Simple integration with native HTML forms.
* Convenient access through `FormData`.
* Useful for certain file-input workflows.

Uncontrolled inputs are appropriate when React does not need to manage every value continuously.

# 🗁 Managing Multiple Fields with useState

A form with several fields can use one state object.

Example:

```tsx
import { useState } from "react";

type FormValues = {
  name: string;
  email: string;
  password: string;
};

function RegistrationForm() {
  const [values, setValues] = useState<FormValues>({
    name: "",
    email: "",
    password: "",
  });

  function handleChange(
    event: React.ChangeEvent<HTMLInputElement>
  ) {
    const { name, value } = event.target;

    setValues((current) => ({
      ...current,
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
        name="name"
        value={values.name}
        onChange={handleChange}
        placeholder="Name"
      />

      <input
        name="email"
        type="email"
        value={values.email}
        onChange={handleChange}
        placeholder="Email"
      />

      <input
        name="password"
        type="password"
        value={values.password}
        onChange={handleChange}
        placeholder="Password"
      />

      <button type="submit">
        Register
      </button>
    </form>
  );
}
```

The computed property name updates the appropriate field.

The functional update ensures that the latest state is used.

# 🗁 Tracking Touched Fields

A field is considered touched when the user has interacted with it, commonly when it loses focus.

Touched state helps avoid displaying validation errors before the user has interacted with a field.

Example:

```tsx
import { useState } from "react";

function EmailField() {
  const [email, setEmail] = useState("");
  const [touched, setTouched] = useState(false);

  const error =
    !email.trim()
      ? "Email is required"
      : !/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email)
        ? "Enter a valid email address"
        : "";

  return (
    <div>
      <label htmlFor="email">
        Email
      </label>

      <input
        id="email"
        type="email"
        value={email}
        onChange={(event) => setEmail(event.target.value)}
        onBlur={() => setTouched(true)}
        aria-invalid={touched && Boolean(error)}
        aria-describedby={
          touched && error ? "email-error" : undefined
        }
      />

      {touched && error && (
        <p id="email-error">
          {error}
        </p>
      )}
    </div>
  );
}
```

The error is calculated from the current value but displayed only after the field becomes touched.

# 🗁 Dirty and Pristine State

Dirty state indicates whether a field or form has changed from its initial value.

For example:

```tsx
const initialValues = {
  name: "Alex",
  email: "alex@example.com",
};

const currentValues = {
  name: "Alex Smith",
  email: "alex@example.com",
};
```

The name field is dirty because its value changed.

The email field is pristine because its value remains unchanged.

A simple form-level comparison:

```tsx
const isDirty =
  values.name !== initialValues.name ||
  values.email !== initialValues.email;
```

Dirty state is useful for:

* Disabling unnecessary save operations.
* Warning about unsaved changes.
* Displaying save indicators.
* Enabling reset buttons.
* Tracking modified fields.

For nested objects and arrays, use an appropriate comparison strategy rather than relying on object reference equality.

# 🗁 Form Validation

Validation checks whether submitted or entered values satisfy defined rules.

Validation can happen at different stages.

**On change**

Validate whenever the input changes.

**On blur**

Validate when the user leaves a field.

**On submit**

Validate when the user submits the form.

**On input**

Validate as the user interacts with a field, depending on the input type and browser behavior.

Different forms benefit from different validation strategies.

# 🗁 Basic Validation

Example:

```tsx
function validateEmail(email: string): string {
  if (!email.trim()) {
    return "Email is required";
  }

  if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email)) {
    return "Invalid email address";
  }

  return "";
}
```

Usage:

```tsx
const emailError = validateEmail(values.email);
```

For a password:

```tsx
function validatePassword(password: string): string {
  if (password.length < 8) {
    return "Password must contain at least 8 characters";
  }

  return "";
}
```

Validation rules should match the application's actual requirements.

# 🗁 Centralized Form Validation

For forms with multiple fields, a centralized validation function can keep validation logic organized.

```tsx
type FormValues = {
  name: string;
  email: string;
  password: string;
};

type FormErrors = Partial<
  Record<keyof FormValues, string>
>;

function validateForm(
  values: FormValues
): FormErrors {
  const errors: FormErrors = {};

  if (!values.name.trim()) {
    errors.name = "Name is required";
  }

  if (!values.email.trim()) {
    errors.email = "Email is required";
  } else if (
    !/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(values.email)
  ) {
    errors.email = "Invalid email address";
  }

  if (values.password.length < 8) {
    errors.password =
      "Password must contain at least 8 characters";
  }

  return errors;
}
```

Usage:

```tsx
const errors = validateForm(values);

const isValid = Object.keys(errors).length === 0;
```

This approach separates validation rules from rendering logic.

# 🗁 Submission State

A form submission usually has several stages:

```text
       User Submits Form
               |
               v
        Validate Values
               |
       +-------+-------+
       |               |
    Invalid          Valid
       |               |
       v               v
  Display Errors   Set Submitting
                       |
                       v
                 Send API Request
                       |
                 +-----+-----+
                 |           |
              Success       Failure
                 |           |
                 v           v
          Show Success   Show Error
                 |           |
                 +-----+-----+
                       |
                       v
               Finish Submission
```

A submission state allows the interface to display appropriate feedback.

Example:

```tsx
const [isSubmitting, setIsSubmitting] = useState(false);
const [submitError, setSubmitError] = useState<string | null>(null);
const [submitted, setSubmitted] = useState(false);
```

# 🗁 Handling Form Submission

A complete example:

```tsx
import { useState } from "react";

type FormValues = {
  name: string;
  email: string;
};

function ContactForm() {
  const [values, setValues] = useState<FormValues>({
    name: "",
    email: "",
  });

  const [isSubmitting, setIsSubmitting] = useState(false);
  const [error, setError] = useState<string | null>(null);
  const [success, setSuccess] = useState(false);

  async function handleSubmit(
    event: React.FormEvent<HTMLFormElement>
  ) {
    event.preventDefault();

    setIsSubmitting(true);
    setError(null);
    setSuccess(false);

    try {
      const response = await fetch("/api/contact", {
        method: "POST",
        headers: {
          "Content-Type": "application/json",
        },
        body: JSON.stringify(values),
      });

      if (!response.ok) {
        throw new Error("Unable to submit the form");
      }

      setSuccess(true);

      setValues({
        name: "",
        email: "",
      });
    } catch (error) {
      setError(
        error instanceof Error
          ? error.message
          : "Something went wrong"
      );
    } finally {
      setIsSubmitting(false);
    }
  }

  return (
    <form onSubmit={handleSubmit}>
      <input
        value={values.name}
        onChange={(event) =>
          setValues((current) => ({
            ...current,
            name: event.target.value,
          }))
        }
        placeholder="Name"
        required
      />

      <input
        type="email"
        value={values.email}
        onChange={(event) =>
          setValues((current) => ({
            ...current,
            email: event.target.value,
          }))
        }
        placeholder="Email"
        required
      />

      <button
        type="submit"
        disabled={isSubmitting}
      >
        {isSubmitting ? "Submitting..." : "Submit"}
      </button>

      {error && <p role="alert">{error}</p>}

      {success && (
        <p role="status">
          Form submitted successfully.
        </p>
      )}
    </form>
  );
}
```

The `finally` block ensures that the submitting state is reset whether the request succeeds or fails.

# 🗁 Preventing Duplicate Submissions

Users may submit a form multiple times before the first request finishes.

This can create duplicate records or transactions.

A common frontend approach is to disable the submit button while the request is running.

```tsx
<button
  type="submit"
  disabled={isSubmitting}
>
  {isSubmitting ? "Saving..." : "Save"}
</button>
```

For operations that must not be duplicated, the backend should also implement appropriate protections, such as idempotency keys or duplicate-request handling.

Frontend button disabling alone is not a reliable guarantee.

# 🗁 Resetting Form State

Forms often need to return to their initial values.

Example:

```tsx
function resetForm() {
  setValues({
    name: "",
    email: "",
  });

  setErrors({});
  setTouched({});
  setSubmitted(false);
}
```

Resetting only field values may not be sufficient.

A complete reset may also need to clear:

* Validation errors.
* Touched fields.
* Submission feedback.
* Dirty status.
* Temporary form-level messages.

The exact reset behavior depends on the form's requirements.

# 🗁 React useReducer for Complex Forms

`useReducer` is useful when multiple related form-state properties change together.

For example, updating a field may affect:

* Its value.
* Its validation error.
* Its dirty status.
* The form's overall validity.

A reducer centralizes these transitions.

```tsx
import { useReducer } from "react";

type Values = {
  name: string;
  email: string;
};

type State = {
  values: Values;
  errors: Partial<Record<keyof Values, string>>;
  touched: Partial<Record<keyof Values, boolean>>;
  isSubmitting: boolean;
};

type Action =
  | {
      type: "CHANGE";
      field: keyof Values;
      value: string;
    }
  | {
      type: "BLUR";
      field: keyof Values;
    }
  | {
      type: "SET_ERRORS";
      errors: State["errors"];
    }
  | {
      type: "SET_SUBMITTING";
      value: boolean;
    }
  | {
      type: "RESET";
    };

const initialState: State = {
  values: {
    name: "",
    email: "",
  },
  errors: {},
  touched: {},
  isSubmitting: false,
};

function reducer(
  state: State,
  action: Action
): State {
  switch (action.type) {
    case "CHANGE":
      return {
        ...state,
        values: {
          ...state.values,
          [action.field]: action.value,
        },
      };

    case "BLUR":
      return {
        ...state,
        touched: {
          ...state.touched,
          [action.field]: true,
        },
      };

    case "SET_ERRORS":
      return {
        ...state,
        errors: action.errors,
      };

    case "SET_SUBMITTING":
      return {
        ...state,
        isSubmitting: action.value,
      };

    case "RESET":
      return initialState;

    default:
      return state;
  }
}
```

This approach becomes useful when form transitions are complex and need to remain predictable.

# 🗁 Form Libraries

Several libraries provide specialized form-state management.

| Library | Main purpose |
| --- | --- |
| React Hook Form | Efficient form management with minimal unnecessary rendering |
| Formik | Form values, validation, and submission management |
| TanStack Form | Type-safe, flexible form-state management |
| Final Form | Subscription-based form-state management |
| Zod | Schema validation and type inference |
| Yup | Schema-based validation |

A form library and a validation library solve different problems.

For example:

* React Hook Form manages form interactions and state.
* Zod defines and validates data schemas.

They can be used together.

# 🗁 React Hook Form

React Hook Form is a popular library for managing forms in React.

It uses uncontrolled inputs by default and relies on refs to manage field registration.

Install:

```bash
npm install react-hook-form
```

Basic example:

```tsx
import { useForm } from "react-hook-form";

type FormValues = {
  name: string;
  email: string;
};

function RegistrationForm() {
  const {
    register,
    handleSubmit,
    formState: {
      errors,
      isSubmitting,
    },
  } = useForm<FormValues>();

  async function onSubmit(values: FormValues) {
    console.log(values);
  }

  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      <input
        {...register("name", {
          required: "Name is required",
        })}
        placeholder="Name"
      />

      {errors.name && (
        <p>{errors.name.message}</p>
      )}

      <input
        {...register("email", {
          required: "Email is required",
          pattern: {
            value: /^[^\s@]+@[^\s@]+\.[^\s@]+$/,
            message: "Invalid email address",
          },
        })}
        placeholder="Email"
      />

      {errors.email && (
        <p>{errors.email.message}</p>
      )}

      <button
        type="submit"
        disabled={isSubmitting}
      >
        Submit
      </button>
    </form>
  );
}
```

Important methods and properties include:

| API | Purpose |
| --- | --- |
| `register()` | Registers an input |
| `handleSubmit()` | Handles valid and invalid submissions |
| `watch()` | Observes field values |
| `getValues()` | Reads current form values |
| `setValue()` | Updates a field value |
| `reset()` | Resets form state |
| `setError()` | Sets a field or form error |
| `clearErrors()` | Clears errors |
| `formState.errors` | Contains validation errors |
| `formState.isDirty` | Indicates whether values changed |
| `formState.isValid` | Indicates validation status |
| `formState.isSubmitting` | Indicates an active submission |

React Hook Form is especially useful for larger forms where minimizing unnecessary rendering is important.

# 🗁 Schema Validation with Zod

Zod provides runtime validation using schemas.

Install:

```bash
npm install zod
```

Define a schema:

```tsx
import { z } from "zod";

const registrationSchema = z.object({
  name: z
    .string()
    .min(2, "Name must contain at least 2 characters"),

  email: z
    .string()
    .email("Enter a valid email address"),

  password: z
    .string()
    .min(8, "Password must contain at least 8 characters"),
});

type RegistrationValues = z.infer<
  typeof registrationSchema
>;
```

Validate data:

```tsx
const result = registrationSchema.safeParse({
  name: "Alex",
  email: "alex@example.com",
  password: "securepassword",
});

if (result.success) {
  console.log(result.data);
} else {
  console.log(result.error.issues);
}
```

`safeParse()` returns a structured success or failure result rather than throwing a validation exception.

The inferred TypeScript type can be reused across form components and API boundaries.

# 🗁 React Hook Form with Zod

The Zod resolver connects Zod schemas to React Hook Form.

Install:

```bash
npm install @hookform/resolvers
```

Example:

```tsx
import { z } from "zod";

import { zodResolver } from "@hookform/resolvers/zod";

import { useForm } from "react-hook-form";

const schema = z.object({
  name: z.string().min(2, "Name is too short"),

  email: z.string().email("Invalid email"),

  password: z.string().min(8, "Password is too short"),
});

type FormValues = z.infer<typeof schema>;

function RegistrationForm() {
  const {
    register,
    handleSubmit,
    formState: {
      errors,
      isSubmitting,
    },
  } = useForm<FormValues>({
    resolver: zodResolver(schema),
  });

  async function onSubmit(values: FormValues) {
    console.log(values);
  }

  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      <input
        {...register("name")}
        placeholder="Name"
      />

      {errors.name && (
        <p>{errors.name.message}</p>
      )}

      <input
        {...register("email")}
        placeholder="Email"
      />

      {errors.email && (
        <p>{errors.email.message}</p>
      )}

      <input
        type="password"
        {...register("password")}
        placeholder="Password"
      />

      {errors.password && (
        <p>{errors.password.message}</p>
      )}

      <button
        type="submit"
        disabled={isSubmitting}
      >
        Register
      </button>
    </form>
  );
}
```

This separates validation rules from form rendering while maintaining TypeScript type inference.

# 🗁 Asynchronous Validation

Some validation rules require checking information on a server.

Examples include:

* Whether an email address is already registered.
* Whether a username is available.
* Whether a coupon code is valid.
* Whether an invitation code exists.

Example:

```tsx
async function checkUsername(
  username: string
): Promise<boolean> {
  const response = await fetch(
    `/api/users/check-username?username=${encodeURIComponent(username)}`
  );

  if (!response.ok) {
    throw new Error("Unable to check username");
  }

  const result: {
    available: boolean;
  } = await response.json();

  return result.available;
}
```

Asynchronous validation should account for:

* Loading feedback.
* Network failures.
* Request cancellation.
* Race conditions.
* Debouncing frequent requests.

Most importantly, server-side validation must still enforce uniqueness and other business rules during final submission.

A username that appears available during a preliminary check may be claimed before the user submits the form.

# 🗁 Dependent Fields

Some fields depend on the value of another field.

Example:

```text
Country
   |
   v
State / Province
   |
   v
City
```

Changing the country may invalidate the selected state and city.

A form should reset dependent values when their parent value changes.

```tsx
function handleCountryChange(
  country: string
) {
  setValues((current) => ({
    ...current,
    country,
    state: "",
    city: "",
  }));
}
```

This prevents inconsistent form data.

Dependent fields are common in:

* Address forms.
* Product configuration.
* Category selection.
* Organization settings.
* Multi-step applications.

# 🗁 Multi-Step Forms

A multi-step form divides a larger form into smaller sections.

Example:

```text
Personal Information
         |
         v
Contact Information
         |
         v
Address Information
         |
         v
Review Information
         |
         v
Submit
```

A multi-step form usually maintains:

* Current step.
* Field values across steps.
* Validation for each step.
* Navigation state.
* Submission status.
* Completion status.

Example:

```tsx
const [step, setStep] = useState(1);

const [values, setValues] = useState({
  name: "",
  email: "",
  address: "",
});
```

Move between steps:

```tsx
function nextStep() {
  setStep((current) => current + 1);
}

function previousStep() {
  setStep((current) => Math.max(1, current - 1));
}
```

Validate the current step before allowing navigation to the next step.

Avoid unmounting steps in a way that unintentionally loses their values.

# 🗁 Form Accessibility

Accessible forms help users understand, navigate, and complete form interactions.

Important practices:

* Associate labels with inputs.
* Use appropriate input types.
* Provide clear instructions.
* Identify errors in text.
* Connect errors with their fields.
* Preserve keyboard navigation.
* Provide visible focus indicators.
* Announce important submission feedback.
* Avoid relying only on color to indicate errors.

Example:

```tsx
function AccessibleEmailField() {
  const error = "Enter a valid email address";

  return (
    <div>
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

      <p id="email-error" role="alert">
        {error}
      </p>
    </div>
  );
}
```

The `aria-describedby` attribute associates the error message with its input.

# 🗁 Form Security

Forms often handle sensitive user information.

Important practices:

* Validate input on the server.
* Sanitize data where appropriate for its intended use.
* Use authentication and authorization for protected operations.
* Never trust client-side validation alone.
* Avoid exposing passwords or sensitive values in logs.
* Use secure transport through HTTPS.
* Apply CSRF protections where applicable.
* Implement rate limiting for sensitive endpoints.
* Avoid placing sensitive form values in URLs.
* Use secure session and cookie practices.

Client-side validation improves usability, but backend validation enforces application rules.

# 🗁 Common Form State Mistakes

| Mistake | Problem | Better approach |
| --- | --- | --- |
| Managing every field independently without structure | Repetitive state logic | Use a values object or form library |
| Showing errors immediately for untouched fields | Poor user experience | Track touched state |
| Validating only on the client | Invalid data can reach the backend | Validate on the server |
| Forgetting submission status | Users may submit repeatedly | Track pending submissions |
| Not handling failed requests | Users receive no useful feedback | Display appropriate errors |
| Resetting only input values | Stale errors and touched state remain | Reset the complete form state |
| Duplicating validation rules | Rules can become inconsistent | Use shared schemas |
| Ignoring dependent fields | Form data can become inconsistent | Reset dependent values |
| Losing values between steps | Multi-step forms become frustrating | Preserve form state |
| Using incorrect input types | Poor browser and accessibility support | Use semantic HTML input types |
| Ignoring async validation races | Outdated responses can overwrite current results | Cancel or sequence requests |

# 🗁 Form State Best Practices

* Choose controlled or uncontrolled inputs according to requirements.
* Keep related field values in a coherent state structure.
* Track touched and dirty state when useful.
* Separate validation logic from rendering.
* Validate data on both client and server.
* Display clear loading, success, and error feedback.
* Prevent accidental duplicate submissions.
* Reset all relevant form state when appropriate.
* Use schema validation for complex data structures.
* Preserve values across multi-step forms.
* Handle asynchronous validation carefully.
* Use accessible labels and error messages.
* Avoid introducing a form library for unnecessarily simple forms.
* Choose a form library when its lifecycle and validation features reduce complexity.

# 🗁 Practical Exercise: Build a Registration Form

Create a registration form using React state.

Requirements:

* Name, email, and password fields.
* Controlled inputs.
* Required-field validation.
* Email validation.
* Password-length validation.
* Touched-field tracking.
* Submission loading state.
* Success and error feedback.
* Reset functionality.

# 🗁 Practical Exercise: Build a React Hook Form

Create the same registration form using React Hook Form and Zod.

Requirements:

* Define a reusable validation schema.
* Infer TypeScript types from the schema.
* Display field-specific errors.
* Handle asynchronous submission.
* Disable the submit button while submitting.
* Compare the implementation with the manual React state version.

# 🗁 Practical Exercise: Build a Multi-Step Checkout Form

Create a checkout form with multiple steps.

Requirements:

* Personal information.
* Delivery address.
* Order review.
* Step-specific validation.
* Previous and Next navigation.
* Persistent values between steps.
* Final submission.
* Loading and success states.
* Accessible error feedback.

# 🗁 Key Takeaways

* Form state manages field values, validation, interaction, and submission.
* Common form state includes values, errors, touched, dirty, and submission status.
* Controlled inputs use React state as their source of truth.
* Uncontrolled inputs maintain their values in the DOM.
* Validation can occur on change, blur, or submission.
* Touched state helps control when errors appear.
* Dirty state indicates whether values have changed.
* `useReducer` can organize complex form transitions.
* React Hook Form provides efficient form management.
* Zod provides schema-based runtime validation and TypeScript inference.
* Async validation requires careful handling of loading states and race conditions.
* Multi-step forms should preserve values across steps.
* Accessible forms require semantic labels, clear errors, and keyboard support.
* Backend validation and security remain essential.

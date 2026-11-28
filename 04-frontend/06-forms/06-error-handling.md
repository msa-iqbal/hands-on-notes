# Form Error Handling

Form error handling is the process of identifying, managing, and communicating problems that occur while users interact with forms or submit data.

A form can fail for several reasons:

* Required fields are empty.
* Input values do not satisfy validation rules.
* An API rejects the submitted data.
* The user's session has expired.
* A network request fails.
* The server encounters an unexpected error.
* A file upload exceeds the allowed size.
* The requested operation is no longer available.

Good error handling helps users understand what happened, correct problems, and continue without losing their work.

Error handling is closely related to form validation, but they are not the same.

**Validation** determines whether input satisfies defined rules.

**Error handling** manages failures and communicates what users should do next.

For example:

* Validation: Email address is required.
* Error handling: The server could not process your registration because this email address is already registered.

A reliable form should handle both.

# 🗁 Categories of Form Errors

Understanding different error categories helps determine how each problem should be handled.

### 🖆 Client-Side Validation Errors

These errors occur when user input violates frontend validation rules.

Examples:

* Required field is empty.
* Email format is invalid.
* Password is too short.
* Password confirmation does not match.
* Quantity is outside the permitted range.

Example:

```typescript
function validateEmail(email: string): string {
  if (!email.trim()) {
    return "Email is required.";
  }

  if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email)) {
    return "Enter a valid email address.";
  }

  return "";
}
```

Client-side errors should be displayed near the relevant fields.

### 🖆 Server-Side Validation Errors

These errors occur when the backend rejects submitted values.

Examples:

* Email address already exists.
* Username is unavailable.
* Product quantity exceeds available stock.
* A discount code has expired.
* A required business condition is not satisfied.

The frontend should display backend validation errors without assuming that its own validation rules are sufficient.

### 🖆 Network Errors

Network errors occur when the browser cannot complete a request successfully.

Examples:

* Internet connection is unavailable.
* Request times out.
* DNS resolution fails.
* Server cannot be reached.
* Connection is interrupted.

A network error should not be displayed as an ordinary field validation error.

Instead, show a form-level message that explains the submission could not be completed.

### 🖆 Authentication and Authorization Errors

These errors occur when the user is not authenticated or does not have permission to perform an operation.

Common HTTP statuses include:

* `401 Unauthorized`: Authentication is missing or invalid.
* `403 Forbidden`: The request is understood but the user is not permitted to perform the operation.

The application may need to request reauthentication or explain that the operation is unavailable.

### 🖆 Server Errors

Server errors occur when the backend cannot complete the operation.

Examples:

* Internal application exception.
* Database unavailable.
* Dependency service failure.
* Unexpected processing error.

HTTP `500 Internal Server Error` is a common example.

Users should receive a useful, non-sensitive message rather than a raw stack trace.

### 🖆 File Upload Errors

File uploads introduce additional error categories:

* File is too large.
* File type is unsupported.
* File content is invalid.
* Upload is interrupted.
* Storage service fails.
* User does not have upload permission.

These errors should identify the affected file whenever possible.

# 🗁 Field-Level and Form-Level Errors

Errors can be displayed at different levels depending on their scope.

### 🖆 Field-Level Errors

A field-level error relates to one specific input.

Example:

```tsx
<label htmlFor="email">Email</label>

<input
  id="email"
  type="email"
  aria-invalid={Boolean(errors.email)}
  aria-describedby={errors.email ? "email-error" : undefined}
/>

{errors.email && (
  <p id="email-error">{errors.email}</p>
)}
```

Examples:

* Email is required.
* Password must contain at least eight characters.
* Username is already taken.

Field-level errors should appear close to the relevant controls.

### 🖆 Form-Level Errors

A form-level error affects the entire submission or operation.

Examples:

* Unable to connect to the server.
* Your session has expired.
* The form could not be submitted.
* Something unexpected happened.

Example:

```tsx
{formError && (
  <div role="alert">
    {formError}
  </div>
)}
```

Form-level errors should be visible without requiring users to search through individual fields.

### 🖆 Error Summary

For large forms, display a summary of validation failures near the beginning of the form.

Example:

```tsx
<div role="alert">
  <h3>Please correct the following errors:</h3>

  <ul>
    <li>
      <a href="#email">Enter a valid email address.</a>
    </li>

    <li>
      <a href="#password">Password must contain at least 8 characters.</a>
    </li>
  </ul>
</div>
```

Each error can link to its corresponding field.

This is particularly useful for long registration forms, checkout forms, and multi-section applications.

# 🗁 Managing Errors in React State

React applications commonly maintain separate state for:

* Form values.
* Field validation errors.
* Form-level errors.
* Submission status.

Example:

```tsx
import { useState } from "react";
import type { FormEvent } from "react";

type FormValues = {
  name: string;
  email: string;
};

type FormErrors = Partial<Record<keyof FormValues, string>>;

function RegistrationForm() {
  const [values, setValues] = useState<FormValues>({
    name: "",
    email: ""
  });

  const [errors, setErrors] = useState<FormErrors>({});
  const [formError, setFormError] = useState("");

  function validate(values: FormValues): FormErrors {
    const errors: FormErrors = {};

    if (!values.name.trim()) {
      errors.name = "Name is required.";
    }

    if (!values.email.trim()) {
      errors.email = "Email is required.";
    } else if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(values.email)) {
      errors.email = "Enter a valid email address.";
    }

    return errors;
  }

  function handleSubmit(event: FormEvent<HTMLFormElement>) {
    event.preventDefault();

    const validationErrors = validate(values);

    setErrors(validationErrors);
    setFormError("");

    if (Object.keys(validationErrors).length > 0) {
      return;
    }

    console.log("Submitting:", values);
  }

  return (
    <form onSubmit={handleSubmit} noValidate>
      {formError && (
        <div role="alert">
          {formError}
        </div>
      )}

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

      <button type="submit">Register</button>
    </form>
  );
}
```

Keeping field errors and form-level errors separate makes the component easier to maintain.

# 🗁 Clearing and Updating Errors

Errors should be updated when users correct their input.

There are several common strategies.

### 🖆 Clear an Error on Change

```tsx
function handleEmailChange(value: string) {
  setValues((previous) => ({
    ...previous,
    email: value
  }));

  setErrors((previous) => ({
    ...previous,
    email: undefined
  }));
}
```

This removes the previous error when the user starts editing.

However, clearing the error does not prove that the new value is valid.

Validation should run again at the appropriate time.

### 🖆 Revalidate on Change

```tsx
function handleEmailChange(value: string) {
  setValues((previous) => ({
    ...previous,
    email: value
  }));

  const error = validateEmail(value);

  setErrors((previous) => ({
    ...previous,
    email: error || undefined
  }));
}
```

This provides immediate feedback.

Use touched state or another validation timing strategy to avoid showing errors too early.

### 🖆 Clear Form-Level Errors

A form-level submission error may become irrelevant when the user changes the form.

```tsx
function handleChange() {
  setFormError("");
}
```

For example, after correcting a field that caused a server rejection, the previous submission message should not remain indefinitely.

# 🗁 Handling API Errors

Forms frequently submit data through HTTP requests.

A robust submission handler should account for:

* Successful responses.
* Validation failures.
* Authentication failures.
* Network failures.
* Unexpected server responses.

Example:

```tsx
import { useState } from "react";
import type { FormEvent } from "react";

type RegistrationValues = {
  name: string;
  email: string;
  password: string;
};

type ApiErrorResponse = {
  message?: string;
  errors?: Record<string, string>;
};

function RegistrationForm() {
  const [values, setValues] = useState<RegistrationValues>({
    name: "",
    email: "",
    password: ""
  });

  const [fieldErrors, setFieldErrors] = useState<
    Record<string, string>
  >({});

  const [formError, setFormError] = useState("");
  const [successMessage, setSuccessMessage] = useState("");
  const [isSubmitting, setIsSubmitting] = useState(false);

  async function handleSubmit(event: FormEvent<HTMLFormElement>) {
    event.preventDefault();

    setFieldErrors({});
    setFormError("");
    setSuccessMessage("");
    setIsSubmitting(true);

    try {
      const response = await fetch("/api/register", {
        method: "POST",
        headers: {
          "Content-Type": "application/json"
        },
        body: JSON.stringify(values)
      });

      const data: unknown = await response.json().catch(() => null);

      if (!response.ok) {
        const errorData = data as ApiErrorResponse | null;

        if (response.status === 400 || response.status === 422) {
          setFieldErrors(errorData?.errors ?? {});
          setFormError(
            errorData?.message ?? "Please correct the submitted information."
          );

          return;
        }

        if (response.status === 401) {
          setFormError("Your session has expired. Please sign in again.");
          return;
        }

        if (response.status === 403) {
          setFormError("You are not permitted to perform this operation.");
          return;
        }

        throw new Error("Registration request failed.");
      }

      setSuccessMessage("Registration completed successfully.");

      setValues({
        name: "",
        email: "",
        password: ""
      });
    } catch {
      setFormError(
        "Unable to complete registration. Please try again."
      );
    } finally {
      setIsSubmitting(false);
    }
  }

  return (
    <form onSubmit={handleSubmit}>
      {formError && (
        <p role="alert">{formError}</p>
      )}

      {successMessage && (
        <p role="status">{successMessage}</p>
      )}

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
      />

      {fieldErrors.name && (
        <p>{fieldErrors.name}</p>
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
      />

      {fieldErrors.email && (
        <p>{fieldErrors.email}</p>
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
      />

      {fieldErrors.password && (
        <p>{fieldErrors.password}</p>
      )}

      <button type="submit" disabled={isSubmitting}>
        {isSubmitting ? "Submitting..." : "Register"}
      </button>
    </form>
  );
}
```

This example demonstrates the general submission flow.

In production, validate the API response structure instead of relying on an unchecked type assertion. A runtime schema is useful for validating responses received from an external or backend service.

Also, avoid clearing sensitive values indiscriminately. Reset only fields that should be cleared after a successful operation.

# 🗁 Understanding HTTP Status Codes

The HTTP status code helps determine how a failed form submission should be handled.

| Status | Meaning | Typical Form Behavior |
| --- | --- | --- |
| `200` | OK | Display successful result |
| `201` | Created | Confirm resource creation |
| `204` | No Content | Handle success without a response body |
| `400` | Bad Request | Display request or validation errors |
| `401` | Unauthorized | Request authentication |
| `403` | Forbidden | Explain that permission is insufficient |
| `404` | Not Found | Explain that the resource is unavailable |
| `409` | Conflict | Handle duplicate or conflicting data |
| `413` | Content Too Large | Explain upload or request size limits |
| `422` | Unprocessable Content | Display semantic validation errors |
| `429` | Too Many Requests | Explain rate limiting and retry behavior |
| `500` | Internal Server Error | Display a general failure message |
| `503` | Service Unavailable | Suggest trying again later |

Do not assume that every API uses exactly the same status-code conventions.

The frontend should follow the API's documented error contract.

# 🗁 Designing a Consistent API Error Response

A consistent backend response makes frontend error handling easier.

Example validation error:

```json
{
  "success": false,
  "message": "Validation failed.",
  "errors": {
    "email": "This email address is already registered.",
    "username": "This username is unavailable."
  }
}
```

Example general error:

```json
{
  "success": false,
  "message": "Unable to complete the request.",
  "code": "REQUEST_FAILED"
}
```

A useful API error contract should provide:

* A consistent response structure.
* An appropriate HTTP status.
* A human-readable message.
* Field-level errors when applicable.
* A stable machine-readable error code when useful.

Avoid exposing stack traces, database errors, internal paths, credentials, or sensitive implementation details.

# 🗁 Handling Errors with Zod

Zod can validate data and provide structured validation errors.

Example:

```typescript
import { z } from "zod";

const registrationSchema = z.object({
  name: z.string().trim().min(1, "Name is required."),
  email: z.email("Enter a valid email address."),
  password: z.string().min(8, "Password must contain at least 8 characters.")
});

const result = registrationSchema.safeParse({
  name: "",
  email: "invalid-email",
  password: "123"
});

if (!result.success) {
  const errors = result.error.issues.map((issue) => ({
    field: issue.path.join("."),
    message: issue.message
  }));

  console.log(errors);
}
```

Possible result:

```javascript
[
  {
    field: "name",
    message: "Name is required."
  },
  {
    field: "email",
    message: "Enter a valid email address."
  },
  {
    field: "password",
    message: "Password must contain at least 8 characters."
  }
]
```

For a backend API, these errors can be converted into a consistent response structure.

For a React form, they can be mapped into field-level feedback.

# 🗁 Handling Network Failures and Timeouts

A request can fail before the server returns an HTTP response.

For example, the browser may lose connectivity.

A network failure usually causes `fetch()` to reject its promise.

An HTTP error such as `400` or `500` does not automatically reject the promise. The application must inspect `response.ok` or `response.status`.

### 🖆 Basic Network Error Handling

```typescript
async function submitForm(values: unknown) {
  try {
    const response = await fetch("/api/submit", {
      method: "POST",
      headers: {
        "Content-Type": "application/json"
      },
      body: JSON.stringify(values)
    });

    if (!response.ok) {
      throw new Error(`Request failed: ${response.status}`);
    }

    return await response.json();
  } catch (error) {
    console.error("Submission failed:", error);

    throw new Error("Unable to submit the form.");
  }
}
```

### 🖆 Handling Request Timeouts

An `AbortController` can cancel a request after a specified timeout.

```typescript
async function submitWithTimeout(values: unknown) {
  const controller = new AbortController();

  const timeoutId = setTimeout(() => {
    controller.abort();
  }, 10000);

  try {
    const response = await fetch("/api/submit", {
      method: "POST",
      headers: {
        "Content-Type": "application/json"
      },
      body: JSON.stringify(values),
      signal: controller.signal
    });

    if (!response.ok) {
      throw new Error("Submission failed.");
    }

    return await response.json();
  } catch (error) {
    if (error instanceof Error && error.name === "AbortError") {
      throw new Error("The request timed out.");
    }

    throw error;
  } finally {
    clearTimeout(timeoutId);
  }
}
```

A timeout does not guarantee that the server stopped processing the operation. It only means the client stopped waiting for that request.

For operations such as payments or order creation, use appropriate idempotency mechanisms to avoid duplicate processing when a user retries.

# 🗁 Preventing Duplicate Form Submissions

Users may accidentally submit a form multiple times.

Common causes include:

* Double-clicking the submit button.
* Slow network responses.
* Repeated keyboard submission.
* Retrying while the original request is still processing.

A basic React solution uses submission state.

```tsx
import { useState } from "react";

function SubmitButton() {
  const [isSubmitting, setIsSubmitting] = useState(false);

  async function handleSubmit() {
    if (isSubmitting) {
      return;
    }

    setIsSubmitting(true);

    try {
      await submitForm();
    } finally {
      setIsSubmitting(false);
    }
  }

  return (
    <button
      type="button"
      onClick={handleSubmit}
      disabled={isSubmitting}
    >
      {isSubmitting ? "Submitting..." : "Submit"}
    </button>
  );
}
```

For a real form, use a submit handler and a form-level submission guard.

The disabled button improves the user experience, but backend idempotency is still important for operations where duplicate requests could cause damage.

# 🗁 Preserving Form Data After Errors

A common mistake is clearing all fields whenever submission fails.

This forces users to enter the same information again.

A better approach is to preserve entered values when:

* Validation fails.
* A network request fails.
* The server returns an ordinary submission error.
* A temporary service failure occurs.

Example:

```tsx
const [values, setValues] = useState({
  name: "",
  email: "",
  message: ""
});

async function handleSubmit() {
  try {
    await submitForm(values);

    setValues({
      name: "",
      email: "",
      message: ""
    });
  } catch {
    setFormError("Unable to submit your message.");
  }
}
```

Only clear the form after successful completion when that behavior is appropriate.

Sensitive fields, such as passwords or payment information, may need different handling according to the application's security and privacy requirements.

# 🗁 Accessibility in Error Handling

Error messages must be accessible to users who rely on keyboards, screen readers, or assistive technologies.

### 🖆 Use aria-invalid

Indicates that a field currently contains an invalid value.

```tsx
<input
  id="email"
  aria-invalid={Boolean(errors.email)}
/>
```

### 🖆 Use aria-describedby

Associates a field with its error message.

```tsx
<input
  id="email"
  aria-invalid="true"
  aria-describedby="email-error"
/>

<p id="email-error">
  Enter a valid email address.
</p>
```

### 🖆 Use role="alert"

For important form-level errors that need prompt announcement:

```tsx
<div role="alert">
  Your submission could not be completed.
</div>
```

Avoid applying `role="alert"` to every field error during typing. Excessive announcements can make forms difficult to use with screen readers.

### 🖆 Use role="status"

For non-urgent status updates:

```tsx
<p role="status">
  Your form has been submitted successfully.
</p>
```

### 🖆 Move Focus to Invalid Fields

After a failed submission, moving focus to the first invalid field can help users understand where to begin.

A simple example:

```tsx
import { useRef } from "react";

function EmailForm() {
  const emailRef = useRef<HTMLInputElement>(null);

  function handleInvalidSubmission() {
    emailRef.current?.focus();
  }

  return (
    <form>
      <label htmlFor="email">Email</label>

      <input
        ref={emailRef}
        id="email"
        type="email"
      />

      <button
        type="button"
        onClick={handleInvalidSubmission}
      >
        Focus Email
      </button>
    </form>
  );
}
```

In a real form, focus the first field identified by the validation process after errors have been rendered.

# 🗁 Error Handling in Multi-Step Forms

Multi-step forms require additional error management.

Example:

```text
Personal Information
        ↓
Contact Information
        ↓
Address Information
        ↓
Review and Submit
```

Each step may have its own validation requirements.

A good strategy is to:

* Validate the current step before allowing navigation.
* Preserve values when moving between steps.
* Display errors within the current step.
* Maintain a consistent form-level error state.
* Validate the complete data before final submission.

Example:

```typescript
function validateStep(
  step: number,
  values: Record<string, unknown>
) {
  switch (step) {
    case 1:
      return personalInformationSchema.safeParse(values);

    case 2:
      return contactInformationSchema.safeParse(values);

    case 3:
      return addressInformationSchema.safeParse(values);

    default:
      return { success: false };
  }
}
```

Each step should have a clearly defined schema.

The final submission should still validate the complete form data.

# 🗁 Handling File Upload Errors

File uploads require special error handling because they involve both browser-side and server-side operations.

Typical problems include:

* Unsupported extension.
* Invalid file content.
* File exceeds maximum size.
* Upload interrupted.
* Server rejects the file.
* Storage service becomes unavailable.

Example client-side size check:

```typescript
function validateFile(file: File): string {
  const maximumSize = 5 * 1024 * 1024;

  if (file.size > maximumSize) {
    return "File size must not exceed 5 MB.";
  }

  return "";
}
```

Example upload handler:

```typescript
async function uploadFile(file: File) {
  const formData = new FormData();

  formData.append("document", file);

  const response = await fetch("/api/upload", {
    method: "POST",
    body: formData
  });

  if (!response.ok) {
    throw new Error("File upload failed.");
  }

  return response.json();
}
```

Do not manually set the `Content-Type` header when sending `FormData` with `fetch()`.

The browser must generate the multipart boundary automatically.

The backend must independently validate file content, size, and permissions.

# 🗁 Error Boundaries vs Form Error Handling

React Error Boundaries and form error handling solve different problems.

### 🖆 Form Error Handling

Handles expected failures such as:

* Invalid values.
* API validation errors.
* Network failures.
* Rejected submissions.
* Upload errors.

These should normally be handled through state and `try/catch`.

### 🖆 React Error Boundaries

Error Boundaries catch certain errors thrown during rendering and lifecycle processing in descendant components.

They do not automatically catch:

* Event handler errors.
* Errors inside arbitrary asynchronous callbacks.
* Errors from ordinary promise rejections.

For example:

```tsx
async function handleSubmit() {
  try {
    await submitForm();
  } catch (error) {
    setFormError("Unable to submit the form.");
  }
}
```

An Error Boundary is not a replacement for this explicit error handling.

Error Boundaries are covered in greater detail in the React advanced topics.

# 🗁 Common Error Handling Mistakes

### 🖆 Showing Only Generic Errors

A generic message such as "Something went wrong" provides little guidance.

Use specific, actionable messages when the reason is known.

### 🖆 Displaying Raw Backend Errors

Do not expose database errors, stack traces, or internal implementation details to users.

Convert technical errors into appropriate user-facing messages.

### 🖆 Ignoring HTTP Status Codes

A failed response can have different meanings.

Handle validation failures, authentication errors, conflicts, rate limits, and server failures appropriately.

### 🖆 Treating Every Failure as a Validation Error

Network failures and server failures should not be displayed as incorrect field values.

Use field-level errors only when the problem relates to a specific field.

### 🖆 Clearing All Values After Failure

Preserve non-sensitive user input so users do not need to complete the form again.

### 🖆 Allowing Duplicate Requests

Disable repeated submissions while processing and use backend idempotency where necessary.

### 🖆 Ignoring Accessibility

Connect field errors to inputs and provide clear status updates.

### 🖆 Forgetting Unexpected Response Structures

APIs can return malformed, empty, or unexpected responses.

Validate important response data before using it.

# 🗁 Form Error Handling Best Practices

* Separate validation errors from submission errors.
* Keep field-level and form-level errors distinct.
* Use a consistent API error response format.
* Handle HTTP errors explicitly.
* Handle network failures separately.
* Display useful and actionable messages.
* Preserve entered values after failed submissions.
* Clear outdated errors when users correct their input.
* Prevent accidental duplicate submissions.
* Handle request timeouts and cancellation.
* Use runtime validation for untrusted API responses.
* Make error feedback accessible.
* Move focus to the first invalid field when appropriate.
* Avoid exposing internal server details.
* Use backend idempotency for sensitive operations.
* Test unexpected and malformed API responses.

# 🗁 Practical Exercises

### 🖆 Exercise: Build a Form Error State Manager

Create a React form containing:

* Name.
* Email.
* Password.

Requirements:

* Store values separately from errors.
* Display field-level errors.
* Display form-level errors.
* Clear outdated errors when appropriate.
* Preserve values after failed submission.

### 🖆 Exercise: Handle Backend Validation Errors

Create a registration API integration.

Requirements:

* Handle HTTP `400` and `422`.
* Map backend errors to their corresponding fields.
* Handle duplicate email errors.
* Display a general submission message.
* Preserve entered values.

### 🖆 Exercise: Handle Network Failures

Build a form that submits data to an API.

Requirements:

* Handle rejected fetch requests.
* Handle unsuccessful HTTP responses.
* Display a network error message.
* Add a request timeout.
* Restore the submit button after failure.

### 🖆 Exercise: Prevent Duplicate Submissions

Create an order form.

Requirements:

* Disable the submit button while processing.
* Display a loading state.
* Prevent repeated submissions.
* Handle server conflicts.
* Consider how backend idempotency protects order creation.

### 🖆 Exercise: Build an Accessible Error Summary

Create a form with several invalid fields.

Requirements:

* Display an error summary.
* Link each summary item to its field.
* Use `aria-invalid`.
* Use `aria-describedby`.
* Focus the first invalid field.
* Test keyboard navigation.

### 🖆 Exercise: Build a Multi-Step Form

Create a registration workflow with three steps.

Requirements:

* Personal information.
* Contact information.
* Account details.

Validation requirements:

* Validate each step independently.
* Prevent navigation when the current step is invalid.
* Preserve values between steps.
* Handle submission errors.
* Validate all data before final submission.

### 🖆 Exercise: Create a Complete API Error Contract

Design an API response format.

Requirements:

* Include a success indicator.
* Include a human-readable message.
* Include field-level errors.
* Include a machine-readable error code.
* Use appropriate HTTP status codes.
* Ensure sensitive internal details are not exposed.

# 🗁 Key Takeaways

* Form error handling manages failures throughout the form lifecycle.
* Validation errors, network errors, server errors, and authentication errors require different handling strategies.
* Field-level errors should be associated with individual controls.
* Form-level errors communicate submission or operation failures.
* React applications commonly manage values, errors, and submission status through state.
* HTTP status codes help determine the appropriate response.
* API error contracts should be consistent and predictable.
* Network failures must be handled separately from HTTP error responses.
* `AbortController` supports request cancellation and timeout handling.
* Duplicate submissions should be prevented where appropriate.
* User-entered values should generally be preserved after failed submissions.
* Accessible error feedback improves form usability.
* Error Boundaries do not replace explicit form submission error handling.
* Backend validation and secure error responses are essential for reliable applications.

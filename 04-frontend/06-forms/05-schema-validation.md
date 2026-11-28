# Schema Validation

Schema validation is the process of defining the expected structure, data types, constraints, and relationships of data in a reusable schema.

Instead of writing separate validation functions for every field, developers define a schema that describes what valid data should look like.

A schema can specify:

* Required and optional fields.
* Data types.
* Minimum and maximum values.
* String length constraints.
* Email and URL formats.
* Array and object structures.
* Nested objects.
* Conditional requirements.
* Relationships between fields.
* Custom validation rules.

For example, a registration form might require the following structure:

```typescript
type RegistrationData = {
  name: string;
  email: string;
  password: string;
  confirmPassword: string;
};
```

A TypeScript type describes the expected structure during development, but it does not validate data received at runtime.

Schema validation provides runtime validation.

This distinction is particularly important when working with:

* HTML forms.
* API requests.
* Database records.
* External services.
* JSON data.
* User-generated content.

# 🗁 Why Schema Validation Matters

As applications grow, manually maintaining validation functions becomes difficult.

Consider a registration form with several fields:

```javascript
function validateRegistration(values) {
  const errors = {};

  if (!values.name) {
    errors.name = "Name is required.";
  }

  if (!values.email) {
    errors.email = "Email is required.";
  }

  if (!values.password) {
    errors.password = "Password is required.";
  }

  return errors;
}
```

This approach works for small forms, but larger applications often require:

* Nested validation.
* Conditional fields.
* Cross-field validation.
* Reusable rules.
* Consistent error handling.
* Frontend and backend validation.
* TypeScript integration.

A schema provides a centralized definition of these requirements.

### 🖆 Benefits of Schema Validation

**Reusability**

The same schema can validate data in multiple components or API endpoints.

**Consistency**

Validation rules are defined in one place instead of being duplicated.

**Type safety**

Some schema libraries can infer TypeScript types directly from schemas.

**Maintainability**

Complex validation rules become easier to organize and test.

**Nested data support**

Schemas can describe deeply nested objects and arrays.

**Runtime validation**

Schemas can verify actual values received from external sources.

# 🗁 Schema Validation vs TypeScript Types

TypeScript and schema validation solve different problems.

### 🖆 TypeScript Type

```typescript
type User = {
  name: string;
  email: string;
  age: number;
};
```

This describes the expected structure of a user object during development.

However, TypeScript types are removed during compilation.

They cannot automatically validate incoming JSON.

Example:

```typescript
const response = await fetch("/api/user");

const user = await response.json() as User;
```

The `as User` assertion tells TypeScript to treat the value as a `User`.

It does not verify that the response actually contains valid user data.

### 🖆 Runtime Schema Validation

A schema validates the actual value.

```typescript
import { z } from "zod";

const userSchema = z.object({
  name: z.string(),
  email: z.email(),
  age: z.number()
});

const result = userSchema.safeParse({
  name: "Muhammad",
  email: "user@example.com",
  age: 25
});

if (result.success) {
  console.log(result.data);
} else {
  console.log(result.error.issues);
}
```

The schema checks the received value at runtime.

### 🖆 Comparison

| Feature | TypeScript | Schema Validation |
| --- | --- | --- |
| Purpose | Static type checking | Runtime data validation |
| Execution | Compile time | Runtime |
| Validates external JSON | No | Yes |
| Defines object structure | Yes | Yes |
| Validates constraints | Limited to types | Yes |
| Runtime error messages | No built-in validation | Supported |
| Type inference | Native | Supported by some libraries |

The strongest approach often combines both.

# 🗁 Popular Schema Validation Libraries

Several JavaScript and TypeScript libraries support schema validation.

### 🖆 Zod

<text> <escape>Zod</escape> </text> is a TypeScript-first schema validation library.

It provides:

* Runtime validation.
* Type inference.
* Object and array schemas.
* Custom validation.
* Transformations.
* Nested schemas.
* Integration with React Hook Form and backend frameworks.

Example:

```typescript
import { z } from "zod";

const userSchema = z.object({
  name: z.string(),
  age: z.number()
});

type User = z.infer<typeof userSchema>;
```

Zod is a strong choice for TypeScript applications that need a close relationship between runtime validation and static types.

### 🖆 Yup

<text> <escape>Yup</escape> </text> is a schema builder commonly used in JavaScript and React form applications.

Example:

```typescript
import * as yup from "yup";

const userSchema = yup.object({
  name: yup
    .string()
    .required("Name is required."),

  email: yup
    .string()
    .email("Enter a valid email.")
    .required("Email is required."),

  age: yup
    .number()
    .min(18, "You must be at least 18.")
    .required("Age is required.")
});
```

Yup supports transformations, asynchronous validation, and conditional rules.

### 🖆 Valibot

<text> <escape>Valibot</escape> </text> is a modular schema validation library designed with a small bundle footprint in mind.

Example:

```typescript
import * as v from "valibot";

const userSchema = v.object({
  name: v.pipe(
    v.string(),
    v.minLength(1, "Name is required.")
  ),

  email: v.pipe(
    v.string(),
    v.email("Enter a valid email.")
  )
});
```

Valibot uses composable validation actions.

### 🖆 Joi

<text> <escape>Joi</escape> </text> is a schema description and validation library often used in Node.js backend applications.

Example:

```javascript
const Joi = require("joi");

const userSchema = Joi.object({
  name: Joi.string().min(2).required(),

  email: Joi.string().email().required(),

  age: Joi.number().integer().min(18).required()
});
```

Joi is particularly useful for defining backend request validation rules.

### 🖆 Library Comparison

| Library | Main Strength | Common Use |
| --- | --- | --- |
| Zod | TypeScript integration | Full-stack TypeScript |
| Yup | Form-oriented validation | React forms |
| Valibot | Modular and composable | Frontend and backend |
| Joi | Expressive validation API | Node.js backends |

The best library depends on project requirements, ecosystem compatibility, bundle size, and team preferences.

# 🗁 Getting Started with Zod

Zod is a useful starting point for learning schema validation in TypeScript.

### 🖆 Installation

```bash
npm install zod
```

### 🖆 Importing Zod

```typescript
import { z } from "zod";
```

The `z` object provides methods for creating schemas.

### 🖆 Creating a Basic Schema

```typescript
const userSchema = z.object({
  name: z.string(),
  email: z.email(),
  age: z.number()
});
```

This schema describes an object containing:

* A string `name`.
* A valid email string.
* A numeric `age`.

### 🖆 Validating Data with parse()

The `parse()` method validates data and returns the validated value when successful.

```typescript
const user = userSchema.parse({
  name: "Muhammad",
  email: "user@example.com",
  age: 25
});

console.log(user);
```

If the value does not satisfy the schema, `parse()` throws a `ZodError`.

Example:

```typescript
const user = userSchema.parse({
  name: "Muhammad",
  email: "invalid-email",
  age: 25
});
```

This throws a validation error because the email is invalid.

Use `parse()` when throwing an exception for invalid data is appropriate.

### 🖆 Validating Data with safeParse()

`safeParse()` is useful when validation failure should be handled as an ordinary result.

```typescript
const result = userSchema.safeParse({
  name: "Muhammad",
  email: "invalid-email",
  age: 25
});

if (result.success) {
  console.log("Valid data:", result.data);
} else {
  console.log("Invalid data:", result.error.issues);
}
```

The result is a discriminated union.

When `success` is `true`, the validated data is available through `data`.

When `success` is `false`, validation issues are available through `error`.

This pattern is especially useful for form validation and API request processing.

# 🗁 String Validation

Zod provides several methods for validating strings.

### 🖆 Required String

```typescript
const nameSchema = z.string();
```

A string schema accepts string values, including an empty string.

If an empty string should be rejected, add a constraint.

```typescript
const nameSchema = z.string().min(1, "Name is required.");
```

### 🖆 Minimum Length

```typescript
const usernameSchema = z
  .string()
  .min(3, "Username must contain at least 3 characters.");
```

### 🖆 Maximum Length

```typescript
const usernameSchema = z
  .string()
  .max(20, "Username cannot exceed 20 characters.");
```

### 🖆 Length Range

```typescript
const usernameSchema = z
  .string()
  .min(3)
  .max(20);
```

### 🖆 Email Validation

```typescript
const emailSchema = z.email({
  error: "Enter a valid email address."
});
```

### 🖆 URL Validation

```typescript
const websiteSchema = z.url({
  error: "Enter a valid URL."
});
```

### 🖆 Regular Expression

```typescript
const usernameSchema = z.string().regex(
  /^[A-Za-z0-9_]+$/,
  "Only letters, numbers, and underscores are allowed."
);
```

### 🖆 Trimming Whitespace

```typescript
const nameSchema = z.string().trim().min(1);
```

The `.trim()` operation transforms the parsed output by removing surrounding whitespace.

For example:

```typescript
const result = nameSchema.parse("  Muhammad  ");

console.log(result);
```

Output:

```text
Muhammad
```

This distinction matters because schema parsing can transform values, not just validate them.

# 🗁 Number Validation

Zod supports numeric constraints.

### 🖆 Basic Number

```typescript
const ageSchema = z.number();
```

### 🖆 Integer

```typescript
const ageSchema = z.number().int();
```

### 🖆 Minimum and Maximum

```typescript
const ageSchema = z
  .number()
  .int()
  .min(18)
  .max(100);
```

### 🖆 Positive and Non-Negative Numbers

```typescript
const priceSchema = z.number().positive();

const quantitySchema = z.number().nonnegative();
```

### 🖆 Number from String Input

HTML form controls usually provide string values.

For example:

```typescript
const age = "25";
```

A normal `z.number()` schema does not accept this string.

Use `z.coerce.number()` when converting input values is appropriate.

```typescript
const ageSchema = z.coerce.number().int().min(18);
```

Example:

```typescript
const result = ageSchema.safeParse("25");

console.log(result);
```

The value is converted into a number before validation.

Be careful with coercion.

JavaScript converts an empty string to zero when using `Number("")`.

For a required numeric field, explicitly reject empty input rather than allowing an empty string to become a valid zero.

Example:

```typescript
const ageSchema = z
  .string()
  .trim()
  .min(1, "Age is required.")
  .pipe(
    z.coerce.number().int().min(18)
  );
```

This validates that the original input is non-empty before converting it.

# 🗁 Boolean Validation

A boolean schema accepts only boolean values.

```typescript
const activeSchema = z.boolean();
```

For a required terms acceptance field:

```typescript
const termsSchema = z.literal(true, {
  error: "You must accept the terms and conditions."
});
```

This rejects `false`.

It is useful for consent checkboxes where acceptance is mandatory.

# 🗁 Optional and Nullable Fields

Schema validation distinguishes between optional and nullable values.

### 🖆 Optional

An optional field may be absent or have the value `undefined`.

```typescript
const userSchema = z.object({
  name: z.string(),
  nickname: z.string().optional()
});
```

Both of these are valid:

```typescript
{
  name: "Muhammad"
}
```

```typescript
{
  name: "Muhammad",
  nickname: "Iqbal"
}
```

### 🖆 Nullable

A nullable field accepts `null`.

```typescript
const userSchema = z.object({
  name: z.string(),
  nickname: z.string().nullable()
});
```

Valid example:

```typescript
{
  name: "Muhammad",
  nickname: null
}
```

### 🖆 Optional and Nullable

A field can accept both missing values and `null`.

```typescript
const userSchema = z.object({
  nickname: z.string().nullable().optional()
});
```

Understanding these differences is important when validating API payloads and database records.

# 🗁 Object Validation

Objects are among the most common structures in form and API validation.

```typescript
const registrationSchema = z.object({
  name: z.string().min(1),
  email: z.email(),
  password: z.string().min(8)
});
```

Validate:

```typescript
const result = registrationSchema.safeParse({
  name: "Muhammad",
  email: "user@example.com",
  password: "securePassword123"
});

if (result.success) {
  console.log(result.data);
}
```

### 🖆 Nested Objects

Schemas can contain other schemas.

```typescript
const addressSchema = z.object({
  street: z.string().min(1),
  city: z.string().min(1),
  postalCode: z.string().min(3)
});

const userSchema = z.object({
  name: z.string().min(1),
  email: z.email(),
  address: addressSchema
});
```

Example:

```typescript
const user = {
  name: "Muhammad",
  email: "user@example.com",
  address: {
    street: "Main Road",
    city: "Gazipur",
    postalCode: "1700"
  }
};

const result = userSchema.safeParse(user);
```

The nested address is validated using its own schema.

# 🗁 Array Validation

Zod can validate arrays and their elements.

### 🖆 Basic Array

```typescript
const tagsSchema = z.array(z.string());
```

### 🖆 Array with Constraints

```typescript
const tagsSchema = z
  .array(z.string().min(1))
  .min(1, "At least one tag is required.")
  .max(5, "You can select up to 5 tags.");
```

### 🖆 Array of Objects

```typescript
const productSchema = z.object({
  name: z.string(),
  price: z.number().positive()
});

const productsSchema = z.array(productSchema);
```

Example:

```typescript
const products = [
  {
    name: "Keyboard",
    price: 45
  },
  {
    name: "Mouse",
    price: 25
  }
];

const result = productsSchema.safeParse(products);
```

Each array element must satisfy the product schema.

# 🗁 Enum and Literal Validation

Some fields should accept only a predefined set of values.

### 🖆 Enum

```typescript
const roleSchema = z.enum([
  "admin",
  "editor",
  "user"
]);
```

Valid values are limited to the declared options.

### 🖆 Literal

```typescript
const statusSchema = z.literal("published");
```

This schema accepts only the exact string `"published"`.

Literal validation is useful for fixed values and discriminated data structures.

# 🗁 Cross-Field Validation

Some validation rules depend on multiple properties.

Zod provides `.refine()` and `.superRefine()` for custom validation.

### 🖆 Password Confirmation

```typescript
const registrationSchema = z.object({
  password: z.string().min(8),

  confirmPassword: z.string()
}).refine(
  (data) => data.password === data.confirmPassword,
  {
    message: "Passwords do not match.",
    path: ["confirmPassword"]
  }
);
```

The `path` property associates the error with the confirmation field.

### 🖆 Date Range Validation

```typescript
const bookingSchema = z.object({
  startDate: z.date(),
  endDate: z.date()
}).refine(
  (data) => data.endDate > data.startDate,
  {
    message: "End date must be after start date.",
    path: ["endDate"]
  }
);
```

For HTML date inputs, values usually arrive as strings.

You can validate the date strings or transform them into date objects before applying date comparisons.

### 🖆 Multiple Custom Issues

Use `.superRefine()` when a validation rule needs to produce multiple issues.

```typescript
const passwordSchema = z.object({
  password: z.string()
}).superRefine((data, context) => {
  if (data.password.length < 8) {
    context.addIssue({
      code: "custom",
      path: ["password"],
      message: "Password must contain at least 8 characters."
    });
  }

  if (!/[0-9]/.test(data.password)) {
    context.addIssue({
      code: "custom",
      path: ["password"],
      message: "Password must contain at least one number."
    });
  }
});
```

This is useful when several independent conditions need separate error messages.

# 🗁 Conditional Validation

Some fields are required only under particular conditions.

Example:

* A company name is required when account type is `business`.
* A personal identification number is required for a particular account category.
* A delivery address is required when delivery is selected.

A refinement can implement this logic.

```typescript
const accountSchema = z.object({
  accountType: z.enum(["personal", "business"]),
  companyName: z.string().optional()
}).refine(
  (data) => {
    if (data.accountType === "business") {
      return Boolean(data.companyName?.trim());
    }

    return true;
  },
  {
    message: "Company name is required for business accounts.",
    path: ["companyName"]
  }
);
```

For more complex conditional structures, consider discriminated unions.

### 🖆 Discriminated Unions

```typescript
const accountSchema = z.discriminatedUnion("accountType", [
  z.object({
    accountType: z.literal("personal"),
    fullName: z.string().min(1)
  }),

  z.object({
    accountType: z.literal("business"),
    companyName: z.string().min(1),
    registrationNumber: z.string().min(1)
  })
]);
```

The `accountType` property determines which object structure is valid.

This is especially useful when different form selections require different fields.

# 🗁 Schema Transformation

Schema libraries can transform values during parsing.

This is useful when form input needs normalization.

### 🖆 Trimming Strings

```typescript
const usernameSchema = z.string().trim().min(3);
```

### 🖆 Lowercase Transformation

```typescript
const emailSchema = z
  .string()
  .trim()
  .toLowerCase()
  .pipe(z.email());
```

This normalizes the email string before validating it.

Whether an application should normalize a particular field depends on its business rules.

### 🖆 Custom Transformation

```typescript
const fullNameSchema = z
  .string()
  .transform((value) => value.trim());
```

### 🖆 Preprocessing

Preprocessing transforms a value before applying the target schema.

```typescript
const ageSchema = z.preprocess(
  (value) => {
    if (typeof value === "string" && value.trim() === "") {
      return undefined;
    }

    return value;
  },
  z.coerce.number().int().min(18)
);
```

This example treats an empty string as missing rather than silently converting it into zero.

Transformations should be predictable. Avoid modifying user input in ways that change its meaning unexpectedly.

# 🗁 Schema Composition and Reuse

Large applications often share validation rules across several features.

Instead of repeating the same definitions, create reusable schemas.

```typescript
import { z } from "zod";

const emailSchema = z.email();

const passwordSchema = z
  .string()
  .min(8)
  .max(100);

const userSchema = z.object({
  name: z.string().min(1),
  email: emailSchema,
  password: passwordSchema
});

const loginSchema = z.object({
  email: emailSchema,
  password: z.string().min(1)
});
```

### 🖆 Extending Object Schemas

```typescript
const baseUserSchema = z.object({
  name: z.string(),
  email: z.email()
});

const adminSchema = baseUserSchema.extend({
  permissions: z.array(z.string())
});
```

### 🖆 Picking Fields

```typescript
const publicUserSchema = baseUserSchema.pick({
  name: true
});
```

### 🖆 Omitting Fields

```typescript
const userUpdateSchema = baseUserSchema.omit({
  email: true
});
```

### 🖆 Partial Schemas

```typescript
const userUpdateSchema = baseUserSchema.partial();
```

`partial()` makes the object's fields optional.

These composition techniques are useful for separating registration, login, profile update, and administrative validation rules.

# 🗁 Inferring TypeScript Types from Schemas

One of Zod's important features is TypeScript type inference.

Instead of defining a type separately, derive it from the schema.

```typescript
import { z } from "zod";

const userSchema = z.object({
  name: z.string(),
  email: z.email(),
  age: z.number().int()
});

type User = z.infer<typeof userSchema>;
```

The inferred type is equivalent to:

```typescript
type User = {
  name: string;
  email: string;
  age: number;
};
```

This helps keep runtime validation and static typing aligned.

### 🖆 Input and Output Types

Schemas that transform data can have different input and output types.

```typescript
const ageSchema = z
  .string()
  .transform((value) => Number(value));

type AgeInput = z.input<typeof ageSchema>;

type AgeOutput = z.output<typeof ageSchema>;
```

The input type is `string`, while the output type is `number`.

This distinction is important when working with HTML form values.

# 🗁 Validation with React Hook Form and Zod

React Hook Form manages form state, while Zod defines validation rules.

The Zod resolver connects both libraries.

### 🖆 Installation

```bash
npm install react-hook-form zod @hookform/resolvers
```

### 🖆 Define the Schema

```typescript
import { z } from "zod";

export const registrationSchema = z.object({
  name: z
    .string()
    .trim()
    .min(1, "Name is required."),

  email: z
    .string()
    .trim()
    .pipe(z.email("Enter a valid email address.")),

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

export type RegistrationInput = z.input<
  typeof registrationSchema
>;

export type RegistrationOutput = z.output<
  typeof registrationSchema
>;
```

### 🖆 Integrate with React Hook Form

```tsx
import { useForm } from "react-hook-form";
import { zodResolver } from "@hookform/resolvers/zod";

import {
  registrationSchema,
  type RegistrationInput,
  type RegistrationOutput
} from "./registration-schema";

function RegistrationForm() {
  const {
    register,
    handleSubmit,
    formState: { errors, isSubmitting }
  } = useForm<RegistrationInput, unknown, RegistrationOutput>({
    resolver: zodResolver(registrationSchema),
    defaultValues: {
      name: "",
      email: "",
      password: "",
      confirmPassword: ""
    }
  });

  async function onSubmit(data: RegistrationOutput) {
    console.log("Validated data:", data);

    // Send the validated data to the backend.
  }

  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      <label htmlFor="name">Name</label>

      <input
        id="name"
        {...register("name")}
        aria-invalid={Boolean(errors.name)}
        aria-describedby={errors.name ? "name-error" : undefined}
      />

      {errors.name && (
        <p id="name-error">{errors.name.message}</p>
      )}

      <label htmlFor="email">Email</label>

      <input
        id="email"
        type="email"
        {...register("email")}
        aria-invalid={Boolean(errors.email)}
        aria-describedby={errors.email ? "email-error" : undefined}
      />

      {errors.email && (
        <p id="email-error">{errors.email.message}</p>
      )}

      <label htmlFor="password">Password</label>

      <input
        id="password"
        type="password"
        {...register("password")}
        aria-invalid={Boolean(errors.password)}
        aria-describedby={errors.password ? "password-error" : undefined}
      />

      {errors.password && (
        <p id="password-error">{errors.password.message}</p>
      )}

      <label htmlFor="confirmPassword">Confirm Password</label>

      <input
        id="confirmPassword"
        type="password"
        {...register("confirmPassword")}
        aria-invalid={Boolean(errors.confirmPassword)}
        aria-describedby={
          errors.confirmPassword
            ? "confirm-password-error"
            : undefined
        }
      />

      {errors.confirmPassword && (
        <p id="confirm-password-error">
          {errors.confirmPassword.message}
        </p>
      )}

      <button type="submit" disabled={isSubmitting}>
        {isSubmitting ? "Submitting..." : "Register"}
      </button>
    </form>
  );
}
```

The resolver executes the Zod schema and translates validation issues into React Hook Form errors.

The third generic parameter represents the parsed output type. This is useful when the schema transforms input values.

# 🗁 Schema Validation on the Backend

Schema validation is not limited to frontend forms.

It is equally useful when validating API requests.

Consider an Express API endpoint.

### 🖆 Define a Request Schema

```typescript
import { z } from "zod";

const createUserSchema = z.object({
  name: z.string().trim().min(1),
  email: z.email(),
  age: z.number().int().min(18)
});
```

### 🖆 Validate the Request Body

```typescript
import express from "express";

const app = express();

app.use(express.json());

app.post("/api/users", (req, res) => {
  const result = createUserSchema.safeParse(req.body);

  if (!result.success) {
    return res.status(400).json({
      message: "Validation failed.",
      errors: result.error.issues.map((issue) => ({
        path: issue.path,
        message: issue.message
      }))
    });
  }

  const user = result.data;

  return res.status(201).json({
    message: "User created successfully.",
    user
  });
});
```

The backend validates the request independently.

It uses `result.data`, which contains the validated and potentially transformed output.

This is preferable to trusting `req.body` directly.

### 🖆 Why Backend Validation Is Essential

A frontend schema improves the user experience, but it cannot establish the trustworthiness of incoming requests.

An API can be called by:

* A browser application.
* A mobile application.
* A command-line client.
* Another backend service.
* A custom script.

Every client must pass through backend validation.

# 🗁 Handling Schema Validation Errors

Validation errors should be converted into a structure that the frontend can display.

With Zod, validation issues contain information such as:

* `path`: The location of the invalid value.
* `message`: A human-readable description.
* `code`: The validation issue category.

Example:

```typescript
const result = registrationSchema.safeParse({
  name: "",
  email: "invalid",
  password: "123",
  confirmPassword: "456"
});

if (!result.success) {
  for (const issue of result.error.issues) {
    console.log({
      path: issue.path,
      message: issue.message
    });
  }
}
```

A simplified output might look like:

```javascript
[
  {
    path: ["name"],
    message: "Name is required."
  },
  {
    path: ["email"],
    message: "Enter a valid email address."
  },
  {
    path: ["password"],
    message: "Password must contain at least 8 characters."
  },
  {
    path: ["confirmPassword"],
    message: "Passwords do not match."
  }
]
```

A frontend can associate these errors with their corresponding fields.

For nested objects, the path may contain multiple segments.

Example:

```javascript
["address", "postalCode"]
```

This identifies the `postalCode` field inside the `address` object.

# 🗁 Asynchronous Schema Validation

Some validation rules require asynchronous operations.

For example, checking whether an email address is already registered.

Zod supports asynchronous refinements.

```typescript
const emailSchema = z.email().refine(
  async (email) => {
    const response = await fetch(
      `/api/emails/availability?email=${encodeURIComponent(email)}`
    );

    if (!response.ok) {
      throw new Error("Unable to check email availability.");
    }

    const result: { available: boolean } = await response.json();

    return result.available;
  },
  {
    message: "This email address is already registered."
  }
);
```

When a schema contains asynchronous refinements or transformations, use:

* `parseAsync()`
* `safeParseAsync()`

Example:

```typescript
const result = await emailSchema.safeParseAsync(
  "user@example.com"
);
```

Asynchronous schema validation should be used carefully.

Avoid performing expensive network requests every time the entire form is validated.

For user experience, it is often better to:

* Debounce availability checks.
* Validate after a field loses focus.
* Cache suitable results briefly.
* Cancel outdated requests.
* Recheck critical constraints on the backend during final submission.

The backend remains authoritative because availability can change between an earlier check and the final request.

# 🗁 Validation Modes and Form Performance

Schema validation can become expensive when a form contains many fields or complex asynchronous rules.

Choose an appropriate validation strategy.

Common approaches include:

**On submit**

Validate the entire schema when the user submits the form.

**On blur**

Validate a field when the user leaves it.

**On change**

Validate when the user modifies a field.

**On touched fields**

Validate fields after the user has interacted with them.

**On demand**

Validate only when a particular application action requires it.

For large forms, avoid unnecessary full-schema validation on every keystroke.

React Hook Form supports different validation modes through its `mode` and `reValidateMode` options.

Example:

```tsx
const form = useForm({
  resolver: zodResolver(registrationSchema),
  mode: "onBlur",
  reValidateMode: "onChange"
});
```

This validates fields on blur initially and revalidates them on change after submission behavior is triggered.

Choose a strategy that balances responsiveness and validation cost.

# 🗁 Organizing Schemas in a Project

As an application grows, keep schemas organized by feature or domain.

Example project structure:

```text
src/
├── features/
│   ├── auth/
│   │   ├── schemas/
│   │   │   ├── login.schema.ts
│   │   │   └── registration.schema.ts
│   │   ├── components/
│   │   │   └── registration-form.tsx
│   │   └── types/
│   │       └── auth.types.ts
│   │
│   └── products/
│       ├── schemas/
│       │   └── product.schema.ts
│       └── components/
│           └── product-form.tsx
│
├── shared/
│   └── schemas/
│       ├── email.schema.ts
│       └── pagination.schema.ts
│
└── main.tsx
```

Example shared email schema:

```typescript
import { z } from "zod";

export const emailSchema = z
  .string()
  .trim()
  .pipe(z.email("Enter a valid email address."));
```

A registration schema can reuse it:

```typescript
import { z } from "zod";
import { emailSchema } from "@/shared/schemas/email.schema";

export const loginSchema = z.object({
  email: emailSchema,
  password: z.string().min(1, "Password is required.")
});
```

Organizing schemas by domain makes validation rules easier to discover, reuse, and maintain.

# 🗁 Schema Validation Best Practices

* Define reusable schemas for recurring data structures.
* Use runtime validation for external data.
* Combine TypeScript types with runtime schemas.
* Prefer `safeParse()` when invalid input is an expected outcome.
* Use `parse()` when exceptions are appropriate.
* Keep frontend and backend validation rules consistent where practical.
* Always validate important data on the backend.
* Use meaningful, field-specific error messages.
* Handle optional and nullable values deliberately.
* Understand the difference between schema input and transformed output.
* Validate nested objects and arrays explicitly.
* Use refinements for cross-field business rules.
* Avoid excessive asynchronous validation.
* Prevent outdated asynchronous responses from replacing current results.
* Avoid silently coercing invalid or empty values into unintended values.
* Keep schemas organized by application feature or domain.
* Do not expose sensitive internal implementation details in validation errors.

# 🗁 Common Schema Validation Mistakes

### 🖆 Assuming TypeScript Types Validate Runtime Data

TypeScript types disappear during compilation.

Use a runtime schema for external data.

### 🖆 Treating Empty Strings as Missing Values

A string schema accepts `""` unless additional constraints are applied.

Use `.min(1)` or an appropriate transformation.

### 🖆 Confusing Optional and Nullable

An optional property may be absent.

A nullable property may contain `null`.

These are different data states.

### 🖆 Forgetting That Transformations Change Output

A schema can accept one type and produce another.

For example, a string may be transformed into a number.

Use `z.input` and `z.output` when both types matter.

### 🖆 Validating Only the Frontend

A client-side schema does not replace backend validation.

Validate every untrusted request at the server boundary.

### 🖆 Duplicating Schemas Unnecessarily

Duplicated schemas can become inconsistent.

Extract shared rules when they represent the same business requirement.

### 🖆 Overusing Custom Refinements

Custom refinements are useful, but excessive custom logic can make schemas difficult to understand.

Prefer built-in schema methods when they cover the requirement.

# 🗁 Practical Exercises

### 🖆 Exercise: Create a Registration Schema

Create a Zod schema containing:

* Name.
* Email.
* Username.
* Password.
* Confirm password.

Requirements:

* Name must not be empty.
* Email must have a valid format.
* Username must contain between 3 and 20 characters.
* Password must contain at least 8 characters.
* Confirmation must match the password.

### 🖆 Exercise: Build a Product Schema

Create a product schema containing:

* Product name.
* Description.
* Price.
* Stock quantity.
* Category.
* Tags.

Requirements:

* Name must be required.
* Description must have a maximum length.
* Price must be positive.
* Stock quantity must be a non-negative integer.
* Category must belong to a predefined set.
* Tags must be an array of strings.

### 🖆 Exercise: Create Nested Schemas

Create a user profile schema containing:

* Personal information.
* Contact information.
* Address.
* Preferences.

Requirements:

* Validate nested objects.
* Make optional fields optional.
* Allow explicitly nullable fields.
* Reuse common schemas.

### 🖆 Exercise: Implement Conditional Validation

Create a form with two account types:

* Personal.
* Business.

Requirements:

* Personal accounts require a full name.
* Business accounts require a company name and registration number.
* Use a discriminated union.
* Reject data that does not match the selected account type.

### 🖆 Exercise: Integrate Zod with React Hook Form

Build a registration form.

Requirements:

* Define a Zod schema.
* Infer TypeScript input and output types.
* Connect the schema using `zodResolver`.
* Display field-level errors.
* Handle submission state.
* Prevent invalid submission.

### 🖆 Exercise: Validate an API Request

Build an Express endpoint.

Requirements:

* Define a request schema.
* Validate `req.body`.
* Return HTTP 400 for invalid data.
* Return useful validation messages.
* Use parsed output rather than raw request data.
* Return HTTP 201 for successful creation.

### 🖆 Exercise: Validate External API Responses

Fetch data from an external API.

Requirements:

* Define a schema for the expected response.
* Parse the response using `safeParse()`.
* Handle invalid responses.
* Avoid assuming that the external API always returns the expected structure.

# 🗁 Key Takeaways

* Schema validation defines the expected structure and constraints of data.
* Runtime schemas validate actual values, unlike TypeScript types.
* Zod, Yup, Valibot, and Joi are popular validation libraries.
* Zod supports strings, numbers, booleans, objects, arrays, enums, and nested schemas.
* `parse()` throws an error when validation fails.
* `safeParse()` returns a structured success or failure result.
* Optional and nullable values represent different data states.
* `.refine()` and `.superRefine()` support custom validation rules.
* Discriminated unions support conditional object structures.
* Schema transformations can normalize or convert input values.
* `z.infer`, `z.input`, and `z.output` help integrate schemas with TypeScript.
* React Hook Form can integrate with Zod through `zodResolver`.
* Backend schemas provide an important boundary for validating untrusted requests.
* Asynchronous validation requires careful handling of network behavior.
* Reusable schemas improve consistency and maintainability across applications.

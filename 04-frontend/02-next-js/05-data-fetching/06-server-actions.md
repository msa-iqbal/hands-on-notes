# Server Actions in Next.js

Server Actions are asynchronous functions that execute on the server and allow Client Components and Server Components to trigger server-side operations.

They provide a convenient way to handle operations such as:

* Creating records.
* Updating records.
* Deleting records.
* Processing forms.
* Validating submitted data.
* Performing database operations.
* Revalidating cached data.
* Redirecting users after successful operations.

Server Actions reduce the need to create separate API endpoints for every application mutation.

# 🗁 Understanding Server Actions

A Server Action is an asynchronous function marked with the `"use server"` directive.

When a Client Component invokes a Server Action, Next.js communicates with the server to execute that function.

The server performs the requested operation and returns a serializable result.

For example:

```tsx
"use server";

export async function createUser(formData: FormData) {
  const name = formData.get("name");

  // Perform server-side operations.

  return {
    success: true,
    message: `User ${name} created successfully.`,
  };
}
```

The function executes on the server even when it is called from a Client Component.

# 🗁 Understanding the use server Directive

The `"use server"` directive tells Next.js that a function is a Server Function.

There are two common ways to define Server Actions.

**Module-level Server Actions**

Place `"use server"` at the top of a separate module.

```tsx
// app/actions/user.ts

"use server";

export async function createUser(formData: FormData) {
  // Server-side logic.
}
```

Every exported function in this module must follow the Server Function requirements.

This approach is useful when multiple components need to access the same actions.

**Inline Server Actions**

You can also define a Server Action inside a Server Component.

```tsx
// app/users/page.tsx

export default function UsersPage() {
  async function createUser(formData: FormData) {
    "use server";

    const name = formData.get("name");

    // Perform server-side operations.
  }

  return (
    <form action={createUser}>
      <input name="name" required />

      <button type="submit">
        Create User
      </button>
    </form>
  );
}
```

Inline Server Actions are useful when the operation belongs to a specific Server Component.

# 🗁 Creating a Server Actions Directory

For larger applications, keeping Server Actions organized in a dedicated directory improves maintainability.

Example structure:

```text
app/
├── actions/
│   ├── user.ts
│   ├── product.ts
│   └── order.ts
├── users/
│   ├── page.tsx
│   └── create-user-form.tsx
└── products/
    └── page.tsx
```

You can also organize actions inside feature-based directories.

```text
src/
├── features/
│   ├── users/
│   │   ├── actions/
│   │   │   └── create-user.ts
│   │   ├── components/
│   │   └── services/
│   └── products/
│       ├── actions/
│       ├── components/
│       └── services/
└── lib/
```

The best structure depends on the size and architecture of the application.

# 🗁 Using Server Actions with Forms

One of the most common uses of Server Actions is form submission.

A form can invoke a Server Action through its `action` attribute.

**Server Action:**

```tsx
// app/actions/user.ts

"use server";

export async function createUser(formData: FormData) {
  const name = formData.get("name");
  const email = formData.get("email");

  console.log({
    name,
    email,
  });
}
```

**Server Component:**

```tsx
// app/users/page.tsx

import { createUser } from "@/app/actions/user";

export default function UsersPage() {
  return (
    <form action={createUser}>
      <input
        type="text"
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
        Create User
      </button>
    </form>
  );
}
```

**How it works:**

* The user enters information.
* The browser submits the form.
* Next.js invokes the Server Action.
* The action receives a `FormData` object.
* The server processes the submitted information.

A Server Component can use this pattern without adding `"use client"`.

# 🗁 Understanding FormData

`FormData` is a browser API used to represent form fields and their values.

Server Actions commonly receive submitted form data through this object.

Example:

```tsx
"use server";

export async function createProduct(formData: FormData) {
  const name = formData.get("name");
  const price = formData.get("price");
  const description = formData.get("description");

  console.log({
    name,
    price,
    description,
  });
}
```

Useful FormData methods:

| Method | Description |
| --- | --- |
| `get()` | Retrieve the first value for a field |
| `getAll()` | Retrieve all values for a field |
| `has()` | Check whether a field exists |
| `set()` | Set a field value |
| `append()` | Add another value |
| `delete()` | Remove a field |

**Important:** Values returned by `FormData.get()` are `FormDataEntryValue` values, which can be strings or files.

Always validate their types before using them.

# 🗁 Validating Form Data

Never trust submitted form data.

Users can modify requests or bypass browser-side validation.

Validate all input on the server before performing database operations.

Example:

```tsx
"use server";

export async function createUser(formData: FormData) {
  const name = formData.get("name");
  const email = formData.get("email");

  if (typeof name !== "string" || !name.trim()) {
    throw new Error("Invalid name");
  }

  if (typeof email !== "string" || !email.includes("@")) {
    throw new Error("Invalid email");
  }

  // Continue with the validated values.
}
```

For production applications, schema validation libraries such as Zod can provide more comprehensive validation.

Example:

```tsx
"use server";

import { z } from "zod";

const userSchema = z.object({
  name: z.string().trim().min(2),
  email: z.string().email(),
});

export async function createUser(formData: FormData) {
  const parsed = userSchema.safeParse({
    name: formData.get("name"),
    email: formData.get("email"),
  });

  if (!parsed.success) {
    return {
      success: false,
      message: "Please provide valid user information.",
      errors: parsed.error.flatten().fieldErrors,
    };
  }

  const { name, email } = parsed.data;

  // Save the validated user.

  return {
    success: true,
    message: "User created successfully.",
  };
}
```

The `safeParse()` method returns a result describing whether validation succeeded.

It does not throw an exception for ordinary validation failures.

# 🗁 Handling Action State with useActionState

React provides the `useActionState` hook for managing the state returned by an action.

It is particularly useful for forms that need:

* Validation messages.
* Success messages.
* Submission feedback.
* Field-specific errors.
* Pending states.

The hook returns three values:

```tsx
const [state, formAction, pending] = useActionState(
  action,
  initialState
);
```

| Value | Description |
| --- | --- |
| `state` | Latest state returned by the action |
| `formAction` | Function used as the form action |
| `pending` | Indicates whether the action is pending |

**Server Action:**

```tsx
// app/actions/user.ts

"use server";

type FormState = {
  success: boolean;
  message: string;
};

export async function createUser(
  previousState: FormState,
  formData: FormData
): Promise<FormState> {
  const name = formData.get("name");

  if (
    typeof name !== "string" ||
    name.trim().length < 2
  ) {
    return {
      success: false,
      message: "Name must contain at least two characters.",
    };
  }

  // Save the user.

  return {
    success: true,
    message: "User created successfully.",
  };
}
```

**Client Component:**

```tsx
// app/users/create-user-form.tsx

"use client";

import { useActionState } from "react";
import { createUser } from "@/app/actions/user";

const initialState = {
  success: false,
  message: "",
};

export default function CreateUserForm() {
  const [state, formAction, pending] = useActionState(
    createUser,
    initialState
  );

  return (
    <form action={formAction}>
      <input
        type="text"
        name="name"
        placeholder="Enter your name"
        required
      />

      <button type="submit" disabled={pending}>
        {pending ? "Submitting..." : "Create User"}
      </button>

      {state.message && (
        <p role="status" aria-live="polite">
          {state.message}
        </p>
      )}
    </form>
  );
}
```

When using `useActionState`, the action receives the previous state as its first argument and `FormData` as its second argument.

Without `useActionState`, a form-bound Server Action generally receives `FormData` directly.

# 🗁 Displaying Field-Specific Validation Errors

A form often needs to display errors beside individual fields.

You can return structured validation errors from a Server Action.

**Server Action:**

```tsx
"use server";

import { z } from "zod";

const schema = z.object({
  name: z.string().trim().min(2, "Name is too short."),
  email: z.string().email("Enter a valid email."),
});

type FormState = {
  success: boolean;
  message: string;
  errors?: {
    name?: string[];
    email?: string[];
  };
};

export async function createUser(
  previousState: FormState,
  formData: FormData
): Promise<FormState> {
  const result = schema.safeParse({
    name: formData.get("name"),
    email: formData.get("email"),
  });

  if (!result.success) {
    return {
      success: false,
      message: "Please correct the form errors.",
      errors: result.error.flatten().fieldErrors,
    };
  }

  // Save the validated user.

  return {
    success: true,
    message: "User created successfully.",
  };
}
```

**Client Component:**

```tsx
"use client";

import { useActionState } from "react";
import { createUser } from "@/app/actions/user";

const initialState = {
  success: false,
  message: "",
};

export default function CreateUserForm() {
  const [state, formAction, pending] = useActionState(
    createUser,
    initialState
  );

  return (
    <form action={formAction}>
      <div>
        <label htmlFor="name">Name</label>

        <input
          id="name"
          name="name"
          type="text"
        />

        {state.errors?.name?.map((error) => (
          <p key={error} role="alert">
            {error}
          </p>
        ))}
      </div>

      <div>
        <label htmlFor="email">Email</label>

        <input
          id="email"
          name="email"
          type="email"
        />

        {state.errors?.email?.map((error) => (
          <p key={error} role="alert">
            {error}
          </p>
        ))}
      </div>

      <button type="submit" disabled={pending}>
        {pending ? "Saving..." : "Save User"}
      </button>

      {state.message && (
        <p role="status">{state.message}</p>
      )}
    </form>
  );
}
```

For production forms, also consider associating errors with their inputs using `aria-describedby` and `aria-invalid`.

# 🗁 Understanding useFormStatus

React provides `useFormStatus` from `react-dom`.

It allows a component nested inside a form to access the form's submission status.

Example:

```tsx
"use client";

import { useFormStatus } from "react-dom";

export function SubmitButton() {
  const { pending } = useFormStatus();

  return (
    <button type="submit" disabled={pending}>
      {pending ? "Submitting..." : "Submit"}
    </button>
  );
}
```

**Usage:**

```tsx
import { createUser } from "@/app/actions/user";
import { SubmitButton } from "@/components/submit-button";

export default function CreateUserPage() {
  return (
    <form action={createUser}>
      <input name="name" required />

      <SubmitButton />
    </form>
  );
}
```

`useFormStatus` must be called inside a component rendered within the form it tracks.

Calling it in the same component that creates the form will not track that form's submission.

# 🗁 Using Server Actions for Database Operations

Server Actions can execute database operations directly on the server.

For example, an application can use Prisma to create a user.

```tsx
// app/actions/user.ts

"use server";

import { prisma } from "@/lib/prisma";
import { z } from "zod";

const schema = z.object({
  name: z.string().trim().min(2),
  email: z.string().email(),
});

export async function createUser(formData: FormData) {
  const result = schema.safeParse({
    name: formData.get("name"),
    email: formData.get("email"),
  });

  if (!result.success) {
    return {
      success: false,
      message: "Invalid user information.",
    };
  }

  const user = await prisma.user.create({
    data: result.data,
  });

  return {
    success: true,
    message: "User created successfully.",
    userId: user.id,
  };
}
```

The database operation runs on the server.

The database connection and credentials should remain in server-only modules.

Also enforce authentication and authorization before allowing the operation.

# 🗁 Authentication and Authorization in Server Actions

Server Actions are accessible through network requests.

The fact that an action is called from a protected page or hidden button does not make the action secure.

Every action must independently verify whether the current user is allowed to perform the requested operation.

Example:

```tsx
"use server";

import { auth } from "@/lib/auth";
import { prisma } from "@/lib/prisma";

export async function deleteUser(userId: string) {
  const session = await auth();

  if (!session?.user?.id) {
    return {
      success: false,
      message: "You must sign in first.",
    };
  }

  if (session.user.role !== "ADMIN") {
    return {
      success: false,
      message: "You are not allowed to delete users.",
    };
  }

  await prisma.user.delete({
    where: {
      id: userId,
    },
  });

  return {
    success: true,
    message: "User deleted successfully.",
  };
}
```

This example assumes the authentication system provides a trusted server-side role.

In production, also validate the identifier, enforce relevant business rules, and handle database failures.

# 🗁 Updating Cached Data with revalidatePath

When a Server Action changes data, previously rendered or cached content may need to be refreshed.

Next.js provides `revalidatePath()` from `next/cache`.

Example:

```tsx
"use server";

import { revalidatePath } from "next/cache";
import { prisma } from "@/lib/prisma";

export async function createProduct(formData: FormData) {
  const name = formData.get("name");

  if (typeof name !== "string" || !name.trim()) {
    return {
      success: false,
      message: "Product name is required.",
    };
  }

  await prisma.product.create({
    data: {
      name: name.trim(),
    },
  });

  revalidatePath("/products");

  return {
    success: true,
    message: "Product created successfully.",
  };
}
```

`revalidatePath("/products")` marks the relevant path for revalidation.

This is useful when a mutation changes data displayed by a page.

# 🗁 Updating Cached Data with revalidateTag

When multiple pages depend on the same cached data, cache tags can help invalidate related entries.

Example:

```tsx
// app/actions/product.ts

"use server";

import { revalidateTag } from "next/cache";
import { prisma } from "@/lib/prisma";

export async function createProduct(formData: FormData) {
  const name = formData.get("name");

  if (typeof name !== "string" || !name.trim()) {
    return {
      success: false,
      message: "Product name is required.",
    };
  }

  await prisma.product.create({
    data: {
      name: name.trim(),
    },
  });

  revalidateTag("products", "max");

  return {
    success: true,
    message: "Product created successfully.",
  };
}
```

A corresponding data request can use the same tag:

```tsx
const response = await fetch(
  "https://api.example.com/products",
  {
    next: {
      tags: ["products"],
    },
  }
);
```

In this example, `"max"` uses a stale-while-revalidate cache profile.

For immediate expiration in a Server Action, Next.js also provides `updateTag()`.

Choose the invalidation method according to the consistency requirements of the application.

# 🗁 Redirecting After a Successful Action

Next.js provides `redirect()` from `next/navigation`.

It can redirect users after a successful mutation.

Example:

```tsx
"use server";

import { redirect } from "next/navigation";
import { prisma } from "@/lib/prisma";

export async function createProduct(formData: FormData) {
  const name = formData.get("name");

  if (typeof name !== "string" || !name.trim()) {
    return {
      success: false,
      message: "Product name is required.",
    };
  }

  const product = await prisma.product.create({
    data: {
      name: name.trim(),
    },
  });

  redirect(`/products/${product.id}`);
}
```

After creating the product, the user is redirected to its detail page.

**Important:** `redirect()` throws a special control-flow exception internally.

Do not accidentally swallow it inside a broad `try/catch`.

When using `try/catch`, place `redirect()` outside the `try` block or rethrow the redirect exception using the appropriate Next.js mechanism.

# 🗁 Handling Unexpected Errors in Server Actions

Expected failures should generally be returned as structured state.

Unexpected failures should be handled separately.

Example:

```tsx
"use server";

import { prisma } from "@/lib/prisma";

export async function createProduct(formData: FormData) {
  const name = formData.get("name");

  if (typeof name !== "string" || !name.trim()) {
    return {
      success: false,
      message: "Product name is required.",
    };
  }

  try {
    await prisma.product.create({
      data: {
        name: name.trim(),
      },
    });

    return {
      success: true,
      message: "Product created successfully.",
    };
  } catch (error) {
    console.error("Product creation failed:", error);

    return {
      success: false,
      message: "Unable to create the product.",
    };
  }
}
```

This example handles an unexpected database failure without exposing internal details.

For applications that need route-level recovery, unexpected exceptions can instead be allowed to propagate to the appropriate error boundary.

# 🗁 Returning Serializable Data

Server Actions communicate between the server and client.

Their arguments and return values must be compatible with React's serialization requirements.

Good return values include:

```tsx
return {
  success: true,
  message: "Operation completed.",
  user: {
    id: "user-123",
    name: "John",
  },
};
```

Avoid returning:

* Database connection instances.
* Class instances with unsupported serialization behavior.
* Functions.
* Sensitive internal objects.
* Unnecessary private database fields.

Return only the information required by the client.

# 🗁 File Uploads with Server Actions

Server Actions can receive files through `FormData`.

Example:

```tsx
"use server";

export async function uploadFile(formData: FormData) {
  const file = formData.get("file");

  if (!(file instanceof File) || file.size === 0) {
    return {
      success: false,
      message: "Please select a file.",
    };
  }

  if (file.size > 5 * 1024 * 1024) {
    return {
      success: false,
      message: "File must be smaller than 5 MB.",
    };
  }

  // Validate file type and content.
  // Upload the file to approved storage.

  return {
    success: true,
    message: "File uploaded successfully.",
  };
}
```

**Important considerations:**

* Validate file size on the server.
* Validate the actual file type and content.
* Generate safe storage filenames.
* Avoid trusting the original filename.
* Store uploads outside the public application directory when appropriate.
* Use object storage for larger production workloads.
* Configure Server Action request-size limits when necessary.

The example validates basic conditions but does not implement persistent file storage.

# 🗁 Server Actions vs Route Handlers

Both Server Actions and Route Handlers can perform server-side operations, but they serve different purposes.

| Feature | Server Actions | Route Handlers |
| --- | --- | --- |
| Primary purpose | Server-side mutations | HTTP endpoints |
| Invocation | Action references and forms | HTTP requests |
| HTTP methods | Managed by Next.js | GET, POST, PUT, PATCH, DELETE, etc. |
| Form integration | Native form action support | Requires request handling |
| External API clients | Not intended as a general API | Suitable |
| HTTP response control | Managed by framework | Explicit |
| Typical use | Application mutations | Public or internal APIs |

**Use Server Actions when:**

* A React form needs to create or update data.
* A user performs an application mutation.
* A Server or Client Component needs to invoke server-side logic.
* You want integrated form state and pending-state handling.

**Use Route Handlers when:**

* Building REST-style APIs.
* Integrating with third-party services.
* Supporting external HTTP clients.
* Handling webhooks.
* Exposing endpoints for mobile applications or other systems.

Server Actions are not a replacement for every API endpoint.

# 🗁 Security Best Practices

Server Actions must be treated as exposed server entry points.

Follow these practices:

* Authenticate users inside sensitive actions.
* Authorize every protected operation.
* Validate every input on the server.
* Never trust client-provided user IDs or roles.
* Keep secrets in server-only modules.
* Avoid returning sensitive database fields.
* Use appropriate rate limiting for sensitive operations.
* Protect against unauthorized resource modification.
* Use idempotency where duplicate submissions could cause problems.
* Handle unexpected errors without exposing internal details.
* Use secure session and cookie management.

Next.js includes protections such as Origin and Host checks for Server Actions, but these do not replace application-level authentication, authorization, validation, or broader security controls.

# 🗁 Common Server Action Mistakes

**Forgetting the `"use server"` directive**

The function will not be recognized as a Server Action without the required directive.

**Using `useActionState` with the wrong function signature**

When used with `useActionState`, the action receives previous state first and form data second.

**Trusting client-side validation**

Browser validation improves usability but does not provide server-side security.

**Skipping authorization checks**

A user can invoke an action independently of whether its corresponding button is visible.

**Returning sensitive data**

Only return the fields needed by the client.

**Using Server Actions for every API requirement**

External integrations and HTTP endpoints are generally better served by Route Handlers.

**Swallowing redirect exceptions**

`redirect()` uses framework control flow. Avoid catching and suppressing it accidentally.

**Ignoring cache invalidation**

After a mutation, refresh or revalidate affected data when required.

# 🗁 Best Practices

* Keep Server Actions focused on individual operations.
* Separate validation, business logic, and persistence where appropriate.
* Use schema validation for complex inputs.
* Return structured state for expected errors.
* Use `useActionState` for forms with server-returned state.
* Use `useFormStatus` for reusable pending buttons.
* Authenticate and authorize every sensitive operation.
* Revalidate affected paths or cache tags after mutations.
* Redirect users after successful operations when appropriate.
* Keep database access on the server.
* Use Route Handlers for general HTTP API requirements.
* Log unexpected failures securely.
* Design actions to handle duplicate submissions safely.

# 🗁 Practical Exercises

**Exercise: Basic Server Action**

* Create a Server Action.
* Receive `FormData`.
* Read submitted fields.
* Return a success message.

**Exercise: User Registration**

* Create a registration form.
* Validate name and email.
* Use Zod for schema validation.
* Save the user to a database.
* Return structured validation errors.

**Exercise: Action State**

* Integrate `useActionState`.
* Display success and error messages.
* Add a pending state.
* Display field-specific validation errors.

**Exercise: User Management**

* Create a user.
* Update a user.
* Delete a user.
* Add server-side authorization checks.

**Exercise: Cache Revalidation**

* Create a product.
* Fetch products using a cache tag.
* Revalidate the relevant data.
* Verify that the updated product appears.

**Exercise: Redirect After Mutation**

* Create a product.
* Redirect to its detail page.
* Verify the resulting navigation.

**Exercise: File Upload**

* Accept a file through `FormData`.
* Validate its size and type.
* Store it using an appropriate storage service.

**Exercise: Security**

* Test an unauthenticated action request.
* Test an unauthorized user.
* Submit invalid input.
* Attempt to modify another user's resource.
* Verify that sensitive information is never returned.

# 🗁 Key Takeaways

* Server Actions are asynchronous server-executed functions.
* `"use server"` marks functions as Server Functions.
* Server Actions can be defined in separate modules or inline inside Server Components.
* Forms can invoke Server Actions through their `action` attribute.
* `FormData` provides access to submitted form values.
* Server-side validation is essential.
* `useActionState` manages action results and form state.
* `useFormStatus` provides submission status inside a form.
* Server Actions can perform database operations directly on the server.
* Authentication and authorization must be checked inside protected actions.
* `revalidatePath()` and `revalidateTag()` help keep cached data consistent.
* `redirect()` navigates users after successful operations.
* Server Actions are suitable for application mutations, while Route Handlers are suitable for general HTTP APIs.
* Treat every Server Action as an exposed server entry point and secure it accordingly.

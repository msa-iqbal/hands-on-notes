# Mocking

Mocking is a testing technique that replaces real dependencies with controlled substitutes.

It allows developers to test application behavior without relying on actual databases, APIs, external services, or complex dependencies.

In frontend development, mocking is commonly used to simulate:

* API responses.
* Network failures.
* Authentication services.
* Database operations.
* Browser APIs.
* Third-party services.
* Timers and asynchronous operations.
* Complex modules and dependencies.

For example, a product component might fetch data from an API.

Instead of making a real HTTP request during every test, we can mock the API response and verify how the component behaves.

```text
Without Mocking

Component
    |
    v
API Client
    |
    v
Real Backend
    |
    v
Database


With Mocking

Component
    |
    v
API Client
    |
    v
Mock Response
    |
    v
Test Assertions
```

Mocking makes tests faster, more predictable, and easier to isolate.

# 🗁 Why Mocking Is Important

Consider a component that displays user information.

```tsx
type User = {
  id: number;
  name: string;
  email: string;
};

async function getUser(): Promise<User> {
  const response = await fetch("/api/user");

  if (!response.ok) {
    throw new Error("Failed to fetch user");
  }

  return response.json();
}
```

Testing this component against a real backend introduces several dependencies:

* The backend must be available.
* The database must contain the expected user.
* Network requests must succeed.
* Authentication may be required.
* The response must remain predictable.

Mocking allows the test to control these dependencies.

Benefits include:

* Faster test execution.
* Predictable test results.
* Independent testing.
* Easier error simulation.
* Reduced dependency on external services.
* Better coverage of exceptional scenarios.

# 🗁 Understanding Test Doubles

A test double is a generic term for an object or function that replaces a real dependency during testing.

There are several types of test doubles.

| Type | Purpose |
| --- | --- |
| Dummy | Passed into a function but not actually used |
| Stub | Returns predefined data |
| Mock | Records interactions and verifies expected behavior |
| Spy | Observes calls to an existing function or method |
| Fake | Provides a simplified working implementation |

These terms are sometimes used loosely in everyday development, but they represent different testing concepts.

# 🗁 Dummy

A dummy object is a placeholder used when a dependency is required but its behavior is irrelevant to the test.

Example:

```ts
type Logger = {
  log: (message: string) => void;
};

function createUser(
  name: string,
  logger: Logger,
) {
  return {
    id: 1,
    name,
  };
}

const dummyLogger: Logger = {
  log: () => {},
};

const user = createUser(
  "John",
  dummyLogger,
);
```

The logger is supplied because the function requires it, but the test does not need logging behavior.

# 🗁 Stub

A stub returns predefined data.

It is useful when a test needs a dependency to produce a predictable result.

Example:

```ts
type User = {
  id: number;
  name: string;
};

const userStub: User = {
  id: 1,
  name: "John",
};

function getUser() {
  return userStub;
}

const user = getUser();

console.log(user.name);
```

The test does not need a real database or API.

It receives the predefined user object.

# 🗁 Mock

A mock replaces a dependency and can verify whether specific interactions occurred.

For example, an application might send an email after a user registers.

The test can verify that the email service was called with the expected arguments.

```ts
import {
  describe,
  it,
  expect,
  vi,
} from "vitest";

describe("registration", () => {
  it("sends a welcome email", async () => {
    const sendEmail = vi.fn();

    await sendEmail(
      "user@example.com",
      "Welcome",
    );

    expect(sendEmail).toHaveBeenCalled();

    expect(sendEmail).toHaveBeenCalledWith(
      "user@example.com",
      "Welcome",
    );
  });
});
```

The function is mocked, so no real email is sent.

# 🗁 Spy

A spy observes an existing function while preserving or controlling its behavior.

Example:

```ts
import {
  describe,
  it,
  expect,
  vi,
} from "vitest";

describe("logger", () => {
  it("tracks console.log calls", () => {
    const logSpy = vi.spyOn(
      console,
      "log",
    );

    console.log("Application started");

    expect(logSpy).toHaveBeenCalledWith(
      "Application started",
    );

    logSpy.mockRestore();
  });
});
```

A spy is useful when you want to observe an existing function rather than replace an entire dependency.

# 🗁 Fake

A fake is a simplified but working implementation of a dependency.

For example, an in-memory repository can replace a database during testing.

```ts
type User = {
  id: number;
  name: string;
};

class FakeUserRepository {
  private users: User[] = [];

  add(user: User) {
    this.users.push(user);
  }

  findById(id: number) {
    return this.users.find(
      (user) => user.id === id,
    );
  }
}

const repository = new FakeUserRepository();

repository.add({
  id: 1,
  name: "John",
});

console.log(repository.findById(1));
```

The fake repository provides actual behavior without requiring a database.

# 🗁 Mocking vs Stubbing vs Spying

These concepts are related but serve different purposes.

| Technique | Primary Focus | Example |
| --- | --- | --- |
| Dummy | Satisfying a dependency | Placeholder logger |
| Stub | Providing controlled output | Fixed API response |
| Mock | Verifying interactions | Email service call |
| Spy | Observing existing behavior | Tracking console calls |
| Fake | Simplified functional implementation | In-memory repository |

In practice, testing libraries such as Vitest and Jest provide APIs that can support multiple test-double techniques.

# 🗁 Mocking with Vitest

<text></text>

<badge color="success">Common choice for Vite-based frontend projects</badge>

<text></text>

<Entity value="Vitest" category="software" disambig="JavaScript and TypeScript testing framework"/> provides built-in mocking utilities.

Common APIs include:

| API | Purpose |
| --- | --- |
| `vi.fn()` | Creates a mock function |
| `vi.spyOn()` | Creates a spy |
| `vi.mock()` | Mocks a module |
| `vi.mocked()` | Provides typed access to mocked functions |
| `vi.stubGlobal()` | Replaces a global variable |
| `vi.stubEnv()` | Replaces an environment variable |
| `vi.useFakeTimers()` | Controls timer APIs |
| `vi.useRealTimers()` | Restores real timers |
| `vi.clearAllMocks()` | Clears mock call history |
| `vi.resetAllMocks()` | Resets mock state and implementations |
| `vi.restoreAllMocks()` | Restores original implementations of spies |

Import the required utilities:

```ts
import {
  describe,
  it,
  expect,
  vi,
} from "vitest";
```

# 🗁 Creating Mock Functions with vi.fn()

`vi.fn()` creates a mock function that tracks how it is called.

Example:

```ts
import {
  describe,
  it,
  expect,
  vi,
} from "vitest";

describe("mock functions", () => {
  it("tracks function calls", () => {
    const mockFunction = vi.fn();

    mockFunction();

    expect(mockFunction).toHaveBeenCalled();
  });
});
```

You can also provide an implementation:

```ts
const add = vi.fn((a: number, b: number) => {
  return a + b;
});

const result = add(10, 20);

expect(result).toBe(30);
```

You can inspect call information:

```ts
expect(add).toHaveBeenCalledTimes(1);

expect(add).toHaveBeenCalledWith(10, 20);
```

# 🗁 Mock Return Values

Mock functions can return predefined values.

**mockReturnValue()**

```ts
const getStatus = vi.fn();

getStatus.mockReturnValue("success");

expect(getStatus()).toBe("success");
```

**mockReturnValueOnce()**

```ts
const getStatus = vi.fn();

getStatus
  .mockReturnValueOnce("loading")
  .mockReturnValueOnce("success");

expect(getStatus()).toBe("loading");

expect(getStatus()).toBe("success");
```

**mockResolvedValue()**

Useful for asynchronous functions that return promises.

```ts
const fetchUser = vi.fn();

fetchUser.mockResolvedValue({
  id: 1,
  name: "John",
});

const user = await fetchUser();

expect(user.name).toBe("John");
```

**mockRejectedValue()**

Useful for simulating asynchronous failures.

```ts
const fetchUser = vi.fn();

fetchUser.mockRejectedValue(
  new Error("Network error"),
);

await expect(
  fetchUser(),
).rejects.toThrow("Network error");
```

These methods are particularly useful for testing loading, success, and error states.

# 🗁 Mocking API Functions

Consider an API service.

```ts
// src/services/user-service.ts

export async function getUser() {
  const response = await fetch("/api/user");

  if (!response.ok) {
    throw new Error("Failed to fetch user");
  }

  return response.json();
}
```

A unit test can mock the global `fetch` function.

```ts
import {
  describe,
  it,
  expect,
  vi,
  afterEach,
} from "vitest";

import { getUser } from "./user-service";

describe("getUser", () => {
  afterEach(() => {
    vi.unstubAllGlobals();
  });

  it("returns user data", async () => {
    vi.stubGlobal(
      "fetch",
      vi.fn().mockResolvedValue({
        ok: true,

        json: async () => ({
          id: 1,
          name: "John",
        }),
      }),
    );

    const user = await getUser();

    expect(user).toEqual({
      id: 1,
      name: "John",
    });
  });

  it("throws an error when the request fails", async () => {
    vi.stubGlobal(
      "fetch",
      vi.fn().mockResolvedValue({
        ok: false,
      }),
    );

    await expect(
      getUser(),
    ).rejects.toThrow("Failed to fetch user");
  });
});
```

The test verifies both successful and unsuccessful API responses without contacting a real server.

# 🗁 Mocking Modules with vi.mock()

Sometimes you want to replace an entire module rather than individual functions.

Suppose an application uses a user service:

```ts
// src/services/user-service.ts

export async function getUsers() {
  const response = await fetch("/api/users");

  return response.json();
}
```

A component uses the service:

```tsx
// src/components/UserList.tsx

import {
  useEffect,
  useState,
} from "react";

import { getUsers } from "../services/user-service";

type User = {
  id: number;
  name: string;
};

export function UserList() {
  const [users, setUsers] = useState<User[]>([]);

  useEffect(() => {
    getUsers().then(setUsers);
  }, []);

  return (
    <ul>
      {users.map((user) => (
        <li key={user.id}>
          {user.name}
        </li>
      ))}
    </ul>
  );
}
```

Test the component by mocking the service module:

```tsx
import {
  describe,
  it,
  expect,
  vi,
} from "vitest";

import {
  render,
  screen,
} from "@testing-library/react";

import { UserList } from "./UserList";

import { getUsers } from "../services/user-service";

vi.mock("../services/user-service", () => ({
  getUsers: vi.fn(),
}));

describe("UserList", () => {
  it("displays users", async () => {
    vi.mocked(getUsers).mockResolvedValue([
      {
        id: 1,
        name: "John",
      },
      {
        id: 2,
        name: "Jane",
      },
    ]);

    render(<UserList />);

    expect(
      await screen.findByText("John"),
    ).toBeInTheDocument();

    expect(
      screen.getByText("Jane"),
    ).toBeInTheDocument();
  });
});
```

The component receives predictable data without making a real network request.

Vitest hoists `vi.mock()` calls before module imports. When a mock needs dynamically configured behavior, use the appropriate Vitest mocking APIs and setup patterns.

# 🗁 Mocking External Libraries

Frontend applications often depend on third-party packages.

Examples include:

* Analytics libraries.
* Payment SDKs.
* Maps.
* Authentication providers.
* Notification services.
* File-processing libraries.

Testing should not require calling these external services unnecessarily.

Suppose an application uses an analytics module:

```ts
// src/services/analytics.ts

export function trackEvent(
  eventName: string,
) {
  // Send event to analytics provider.
}
```

Mock it:

```ts
import {
  describe,
  it,
  expect,
  vi,
} from "vitest";

import { trackEvent } from "./analytics";

vi.mock("./analytics", () => ({
  trackEvent: vi.fn(),
}));

describe("analytics", () => {
  it("tracks a purchase event", () => {
    trackEvent("purchase");

    expect(trackEvent).toHaveBeenCalledWith(
      "purchase",
    );
  });
});
```

The test verifies that the application requests the expected analytics operation without sending an actual event.

# 🗁 Mocking Browser APIs

Some frontend features depend on browser APIs that may not be fully implemented in the test environment.

Examples include:

* `IntersectionObserver`.
* `ResizeObserver`.
* `matchMedia`.
* `localStorage`.
* `navigator.geolocation`.
* `Notification`.
* `Clipboard API`.

These APIs may need to be mocked or provided through test-environment setup.

**Mocking matchMedia**

```ts
import {
  beforeEach,
  vi,
} from "vitest";

beforeEach(() => {
  vi.stubGlobal(
    "matchMedia",
    vi.fn().mockImplementation((query: string) => ({
      matches: false,
      media: query,
      onchange: null,

      addListener: vi.fn(),
      removeListener: vi.fn(),

      addEventListener: vi.fn(),
      removeEventListener: vi.fn(),

      dispatchEvent: vi.fn(),
    })),
  );
});
```

**Mocking IntersectionObserver**

```ts
class MockIntersectionObserver {
  observe = vi.fn();

  unobserve = vi.fn();

  disconnect = vi.fn();

  constructor(
    private callback: IntersectionObserverCallback,
  ) {}

  trigger(
    entries: Partial<IntersectionObserverEntry>[],
  ) {
    this.callback(
      entries as IntersectionObserverEntry[],
      this as unknown as IntersectionObserver,
    );
  }
}

vi.stubGlobal(
  "IntersectionObserver",
  MockIntersectionObserver,
);
```

A test can instantiate this observer and call `trigger()` with controlled entries.

This is useful for components implementing lazy loading or infinite scrolling.

# 🗁 Mocking Timers

Applications often use timers for:

* Debouncing.
* Throttling.
* Notifications.
* Delayed operations.
* Auto-dismiss messages.
* Countdown functionality.

Real timers make tests slower and less predictable.

Vitest provides fake timers.

Consider:

```ts
export function showNotification(
  callback: () => void,
) {
  setTimeout(callback, 3000);
}
```

Test:

```ts
import {
  describe,
  it,
  expect,
  vi,
  afterEach,
} from "vitest";

import { showNotification } from "./notification";

describe("showNotification", () => {
  afterEach(() => {
    vi.useRealTimers();
  });

  it("calls callback after three seconds", () => {
    vi.useFakeTimers();

    const callback = vi.fn();

    showNotification(callback);

    expect(callback).not.toHaveBeenCalled();

    vi.advanceTimersByTime(3000);

    expect(callback).toHaveBeenCalledOnce();
  });
});
```

Useful timer APIs:

```ts
vi.useFakeTimers();

vi.advanceTimersByTime(1000);

vi.runAllTimers();

vi.runOnlyPendingTimers();

vi.useRealTimers();
```

For asynchronous timer callbacks, Vitest also provides asynchronous timer-control APIs.

Avoid mixing fake timers with unrelated asynchronous operations without understanding how the timer environment affects them.

# 🗁 Mocking Environment Variables

Applications frequently depend on environment variables.

For example:

```ts
export const API_URL = import.meta.env.VITE_API_URL;
```

Vitest supports environment stubbing.

```ts
import {
  describe,
  it,
  expect,
  vi,
  afterEach,
} from "vitest";

describe("environment configuration", () => {
  afterEach(() => {
    vi.unstubAllEnvs();
  });

  it("uses the configured API URL", () => {
    vi.stubEnv(
      "VITE_API_URL",
      "http://localhost:4000",
    );

    expect(
      import.meta.env.VITE_API_URL,
    ).toBe("http://localhost:4000");
  });
});
```

Environment-dependent modules may read variables during module initialization.

In such cases, configure the environment before importing the module or use dynamic imports with appropriate module-reset behavior.

# 🗁 Mocking HTTP Requests with MSW

<text></text>

<badge color="success">Recommended for realistic API-level frontend tests</badge>

<text></text>

<Entity value="Mock Service Worker" category="software" disambig="HTTP request interception and API mocking library"/> (MSW) intercepts network requests and provides controlled responses.

Unlike directly mocking `fetch`, MSW works at the network request boundary.

This makes it useful for:

* Component tests.
* Integration tests.
* Frontend API testing.
* Development environments.
* Browser-based testing.

Install MSW:

```bash
npm install -D msw
```

Create request handlers:

```ts
// src/mocks/handlers.ts

import {
  http,
  HttpResponse,
} from "msw";

export const handlers = [
  http.get("/api/users", () => {
    return HttpResponse.json([
      {
        id: 1,
        name: "John",
      },
      {
        id: 2,
        name: "Jane",
      },
    ]);
  }),
];
```

Configure the server:

```ts
// src/mocks/server.ts

import { setupServer } from "msw/node";

import { handlers } from "./handlers";

export const server = setupServer(...handlers);
```

Configure Vitest:

```ts
// src/test/setup.ts

import {
  beforeAll,
  afterAll,
  afterEach,
} from "vitest";

import { server } from "../mocks/server";

beforeAll(() => {
  server.listen({
    onUnhandledRequest: "error",
  });
});

afterEach(() => {
  server.resetHandlers();
});

afterAll(() => {
  server.close();
});
```

Update the Vitest configuration:

```ts
// vitest.config.ts

import {
  defineConfig,
} from "vitest/config";

import react from "@vitejs/plugin-react";

export default defineConfig({
  plugins: [react()],

  test: {
    environment: "jsdom",

    setupFiles: ["./src/test/setup.ts"],
  },
});
```

Now frontend components can make normal HTTP requests while MSW intercepts them.

Override a handler for a specific test:

```ts
import {
  describe,
  it,
  expect,
} from "vitest";

import {
  render,
  screen,
} from "@testing-library/react";

import {
  http,
  HttpResponse,
} from "msw";

import { server } from "../mocks/server";

import { UserList } from "./UserList";

describe("UserList", () => {
  it("displays an API error", async () => {
    server.use(
      http.get("/api/users", () => {
        return HttpResponse.json(
          {
            message: "Server error",
          },
          {
            status: 500,
          },
        );
      }),
    );

    render(<UserList />);

    expect(
      await screen.findByText(
        "Unable to load users",
      ),
    ).toBeInTheDocument();
  });
});
```

MSW is especially useful because it allows the frontend to exercise its real API client code.

# 🗁 Choosing Between vi.mock() and MSW

Both approaches are useful, but they operate at different boundaries.

| Aspect | vi.mock() | MSW |
| --- | --- | --- |
| Mocking level | Module or function | Network request |
| Replaces API client | Yes | No |
| Intercepts HTTP | No, not by itself | Yes |
| Tests request construction | Usually not | Yes |
| Tests response handling | Through mocked function behavior | Through HTTP responses |
| Useful for | Isolated unit tests | Component and integration tests |

Use `vi.mock()` when testing a function that depends on another module.

Use MSW when you want the real application code to make requests while controlling the server response.

# 🗁 Mocking React Hooks

Custom hooks can depend on APIs, timers, or browser functionality.

You can mock their dependencies or test the hooks with controlled implementations.

Example custom hook:

```ts
// src/hooks/use-user.ts

import {
  useEffect,
  useState,
} from "react";

import { getUser } from "../services/user-service";

export function useUser() {
  const [user, setUser] = useState<{
    id: number;
    name: string;
  } | null>(null);

  useEffect(() => {
    getUser().then(setUser);
  }, []);

  return user;
}
```

Test the hook's behavior by mocking the service:

```ts
import {
  describe,
  it,
  expect,
  vi,
} from "vitest";

import {
  renderHook,
  waitFor,
} from "@testing-library/react";

import { getUser } from "../services/user-service";

import { useUser } from "./use-user";

vi.mock("../services/user-service", () => ({
  getUser: vi.fn(),
}));

describe("useUser", () => {
  it("returns the fetched user", async () => {
    vi.mocked(getUser).mockResolvedValue({
      id: 1,
      name: "John",
    });

    const { result } = renderHook(() => useUser());

    await waitFor(() => {
      expect(result.current).toEqual({
        id: 1,
        name: "John",
      });
    });
  });
});
```

This test isolates the hook from the real API implementation.

# 🗁 Mocking Authentication

Authentication often depends on an external identity provider or backend session.

A frontend test may need to simulate:

* Authenticated users.
* Unauthenticated users.
* Different roles.
* Expired sessions.
* Permission failures.

One approach is to mock the authentication module.

```ts
// src/services/auth.ts

export async function getCurrentUser() {
  // Retrieve authenticated user.
}
```

Test a component that depends on it:

```tsx
import {
  describe,
  it,
  expect,
  vi,
} from "vitest";

import {
  render,
  screen,
} from "@testing-library/react";

import { getCurrentUser } from "../services/auth";

import { Dashboard } from "./Dashboard";

vi.mock("../services/auth", () => ({
  getCurrentUser: vi.fn(),
}));

describe("Dashboard", () => {
  it("displays the authenticated user's name", async () => {
    vi.mocked(getCurrentUser).mockResolvedValue({
      id: 1,
      name: "John",
      role: "admin",
    });

    render(<Dashboard />);

    expect(
      await screen.findByText("Welcome, John"),
    ).toBeInTheDocument();
  });
});
```

This verifies frontend behavior for an authenticated user.

It does not verify the actual authentication provider, session security, or backend authorization. Those require separate tests.

# 🗁 Resetting and Restoring Mocks

Mock state should be managed carefully to prevent test interference.

Vitest provides several cleanup methods.

**vi.clearAllMocks()**

Clears call history and recorded results without removing implementations.

```ts
vi.clearAllMocks();
```

**vi.resetAllMocks()**

Clears mock state and resets mock implementations.

```ts
vi.resetAllMocks();
```

**vi.restoreAllMocks()**

Restores original implementations for spies.

```ts
vi.restoreAllMocks();
```

These operations are not interchangeable.

| Method | Clears Calls | Resets Implementations | Restores Original Spies |
| --- | --- | --- | --- |
| `clearAllMocks()` | Yes | No | No |
| `resetAllMocks()` | Yes | Yes | No |
| `restoreAllMocks()` | Yes | No | Yes |

Use cleanup behavior intentionally.

For example:

```ts
import {
  afterEach,
  vi,
} from "vitest";

afterEach(() => {
  vi.clearAllMocks();
  vi.restoreAllMocks();
});
```

Module mocks created with `vi.mock()` have their own lifecycle and are not necessarily removed by restoring spies.

# 🗁 Mocking in Jest

<Entity value="Jest" category="software" disambig="JavaScript testing framework"/> provides similar mocking capabilities.

Common APIs include:

| Vitest | Jest |
| --- | --- |
| `vi.fn()` | `jest.fn()` |
| `vi.spyOn()` | `jest.spyOn()` |
| `vi.mock()` | `jest.mock()` |
| `vi.clearAllMocks()` | `jest.clearAllMocks()` |
| `vi.resetAllMocks()` | `jest.resetAllMocks()` |
| `vi.restoreAllMocks()` | `jest.restoreAllMocks()` |
| `vi.useFakeTimers()` | `jest.useFakeTimers()` |

Example with Jest:

```ts
const mockFunction = jest.fn();

mockFunction.mockReturnValue("success");

expect(mockFunction()).toBe("success");

expect(mockFunction).toHaveBeenCalled();
```

The underlying testing concepts are largely transferable between the two frameworks.

# 🗁 Mocking Best Practices

* Mock external dependencies rather than internal implementation details unnecessarily.
* Keep mock responses realistic.
* Use MSW for network-level API mocking.
* Use function mocks for isolated unit tests.
* Test both success and failure scenarios.
* Reset mock state between tests when needed.
* Avoid excessive mocking.
* Keep test doubles simple.
* Use fake timers for time-dependent behavior.
* Avoid mocking every dependency in integration tests.
* Use real implementations when they are inexpensive and reliable.
* Make mocked data representative of actual API contracts.
* Verify meaningful interactions rather than implementation details.
* Keep test setup reusable and centralized.

# 🗁 Common Mocking Mistakes

**Mocking everything**

Excessive mocking can produce tests that pass even when the real application is broken.

**Using unrealistic mock data**

Mock data that does not match actual API responses can hide integration problems.

**Not resetting mock state**

One test can accidentally affect another through shared mock implementations or call history.

**Mocking the wrong layer**

Mocking a service module may prevent a test from verifying how the application constructs an HTTP request.

**Testing implementation details**

Tests become fragile when they depend on internal function calls rather than observable behavior.

**Replacing production behavior with complicated mocks**

A complex mock may be harder to understand and maintain than the actual dependency.

**Ignoring real integration tests**

Mocking does not prove that the frontend, backend, and database work together correctly.

# 🗁 Practical Exercises

**Exercise: Function mocking**

Create a function that retrieves user information.

* Mock its return value.
* Verify its arguments.
* Test successful and failed results.

**Exercise: API service mocking**

Create a user API service.

* Mock `fetch`.
* Test successful responses.
* Test HTTP errors.
* Test network failures.

**Exercise: Module mocking**

Create a notification service.

* Mock the service module.
* Verify that notifications are triggered correctly.
* Verify that the correct message is passed.

**Exercise: Browser API mocking**

Create a responsive component using `matchMedia`.

* Mock the browser API.
* Test different media-query results.

**Exercise: Timer mocking**

Create a notification that disappears after three seconds.

* Use fake timers.
* Verify that it remains visible initially.
* Advance the timer.
* Verify that it disappears.

**Exercise: MSW integration**

Create a product listing component.

* Return products through an MSW handler.
* Test successful responses.
* Simulate an empty response.
* Simulate a server error.
* Verify the corresponding UI states.

**Exercise: Authentication mocking**

Create a protected dashboard.

* Mock an authenticated user.
* Mock an unauthenticated user.
* Test role-based UI behavior.
* Verify the correct application response.

# 🗁 Key Takeaways

* Mocking replaces real dependencies with controlled substitutes.
* Test doubles include dummies, stubs, mocks, spies, and fakes.
* Vitest provides `vi.fn()`, `vi.spyOn()`, and `vi.mock()` for function and module mocking.
* MSW intercepts network requests and provides realistic API responses.
* Browser APIs and timers can be mocked when the test environment requires it.
* Mocking makes tests more predictable and independent.
* Mock state and implementations must be cleaned up appropriately.
* Excessive mocking can hide real integration problems.
* Use mocks for isolated behavior and real dependencies where integration confidence is required.

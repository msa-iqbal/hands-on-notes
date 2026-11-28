# End-to-End Testing

End-to-End (E2E) testing is a software testing technique that verifies an application from the user's perspective by testing complete workflows across multiple application layers.

Unlike unit testing, which focuses on individual functions, or integration testing, which focuses on connected components, E2E testing verifies that an entire user journey works correctly.

For example, an e-commerce application might allow a user to:

* Open the application.
* Browse products.
* Search for an item.
* Add a product to the cart.
* Update the quantity.
* Proceed to checkout.
* Enter shipping information.
* Complete payment.
* View the order confirmation.

An E2E test verifies that these steps work together as expected.

# 🗁 Understanding E2E Testing

A modern frontend application typically interacts with several systems:

* Browser.
* Frontend application.
* Routing system.
* State management.
* Backend APIs.
* Authentication service.
* Database.
* External services.

E2E testing verifies complete workflows across these boundaries.

```text
User
 |
 v
Browser
 |
 v
Frontend Application
 |
 +----------------------+
 |                      |
 v                      v
Routing              State Management
 |                      |
 +----------+-----------+
            |
            v
         API Client
            |
            v
        Backend API
            |
            v
          Database
```

An E2E test interacts with the application similarly to a real user and verifies observable results.

# 🗁 E2E Testing vs Other Testing Levels

| Aspect | Unit | Component | Integration | E2E |
| --- | --- | --- | --- | --- |
| Scope | Individual logic | UI component | Connected modules | Complete workflow |
| Environment | Isolated runtime | DOM environment | DOM and controlled services | Real browser |
| Backend | Usually mocked | Usually mocked | Often intercepted | Real or controlled |
| Execution speed | Fast | Fast | Moderate | Slower |
| Debugging | Easier | Relatively easy | Moderate | More complex |
| Main purpose | Verify logic | Verify component behavior | Verify interactions | Verify user journeys |

Each testing level provides a different type of confidence.

E2E tests are especially valuable for critical business workflows that must work correctly before a release.

# 🗁 When to Use E2E Testing

E2E testing is particularly useful for:

**Authentication**

* Registration.
* Login.
* Logout.
* Password recovery.
* Session expiration.

**E-commerce**

* Product discovery.
* Shopping cart.
* Checkout.
* Payment.
* Order confirmation.

**Dashboard applications**

* Navigation.
* Filtering.
* Data updates.
* User permissions.
* Export workflows.

**Content management systems**

* Creating content.
* Editing content.
* Publishing content.
* Uploading files.

**Administrative applications**

* User management.
* Role assignment.
* Configuration changes.
* Approval workflows.

Not every UI interaction requires an E2E test. Prioritize workflows that have significant business impact or involve important system boundaries.

# 🗁 E2E Testing Tools

Several tools support browser-based testing.

| Tool | Description |
| --- | --- |
| Playwright | Modern cross-browser automation and E2E testing |
| Cypress | Browser-based testing framework |
| Selenium | Browser automation framework |
| WebdriverIO | Browser automation and testing |
| Puppeteer | Chrome and Chromium automation |
| TestCafe | Browser-based testing framework |

Two widely used choices in modern frontend development are Playwright and Cypress.

# 🗁 Understanding Playwright

<text></text>

<badge color="success">Recommended for modern browser automation</badge>

<text></text>

<Entity value="Playwright" category="software" disambig="Microsoft browser automation and end-to-end testing framework"/> is an open-source browser automation framework.

It supports:

* Chromium.
* Firefox.
* WebKit.
* Desktop browsers.
* Mobile browser emulation.
* Browser contexts.
* Multiple tabs.
* Network interception.
* Screenshots.
* Video recording.
* Parallel test execution.
* Automatic waiting.
* Trace-based debugging.

Playwright is maintained by Microsoft and is widely used for modern web application testing.

Official documentation: <https://playwright.dev/>

# 🗁 Installing Playwright

For an existing frontend project:

```bash
npm init playwright@latest
```

The installer asks several configuration questions, including:

* TypeScript or JavaScript.
* Test directory.
* GitHub Actions workflow.
* Browser installation.

A typical project structure:

```text
project/
├── src/
│   ├── components/
│   ├── features/
│   └── pages/
│
├── tests/
│   ├── auth.spec.ts
│   ├── products.spec.ts
│   └── checkout.spec.ts
│
├── playwright.config.ts
├── package.json
└── tsconfig.json
```

Install browser binaries if necessary:

```bash
npx playwright install
```

Install browser binaries and operating-system dependencies on supported Linux environments:

```bash
npx playwright install --with-deps
```

# 🗁 Playwright Configuration

The main configuration file is `playwright.config.ts`.

```ts
// playwright.config.ts

import { defineConfig, devices } from "@playwright/test";

export default defineConfig({
  testDir: "./tests",

  fullyParallel: true,

  forbidOnly: Boolean(process.env.CI),

  retries: process.env.CI ? 2 : 0,

  workers: process.env.CI ? 2 : undefined,

  reporter: "html",

  use: {
    baseURL: "http://localhost:5173",

    trace: "on-first-retry",

    screenshot: "only-on-failure",

    video: "retain-on-failure",
  },

  projects: [
    {
      name: "chromium",

      use: {
        ...devices["Desktop Chrome"],
      },
    },

    {
      name: "firefox",

      use: {
        ...devices["Desktop Firefox"],
      },
    },

    {
      name: "webkit",

      use: {
        ...devices["Desktop Safari"],
      },
    },
  ],

  webServer: {
    command: "npm run dev",

    url: "http://localhost:5173",

    reuseExistingServer: !process.env.CI,
  },
});
```

Important configuration options:

| Option | Purpose |
| --- | --- |
| `testDir` | Test directory |
| `fullyParallel` | Enables parallel test execution |
| `retries` | Retry failed tests |
| `workers` | Number of parallel workers |
| `reporter` | Test result reporting |
| `baseURL` | Base application URL |
| `trace` | Browser execution trace |
| `screenshot` | Screenshot capture |
| `video` | Video recording |
| `projects` | Browser and device configurations |
| `webServer` | Starts the application before testing |

Playwright automatically waits for many browser conditions before interacting with elements.

This reduces the need for arbitrary delays.

# 🗁 Writing Your First E2E Test

Create a test file:

```ts
// tests/home.spec.ts

import {
  test,
  expect,
} from "@playwright/test";

test("homepage displays the application heading", async ({
  page,
}) => {
  await page.goto("/");

  await expect(
    page.getByRole("heading", {
      name: "Welcome to Our Application",
    }),
  ).toBeVisible();
});
```

The test performs the following operations:

* Opens the application.
* Finds a heading using its accessible role and name.
* Verifies that the heading is visible.

Run the tests:

```bash
npx playwright test
```

Run tests with the browser visible:

```bash
npx playwright test --headed
```

Open the interactive UI mode:

```bash
npx playwright test --ui
```

Run a particular test file:

```bash
npx playwright test tests/home.spec.ts
```

Run a specific browser project:

```bash
npx playwright test --project=chromium
```

# 🗁 Understanding the Page Object

Playwright provides a `page` object representing a browser tab.

It exposes APIs for interacting with and inspecting the page.

Common operations:

```ts
await page.goto("/");

await page.reload();

await page.goBack();

await page.goForward();

await page.screenshot({
  path: "screenshot.png",
});
```

The `page` object provides access to:

* Locators.
* Navigation.
* Browser events.
* Network events.
* JavaScript evaluation.
* Screenshots.
* Dialog handling.
* Keyboard and mouse interaction.

# 🗁 Locators

Locators identify elements on a page.

Playwright provides several locator strategies.

**Role locator**

```ts
page.getByRole("button", {
  name: "Submit",
});
```

**Text locator**

```ts
page.getByText("Welcome");
```

**Label locator**

```ts
page.getByLabel("Email address");
```

**Placeholder locator**

```ts
page.getByPlaceholder("Enter your email");
```

**Test ID locator**

```ts
page.getByTestId("submit-button");
```

**CSS locator**

```ts
page.locator(".product-card");
```

Prefer accessible locators such as roles, labels, and meaningful text.

Use test IDs when an element has no suitable user-facing identifier.

Avoid relying on fragile CSS selectors or deeply nested DOM structures.

# 🗁 Interacting with Elements

Playwright provides APIs for common user interactions.

**Clicking**

```ts
await page.getByRole("button", {
  name: "Submit",
}).click();
```

**Typing**

```ts
await page.getByLabel("Email").fill(
  "user@example.com",
);
```

**Selecting options**

```ts
await page.getByLabel("Country").selectOption("bd");
```

**Checking checkboxes**

```ts
await page.getByLabel("Accept terms").check();
```

**Unchecking checkboxes**

```ts
await page.getByLabel("Accept terms").uncheck();
```

**Pressing keyboard keys**

```ts
await page.getByLabel("Search").press("Enter");
```

**Hovering**

```ts
await page.getByText("Account").hover();
```

**Uploading files**

```ts
await page.getByLabel("Profile image").setInputFiles(
  "tests/fixtures/avatar.png",
);
```

These operations simulate user interactions through the browser.

# 🗁 Assertions

Assertions verify that the application behaves as expected.

Playwright provides web-first assertions that automatically retry until the condition is satisfied or the timeout expires.

**Visibility**

```ts
await expect(
  page.getByText("Welcome"),
).toBeVisible();
```

**Non-visibility**

```ts
await expect(
  page.getByText("Loading..."),
).not.toBeVisible();
```

**Text content**

```ts
await expect(
  page.getByRole("heading"),
).toHaveText("Dashboard");
```

**Element count**

```ts
await expect(
  page.getByRole("listitem"),
).toHaveCount(5);
```

**Enabled state**

```ts
await expect(
  page.getByRole("button", {
    name: "Save",
  }),
).toBeEnabled();
```

**Disabled state**

```ts
await expect(
  page.getByRole("button", {
    name: "Submit",
  }),
).toBeDisabled();
```

**URL**

```ts
await expect(page).toHaveURL("/dashboard");
```

**Attribute**

```ts
await expect(
  page.getByRole("link", {
    name: "Home",
  }),
).toHaveAttribute("href", "/");
```

Prefer retrying assertions over immediately reading values and making ordinary JavaScript comparisons.

# 🗁 Testing Login Workflows

Authentication is one of the most important E2E testing scenarios.

A typical login workflow:

```text
Open Login Page
       |
       v
Enter Email
       |
       v
Enter Password
       |
       v
Submit Form
       |
       v
Authentication Request
       |
       v
Authentication Success?
       |
   +---+---+
   |       |
  Yes      No
   |       |
   v       v
Dashboard Error Message
```

Example test:

```ts
// tests/auth.spec.ts

import {
  test,
  expect,
} from "@playwright/test";

test("user can log in successfully", async ({
  page,
}) => {
  await page.goto("/login");

  await page.getByLabel("Email").fill(
    "user@example.com",
  );

  await page.getByLabel("Password").fill(
    "correct-password",
  );

  await page.getByRole("button", {
    name: "Login",
  }).click();

  await expect(page).toHaveURL("/dashboard");

  await expect(
    page.getByRole("heading", {
      name: "Dashboard",
    }),
  ).toBeVisible();
});
```

Test invalid credentials:

```ts
test("invalid credentials display an error", async ({
  page,
}) => {
  await page.goto("/login");

  await page.getByLabel("Email").fill(
    "user@example.com",
  );

  await page.getByLabel("Password").fill(
    "wrong-password",
  );

  await page.getByRole("button", {
    name: "Login",
  }).click();

  await expect(
    page.getByRole("alert"),
  ).toHaveText("Invalid email or password");
});
```

These tests verify complete user-facing authentication behavior.

# 🗁 Testing Navigation

Navigation tests verify that users can move between application routes.

```ts
// tests/navigation.spec.ts

import {
  test,
  expect,
} from "@playwright/test";

test("user can navigate between pages", async ({
  page,
}) => {
  await page.goto("/");

  await page.getByRole("link", {
    name: "Products",
  }).click();

  await expect(page).toHaveURL("/products");

  await expect(
    page.getByRole("heading", {
      name: "Products",
    }),
  ).toBeVisible();

  await page.getByRole("link", {
    name: "About",
  }).click();

  await expect(page).toHaveURL("/about");
});
```

Important navigation scenarios include:

* Main navigation.
* Nested routes.
* Dynamic routes.
* Browser back and forward.
* Protected routes.
* Redirects.
* Not-found pages.

# 🗁 Testing Search and Filtering

Search functionality usually involves user input, application state, API requests, and rendered results.

Example:

```ts
// tests/search.spec.ts

import {
  test,
  expect,
} from "@playwright/test";

test("user can search for products", async ({
  page,
}) => {
  await page.goto("/products");

  const search = page.getByPlaceholder(
    "Search products",
  );

  await search.fill("keyboard");

  await expect(
    page.getByText("Mechanical Keyboard"),
  ).toBeVisible();

  await expect(
    page.getByText("Wireless Mouse"),
  ).not.toBeVisible();
});
```

Depending on the application's behavior, the test may need to wait for a debounced search request or a URL update.

Prefer assertions that verify the final user-visible result instead of fixed time delays.

# 🗁 Testing Shopping Cart Workflows

An e-commerce cart is a good candidate for E2E testing because it connects several important features.

```text
Product Listing
       |
       v
Add Product
       |
       v
Shopping Cart
       |
       v
Update Quantity
       |
       v
Calculate Total
       |
       v
Checkout
       |
       v
Order Confirmation
```

Example:

```ts
// tests/cart.spec.ts

import {
  test,
  expect,
} from "@playwright/test";

test("user can add a product to the cart", async ({
  page,
}) => {
  await page.goto("/products");

  const product = page.getByRole("article", {
    name: "Mechanical Keyboard",
  });

  await product.getByRole("button", {
    name: "Add to cart",
  }).click();

  await expect(
    page.getByTestId("cart-count"),
  ).toHaveText("1");

  await page.getByRole("link", {
    name: "Shopping Cart",
  }).click();

  await expect(
    page.getByText("Mechanical Keyboard"),
  ).toBeVisible();
});
```

The exact locator depends on the application's accessible markup.

Test important cart behaviors:

* Adding products.
* Removing products.
* Updating quantities.
* Calculating totals.
* Handling unavailable products.
* Preserving cart state across navigation.

# 🗁 Testing Complete Checkout

Checkout is usually a high-priority business workflow.

A checkout test might verify:

* Cart contents.
* Shipping information.
* Billing information.
* Payment method selection.
* Order submission.
* Confirmation page.

For automated tests, use a payment provider's sandbox environment or a controlled payment-service mock.

Never depend on real financial transactions for routine automated tests.

Example:

```ts
// tests/checkout.spec.ts

import {
  test,
  expect,
} from "@playwright/test";

test("user can complete checkout", async ({
  page,
}) => {
  await page.goto("/checkout");

  await page.getByLabel("Full name").fill(
    "Test User",
  );

  await page.getByLabel("Address").fill(
    "123 Test Street",
  );

  await page.getByLabel("City").fill(
    "Dhaka",
  );

  await page.getByLabel("Postal code").fill(
    "1207",
  );

  await page.getByRole("button", {
    name: "Place order",
  }).click();

  await expect(
    page.getByRole("heading", {
      name: "Order confirmed",
    }),
  ).toBeVisible();
});
```

This example assumes the test environment already contains a valid cart and a controlled payment integration.

A complete checkout test should verify both the visible confirmation and the expected order result through a reliable test-environment assertion.

# 🗁 Browser Contexts and Test Isolation

Playwright uses browser contexts to provide isolated browser sessions.

Each context has its own:

* Cookies.
* Local storage.
* Session storage.
* Permissions.
* Cache.
* Browser session state.

A new Playwright test normally receives an isolated context and page through its fixtures.

Example:

```ts
import {
  test,
  expect,
} from "@playwright/test";

test("first isolated session", async ({
  page,
}) => {
  await page.goto("/");
});

test("second isolated session", async ({
  page,
}) => {
  await page.goto("/");
});
```

The tests do not normally share browser storage.

This isolation reduces test interference.

# 🗁 Testing with Authentication State

Logging in through the UI before every test can make a test suite slow.

For many protected-page tests, Playwright supports reusable authentication state.

First, create an authentication setup:

```ts
// tests/auth.setup.ts

import {
  test as setup,
  expect,
} from "@playwright/test";

setup("authenticate", async ({
  page,
}) => {
  await page.goto("/login");

  await page.getByLabel("Email").fill(
    "test@example.com",
  );

  await page.getByLabel("Password").fill(
    "test-password",
  );

  await page.getByRole("button", {
    name: "Login",
  }).click();

  await expect(page).toHaveURL("/dashboard");

  await page.context().storageState({
    path: "playwright/.auth/user.json",
  });
});
```

Configure the authentication project:

```ts
// playwright.config.ts

import {
  defineConfig,
  devices,
} from "@playwright/test";

export default defineConfig({
  testDir: "./tests",

  projects: [
    {
      name: "setup",

      testMatch: /auth\.setup\.ts/,
    },

    {
      name: "chromium",

      use: {
        ...devices["Desktop Chrome"],

        storageState: "playwright/.auth/user.json",
      },

      dependencies: ["setup"],

      testIgnore: /auth\.setup\.ts/,
    },
  ],
});
```

The setup project logs in once and saves the browser storage state.

Other tests can reuse that state.

Important considerations:

* Add `playwright/.auth/` to `.gitignore`.
* Do not commit authentication state.
* Treat saved browser state as sensitive.
* Use separate accounts or isolated state for tests that modify server-side user data.
* Avoid sharing a single account across parallel tests when they can interfere with one another.

# 🗁 Network Interception and API Mocking

Playwright can intercept network requests and provide controlled responses.

This is useful when:

* A backend is unavailable.
* A third-party service is expensive.
* A test needs a predictable error.
* A test needs a specific response.
* A test should verify frontend behavior independently.

Example:

```ts
import {
  test,
  expect,
} from "@playwright/test";

test("displays products from a mocked API", async ({
  page,
}) => {
  await page.route("**/api/products", async (route) => {
    await route.fulfill({
      status: 200,

      contentType: "application/json",

      body: JSON.stringify([
        {
          id: 1,
          name: "Mechanical Keyboard",
          price: 79.99,
        },
      ]),
    });
  });

  await page.goto("/products");

  await expect(
    page.getByText("Mechanical Keyboard"),
  ).toBeVisible();
});
```

Playwright also supports request modification, continuation, and abortion.

For example:

```ts
await page.route("**/api/products", async (route) => {
  await route.abort();
});
```

This can simulate a network failure.

# 🗁 Real Backend vs Mocked Backend

E2E testing does not require every test to use a production-like backend.

A balanced strategy uses different environments depending on the test's purpose.

| Test Scenario | Backend Strategy |
| --- | --- |
| Basic page navigation | Usually unnecessary |
| UI response to API data | Mocked API |
| API failure handling | Mocked API |
| Authentication workflow | Controlled test backend |
| Database persistence | Real test backend |
| Payment workflow | Sandbox or controlled integration |
| Critical business workflow | Realistic test environment |

Mocking improves determinism and isolates frontend behavior.

Real backend testing verifies that frontend and backend work together.

Both approaches are useful.

# 🗁 Testing File Uploads

File uploads are common in profile, document, and content-management features.

Playwright provides `setInputFiles()`.

```ts
import {
  test,
  expect,
} from "@playwright/test";

test("user can upload a profile image", async ({
  page,
}) => {
  await page.goto("/profile");

  await page.getByLabel("Profile image").setInputFiles(
    "tests/fixtures/avatar.png",
  );

  await expect(
    page.getByText("File uploaded successfully"),
  ).toBeVisible();
});
```

Important scenarios:

* Valid file.
* Invalid file type.
* File too large.
* Multiple files.
* Upload failure.
* Upload progress.
* Removing an uploaded file.

# 🗁 Testing Responsive Layouts

A responsive frontend should work across different viewport sizes.

Playwright supports viewport configuration.

```ts
test("navigation works on mobile", async ({
  page,
}) => {
  await page.setViewportSize({
    width: 375,
    height: 812,
  });

  await page.goto("/");

  await page.getByRole("button", {
    name: "Open menu",
  }).click();

  await expect(
    page.getByRole("navigation"),
  ).toBeVisible();
});
```

Common viewport categories:

| Device Category | Example Width |
| --- | ---: |
| Small mobile | 320px |
| Mobile | 375px |
| Large mobile | 430px |
| Tablet | 768px |
| Laptop | 1366px |
| Desktop | 1920px |

These are representative test sizes, not universal breakpoints.

Responsive testing should verify behavior rather than merely checking whether the page loads at a particular width.

# 🗁 Cross-Browser Testing

Different browsers may behave differently because of rendering engines, browser APIs, and platform capabilities.

Playwright supports Chromium, Firefox, and WebKit.

A cross-browser test can run against multiple projects:

```ts
import {
  test,
  expect,
} from "@playwright/test";

test("main navigation is accessible", async ({
  page,
}) => {
  await page.goto("/");

  await expect(
    page.getByRole("navigation"),
  ).toBeVisible();

  await expect(
    page.getByRole("link", {
      name: "Home",
    }),
  ).toBeVisible();
});
```

Run all configured projects:

```bash
npx playwright test
```

Run only Firefox:

```bash
npx playwright test --project=firefox
```

Cross-browser testing is especially important when supporting multiple browser engines is a product requirement.

# 🗁 Visual Regression Testing

Visual regression testing compares screenshots to detect unexpected UI changes.

For example, a button might accidentally change its size, spacing, or color after a CSS update.

Playwright supports screenshot assertions.

```ts
import {
  test,
  expect,
} from "@playwright/test";

test("homepage matches its visual baseline", async ({
  page,
}) => {
  await page.goto("/");

  await expect(page).toHaveScreenshot(
    "homepage.png",
  );
});
```

Generate or update baselines:

```bash
npx playwright test --update-snapshots
```

Visual testing requires consistent rendering conditions.

Important considerations:

* Browser version.
* Operating system.
* Font availability.
* Viewport dimensions.
* Animation behavior.
* Dynamic content.
* Time-dependent UI.
* Image loading.

Avoid blindly updating snapshots whenever a test fails. Review the visual differences first.

# 🗁 Accessibility Testing

E2E tests can verify important accessibility behaviors.

Examples:

* Navigation using a keyboard.
* Accessible names for buttons.
* Form labels.
* Heading structure.
* Focus management.
* Dialog behavior.
* Visible focus indicators.

Example:

```ts
import {
  test,
  expect,
} from "@playwright/test";

test("login form supports keyboard navigation", async ({
  page,
}) => {
  await page.goto("/login");

  await page.keyboard.press("Tab");

  await expect(
    page.getByLabel("Email"),
  ).toBeFocused();

  await page.keyboard.press("Tab");

  await expect(
    page.getByLabel("Password"),
  ).toBeFocused();
});
```

Automated accessibility checks can also use `axe-core` with Playwright.

For example, install the integration package:

```bash
npm install -D @axe-core/playwright
```

Then run an accessibility scan:

```ts
import {
  test,
  expect,
} from "@playwright/test";

import AxeBuilder from "@axe-core/playwright";

test("homepage has no detected accessibility violations", async ({
  page,
}) => {
  await page.goto("/");

  const accessibilityScan = await new AxeBuilder({
    page,
  }).analyze();

  expect(accessibilityScan.violations).toEqual([]);
});
```

Automated accessibility scans identify many common problems but do not replace manual keyboard and assistive-technology testing.

# 🗁 Understanding Cypress

<Entity value="Cypress" category="software" disambig="JavaScript end-to-end and component testing framework"/> is another popular browser testing framework.

Official documentation: <https://docs.cypress.io/>

Cypress provides:

* Browser-based test execution.
* Interactive test runner.
* Automatic waiting.
* Network interception.
* Screenshots.
* Video recording.
* Component testing.
* E2E testing.

Install Cypress:

```bash
npm install -D cypress
```

Open the interactive runner:

```bash
npx cypress open
```

Run tests in headless mode:

```bash
npx cypress run
```

A simple Cypress test:

```ts
// cypress/e2e/home.cy.ts

describe("Homepage", () => {
  it("displays the application heading", () => {
    cy.visit("/");

    cy.get("h1").should(
      "contain",
      "Welcome to Our Application",
    );
  });
});
```

Login example:

```ts
describe("Authentication", () => {
  it("allows a user to log in", () => {
    cy.visit("/login");

    cy.get('input[name="email"]').type(
      "user@example.com",
    );

    cy.get('input[name="password"]').type(
      "correct-password",
    );

    cy.contains("button", "Login").click();

    cy.url().should("include", "/dashboard");

    cy.contains("h1", "Dashboard").should(
      "be.visible",
    );
  });
});
```

Cypress commands are queued and executed by the Cypress runner.

Unlike ordinary synchronous JavaScript, Cypress commands should not be treated as regular promises that can be freely chained with `await`.

# 🗁 Playwright vs Cypress

| Feature | Playwright | Cypress |
| --- | --- | --- |
| Browser support | Chromium, Firefox, WebKit | Chromium-based browsers, Firefox, WebKit support depending on version |
| Language | JavaScript, TypeScript and other supported languages | JavaScript and TypeScript |
| Parallel execution | Built-in worker support | Supported through Cypress Cloud or CI configuration |
| Browser contexts | Strong built-in isolation | Different test isolation model |
| Network interception | Built-in routing | Built-in request interception |
| Auto-waiting | Yes | Yes |
| UI runner | Playwright UI mode | Interactive Cypress runner |
| Mobile emulation | Device descriptors and viewport configuration | Viewport and browser configuration |
| Main strength | Flexible cross-browser automation | Interactive developer experience |

Neither tool is universally better.

Choose based on browser coverage, project requirements, existing infrastructure, debugging workflow, and team familiarity.

# 🗁 Page Object Model

The Page Object Model (POM) is a design pattern that organizes browser interactions into reusable page classes.

Instead of repeating locators and interactions across tests, a page object encapsulates them.

Example:

```ts
// tests/pages/login-page.ts

import type { Page } from "@playwright/test";

export class LoginPage {
  constructor(
    private readonly page: Page,
  ) {}

  async goto() {
    await this.page.goto("/login");
  }

  async login(
    email: string,
    password: string,
  ) {
    await this.page.getByLabel("Email").fill(email);

    await this.page.getByLabel("Password").fill(password);

    await this.page.getByRole("button", {
      name: "Login",
    }).click();
  }
}
```

Use the page object in a test:

```ts
// tests/login.spec.ts

import {
  test,
  expect,
} from "@playwright/test";

import { LoginPage } from "./pages/login-page";

test("user can log in", async ({ page }) => {
  const loginPage = new LoginPage(page);

  await loginPage.goto();

  await loginPage.login(
    "user@example.com",
    "correct-password",
  );

  await expect(page).toHaveURL("/dashboard");
});
```

Benefits:

* Reusable interactions.
* Reduced duplication.
* Centralized locator maintenance.
* Cleaner test cases.
* Better separation of concerns.

Do not turn page objects into enormous classes containing every possible application action.

Keep them focused on meaningful page behavior.

# 🗁 Test Fixtures

Fixtures provide reusable setup and dependencies for tests.

Playwright includes built-in fixtures such as:

* `page`.
* `context`.
* `browser`.
* `request`.

You can also create custom fixtures.

Example:

```ts
// tests/fixtures.ts

import {
  test as base,
} from "@playwright/test";

import { LoginPage } from "./pages/login-page";

type Fixtures = {
  loginPage: LoginPage;
};

export const test = base.extend<Fixtures>({
  loginPage: async ({
    page,
  }, use) => {
    const loginPage = new LoginPage(page);

    await use(loginPage);
  },
});

export {
  expect,
} from "@playwright/test";
```

Use the custom fixture:

```ts
import {
  test,
  expect,
} from "./fixtures";

test("login page is available", async ({
  loginPage,
  page,
}) => {
  await loginPage.goto();

  await expect(page).toHaveURL("/login");
});
```

Fixtures help standardize test setup and reduce repeated initialization.

# 🗁 Test Data Management

Reliable E2E testing depends on predictable test data.

Poorly managed test data creates:

* Duplicate records.
* Conflicting updates.
* Unpredictable test results.
* Test-order dependencies.
* Difficult cleanup.

Useful approaches include:

**Dedicated test accounts**

Maintain separate accounts for different roles and scenarios.

**Seeded database records**

Create known records before test execution.

**API-based setup**

Use an authenticated test API or backend setup mechanism to create test data.

**Unique test identifiers**

Generate unique email addresses or resource names where necessary.

**Cleanup**

Remove test-created data when appropriate.

Example:

```ts
const testUser = {
  email: `test-${Date.now()}@example.com`,
  password: "test-password",
};
```

For highly parallel test suites, use isolated records or test namespaces rather than relying only on a shared account.

# 🗁 Handling Flaky E2E Tests

A flaky test sometimes passes and sometimes fails without an intentional application change.

Common causes:

* Arbitrary fixed delays.
* Unstable selectors.
* Shared test data.
* Race conditions.
* Network instability.
* Animations.
* Inconsistent environment configuration.
* Tests that depend on execution order.

Avoid:

```ts
await page.waitForTimeout(5000);
```

This waits for a fixed period regardless of whether the application is ready.

Prefer:

```ts
await expect(
  page.getByText("Dashboard"),
).toBeVisible();
```

Other reliability practices:

* Use accessible locators.
* Wait for meaningful application conditions.
* Isolate test data.
* Avoid shared mutable state.
* Control external dependencies.
* Capture traces on failure.
* Investigate repeated retries rather than accepting them as normal.

Retries can help diagnose transient failures, but they should not hide genuine instability.

# 🗁 E2E Test Organization

A structured test directory makes a growing test suite easier to maintain.

Example:

```text
tests/
│
├── auth/
│   ├── login.spec.ts
│   ├── register.spec.ts
│   └── logout.spec.ts
│
├── products/
│   ├── listing.spec.ts
│   ├── search.spec.ts
│   └── filters.spec.ts
│
├── cart/
│   ├── add-to-cart.spec.ts
│   ├── update-quantity.spec.ts
│   └── remove-item.spec.ts
│
├── checkout/
│   ├── shipping.spec.ts
│   └── order-confirmation.spec.ts
│
├── pages/
│   ├── login-page.ts
│   └── checkout-page.ts
│
├── fixtures/
│   ├── users.ts
│   └── products.ts
│
└── auth.setup.ts
```

Organize tests according to application features or business workflows.

Avoid excessively deep structures for small projects.

# 🗁 E2E Testing in CI/CD

E2E tests should be integrated into the continuous integration pipeline.

A typical workflow:

```text
Pull Request
     |
     v
Install Dependencies
     |
     v
Lint and Type Check
     |
     v
Unit Tests
     |
     v
Integration Tests
     |
     v
Build Application
     |
     v
Start Test Environment
     |
     v
Run E2E Tests
     |
     v
Publish Test Report
     |
     v
Merge or Deploy
```

Example GitHub Actions workflow:

```yaml
name: E2E Tests

on:
  pull_request:
  push:
    branches:
      - main

jobs:
  e2e:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: npm

      - name: Install dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps

      - name: Run E2E tests
        run: npx playwright test

      - name: Upload Playwright report
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: playwright-report
          path: playwright-report/
          retention-days: 14
```

The example assumes the Playwright configuration starts the application through its `webServer` option.

Production pipelines should also configure required environment variables, test services, and credentials securely.

# 🗁 E2E Testing Best Practices

* Prioritize critical business workflows.
* Test complete user journeys.
* Prefer Playwright or Cypress for browser automation.
* Use accessible locators.
* Use meaningful assertions.
* Avoid arbitrary timeouts.
* Keep tests independent.
* Use controlled test data.
* Isolate external services where appropriate.
* Test important failure scenarios.
* Run critical tests in CI.
* Capture traces and screenshots for debugging.
* Use page objects when they reduce duplication.
* Test multiple browsers when required.
* Verify responsive behavior.
* Include accessibility checks.
* Keep the suite focused and maintainable.

# 🗁 Common E2E Testing Mistakes

**Testing every small interaction through E2E**

This creates a slow and expensive test suite. Use unit and integration tests for lower-level behavior.

**Using brittle selectors**

Selectors based on complex DOM structures break easily.

**Depending on production data**

Production data changes and should not be a dependency of automated tests.

**Using arbitrary waits**

Fixed delays make tests slower and less reliable.

**Sharing accounts across parallel tests**

Concurrent modifications can cause unexpected failures.

**Ignoring browser differences**

A test that passes in one browser may fail in another.

**Overusing retries**

Retries can conceal genuine defects.

**Testing implementation details**

E2E tests should focus on observable user behavior.

**Not cleaning test data**

Uncontrolled test data can affect subsequent executions.

**Running only E2E tests**

E2E testing does not replace unit, component, or integration testing.

# 🗁 Practical Exercises

**Exercise: Authentication E2E tests**

Create tests for:

* Login page visibility.
* Successful login.
* Invalid credentials.
* Logout.
* Protected route access.

**Exercise: Product discovery**

Create tests for:

* Product listing.
* Search.
* Filtering.
* Sorting.
* Product details.

**Exercise: Shopping cart**

Create tests for:

* Adding products.
* Updating quantities.
* Removing products.
* Calculating totals.
* Empty cart behavior.

**Exercise: Checkout**

Build a complete checkout workflow using a test payment environment.

Verify shipping information, order submission, and confirmation.

**Exercise: Responsive navigation**

Test desktop and mobile navigation at different viewport sizes.

**Exercise: Cross-browser testing**

Configure Chromium, Firefox, and WebKit projects and run the same critical workflow in each.

**Exercise: Visual regression**

Capture a homepage screenshot and configure visual snapshot assertions.

**Exercise: CI integration**

Create a GitHub Actions workflow that installs Playwright browsers, runs tests, and uploads test reports.

# 🗁 Key Takeaways

* E2E testing verifies complete application workflows from the user's perspective.
* It provides confidence that important features work across application boundaries.
* Playwright and Cypress are popular frontend E2E testing frameworks.
* Playwright supports Chromium, Firefox, and WebKit.
* Accessible locators and web-first assertions improve test reliability.
* Browser contexts help isolate test sessions.
* Authentication state can be reused for protected-page testing.
* Network interception provides controlled API responses.
* Page Object Model and fixtures help organize larger test suites.
* Test data should be predictable and isolated.
* Flaky tests should be investigated rather than hidden through retries.
* E2E tests should focus on critical business workflows and run in CI/CD.
* E2E testing complements unit, component, and integration testing rather than replacing them.

# JSX

JSX (JavaScript XML) is a syntax extension for JavaScript used by React to describe the structure of user interfaces.

It allows developers to write markup-like syntax directly inside JavaScript code.

```jsx
function App() {
  return <h1>Hello, React!</h1>;
}
```

JSX looks similar to HTML, but it follows JavaScript and React-specific rules.

It makes UI code easier to read, write, and maintain by keeping rendering logic and markup together.

# 🗁 Why JSX?

Without JSX, React elements can be created using `React.createElement()`.

```jsx
import React from "react";

function App() {
  return React.createElement(
    "h1",
    null,
    "Hello, React!"
  );
}
```

Using JSX, the same interface becomes simpler:

```jsx
function App() {
  return <h1>Hello, React!</h1>;
}
```

JSX provides several benefits:

* **Readability:** UI structures are easier to understand.
* **Maintainability:** Markup and related JavaScript logic stay together.
* **Expressiveness:** JavaScript expressions can be embedded directly into UI.
* **Developer experience:** Editors and tooling provide syntax highlighting, formatting, and error detection.

# 🗁 JSX vs HTML

JSX resembles HTML, but they are not identical.

| Feature | HTML | JSX |
| --- | --- | --- |
| JavaScript expressions | Not directly supported | Supported using `{}` |
| CSS class attribute | `class` | `className` |
| Label association | `for` | `htmlFor` |
| Inline styles | CSS string | JavaScript object |
| Attribute naming | Often lowercase | Some attributes use camelCase |
| Closing tags | Some elements can be omitted | Every element must be closed |
| JavaScript comments | Not supported directly | Supported inside expressions |

HTML:

```html
<div class="container">
  <label for="username">Username</label>
  <input id="username">
</div>
```

JSX:

```jsx
<div className="container">
  <label htmlFor="username">Username</label>
  <input id="username" />
</div>
```

# 🗁 JSX Syntax Rules

JSX follows specific syntax rules.

**Every element must be closed**

```jsx
function App() {
  return (
    <div>
      <h1>Hello</h1>
      <p>Welcome to React.</p>
      <img src="/logo.png" alt="Logo" />
      <input type="text" />
    </div>
  );
}
```

Self-closing elements must end with `/>`.

**A component must return one root element**

Incorrect:

```jsx
function App() {
  return (
    <h1>Hello</h1>
    <p>Welcome to React.</p>
  );
}
```

Correct:

```jsx
function App() {
  return (
    <div>
      <h1>Hello</h1>
      <p>Welcome to React.</p>
    </div>
  );
}
```

A fragment can also group multiple elements without introducing an additional DOM element.

```jsx
function App() {
  return (
    <>
      <h1>Hello</h1>
      <p>Welcome to React.</p>
    </>
  );
}
```

**Attribute values**

String attributes use quotation marks:

```jsx
<img src="/logo.png" alt="Company Logo" />
```

JavaScript expressions use curly braces:

```jsx
const imageUrl = "/logo.png";

function App() {
  return <img src={imageUrl} alt="Company Logo" />;
}
```

# 🗁 JavaScript Expressions in JSX

Curly braces `{}` allow JavaScript expressions to be embedded inside JSX.

```jsx
function App() {
  const name = "Muhammad";
  const age = 25;

  return (
    <div>
      <h1>Hello, {name}!</h1>
      <p>Your age is {age}.</p>
      <p>Next year, you will be {age + 1}.</p>
    </div>
  );
}
```

Expressions can contain:

* Variables
* Arithmetic operations
* String concatenation
* Function calls
* Ternary expressions
* Array methods
* Object property access

Example:

```jsx
function App() {
  const firstName = "John";
  const lastName = "Doe";

  return (
    <h1>
      Welcome, {firstName + " " + lastName}!
    </h1>
  );
}
```

**Expressions vs statements**

JSX curly braces expect JavaScript expressions, not statements.

Valid:

```jsx
<p>{10 + 20}</p>
<p>{name}</p>
<p>{isLoggedIn ? "Welcome" : "Please log in"}</p>
```

Invalid:

```jsx
<p>{if (isLoggedIn) { "Welcome" }}</p>
```

For statements such as `if`, calculate the value before returning JSX:

```jsx
function App() {
  const isLoggedIn = true;

  let message;

  if (isLoggedIn) {
    message = "Welcome back!";
  } else {
    message = "Please log in.";
  }

  return <h1>{message}</h1>;
}
```

# 🗁 JSX Attributes

JSX attributes configure HTML elements and React components.

String values:

```jsx
function App() {
  return (
    <a href="https://react.dev">
      Learn React
    </a>
  );
}
```

Dynamic values:

```jsx
function App() {
  const website = "https://react.dev";

  return (
    <a href={website}>
      Learn React
    </a>
  );
}
```

Boolean attributes:

```jsx
function App() {
  const isDisabled = true;

  return (
    <button disabled={isDisabled}>
      Submit
    </button>
  );
}
```

Boolean attributes can also use shorthand syntax:

```jsx
<input type="text" disabled />
```

Spread attributes:

```jsx
function App() {
  const inputProps = {
    type: "text",
    placeholder: "Enter your name",
    required: true,
  };

  return <input {...inputProps} />;
}
```

The spread syntax passes the object's properties as individual JSX attributes.

# 🗁 className and htmlFor

Some JSX attributes use JavaScript-compatible names instead of their HTML equivalents.

**className**

Use `className` instead of `class` when assigning CSS classes.

```jsx
function App() {
  return (
    <div className="container">
      <h1 className="title">Hello React</h1>
    </div>
  );
}
```

**htmlFor**

Use `htmlFor` instead of `for` when associating a label with a form element.

```jsx
function App() {
  return (
    <div>
      <label htmlFor="email">Email</label>
      <input id="email" type="email" />
    </div>
  );
}
```

Other commonly encountered JSX attribute names include:

| HTML attribute | JSX attribute |
| --- | --- |
| `class` | `className` |
| `for` | `htmlFor` |
| `tabindex` | `tabIndex` |
| `readonly` | `readOnly` |
| `maxlength` | `maxLength` |
| `autocomplete` | `autoComplete` |
| `onclick` | `onClick` |
| `onchange` | `onChange` |

React event handler names generally use camelCase.

# 🗁 Inline Styles in JSX

In JSX, the `style` attribute accepts a JavaScript object rather than a CSS string.

```jsx
function App() {
  return (
    <h1
      style={{
        color: "blue",
        fontSize: "32px",
        backgroundColor: "lightgray",
        padding: "20px",
      }}
    >
      Hello React
    </h1>
  );
}
```

Important rules:

* CSS properties generally use camelCase.
* The style value must be a JavaScript object.
* String values are used for CSS values such as colors and dimensions.
* Numeric values are generally interpreted as pixels for CSS properties that accept lengths.
* Some CSS properties are unitless, such as `opacity`, `zIndex`, and `fontWeight`.

Example:

```jsx
function App() {
  const headingStyle = {
    color: "darkblue",
    fontSize: 32,
    fontWeight: 700,
    opacity: 0.9,
    marginTop: 20,
  };

  return <h1 style={headingStyle}>Styled Heading</h1>;
}
```

Avoid using inline styles for every styling requirement. CSS files, CSS Modules, or utility-first frameworks are generally more maintainable for larger applications.

# 🗁 Conditional Rendering in JSX

Conditional rendering means displaying different UI elements depending on a condition.

**Ternary operator**

Use the ternary operator when choosing between two outcomes.

```jsx
function App() {
  const isLoggedIn = true;

  return (
    <div>
      {isLoggedIn ? (
        <h1>Welcome Back!</h1>
      ) : (
        <h1>Please Log In</h1>
      )}
    </div>
  );
}
```

**Logical AND operator**

Use `&&` when an element should appear only if a condition is true.

```jsx
function App() {
  const hasNotification = true;

  return (
    <div>
      <h1>Dashboard</h1>

      {hasNotification && (
        <p>You have new notifications.</p>
      )}
    </div>
  );
}
```

Be careful when using numeric values with `&&`.

```jsx
function App() {
  const messageCount = 0;

  return (
    <div>
      {messageCount > 0 && (
        <p>You have messages.</p>
      )}
    </div>
  );
}
```

The explicit comparison prevents `0` from being rendered as visible text.

**Conditional values before return**

For more complex conditions, use regular JavaScript before returning JSX.

```jsx
function App() {
  const userRole = "admin";

  let content;

  if (userRole === "admin") {
    content = <h1>Admin Dashboard</h1>;
  } else if (userRole === "user") {
    content = <h1>User Dashboard</h1>;
  } else {
    content = <h1>Guest Dashboard</h1>;
  }

  return <main>{content}</main>;
}
```

# 🗁 Rendering Lists in JSX

JavaScript array methods such as `map()` can generate JSX elements dynamically.

```jsx
function App() {
  const users = ["John", "Sarah", "David"];

  return (
    <ul>
      {users.map((user) => (
        <li key={user}>{user}</li>
      ))}
    </ul>
  );
}
```

For arrays of objects:

```jsx
function App() {
  const users = [
    { id: 1, name: "John" },
    { id: 2, name: "Sarah" },
    { id: 3, name: "David" },
  ];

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

**Understanding keys**

React uses keys to identify elements in a list across updates.

Good keys should be:

* Unique among sibling elements.
* Stable across renders.
* Associated with the identity of the data item.

Prefer database IDs or other stable identifiers.

Avoid array indexes when items can be inserted, removed, reordered, or otherwise change position.

Incorrect when list order can change:

```jsx
{users.map((user, index) => (
  <li key={index}>{user.name}</li>
))}
```

Better:

```jsx
{users.map((user) => (
  <li key={user.id}>{user.name}</li>
))}
```

# 🗁 Fragments

Fragments allow multiple JSX elements to be grouped without adding an extra DOM node.

Using a fragment:

```jsx
function App() {
  return (
    <React.Fragment>
      <h1>Dashboard</h1>
      <p>Welcome to your dashboard.</p>
    </React.Fragment>
  );
}
```

Using shorthand syntax:

```jsx
function App() {
  return (
    <>
      <h1>Dashboard</h1>
      <p>Welcome to your dashboard.</p>
    </>
  );
}
```

Fragments are useful when:

* A component needs to return multiple elements.
* An additional wrapper element would affect layout.
* You want to avoid unnecessary DOM nodes.
* Rendering multiple elements inside a list structure.

The explicit `React.Fragment` syntax also supports a `key` attribute when a keyed fragment is needed inside a list.

```jsx
import { Fragment } from "react";

function App() {
  const users = [
    { id: 1, name: "John" },
    { id: 2, name: "Sarah" },
  ];

  return (
    <dl>
      {users.map((user) => (
        <Fragment key={user.id}>
          <dt>{user.name}</dt>
          <dd>User account</dd>
        </Fragment>
      ))}
    </dl>
  );
}
```

# 🗁 JSX Comments

JavaScript comments cannot be written directly as ordinary markup inside JSX.

Use curly braces with JavaScript comment syntax.

```jsx
function App() {
  return (
    <div>
      {/* This is a JSX comment */}
      <h1>Hello React</h1>

      {/*
        This is a
        multiline JSX comment.
      */}
      <p>Welcome to the application.</p>
    </div>
  );
}
```

Outside JSX, use normal JavaScript comments:

```jsx
// This is a JavaScript comment

function App() {
  return <h1>Hello React</h1>;
}
```

# 🗁 Capitalization and JSX Element Types

JSX uses capitalization to distinguish between built-in HTML elements and custom components.

Lowercase names represent built-in HTML elements:

```jsx
function App() {
  return (
    <div>
      <h1>Hello</h1>
      <button>Click Me</button>
    </div>
  );
}
```

Uppercase names refer to JavaScript variables or imported React components:

```jsx
import Header from "./Header";

function App() {
  return (
    <div>
      <Header />
      <h1>Welcome</h1>
    </div>
  );
}
```

A lowercase custom variable is not treated as a component reference.

```jsx
const header = () => <h1>Header</h1>;

function App() {
  return <header />;
}
```

In this example, `header` is interpreted as a built-in HTML element name rather than the JavaScript variable.

Use an uppercase component name:

```jsx
const Header = () => <h1>Header</h1>;

function App() {
  return <Header />;
}
```

# 🗁 JavaScript Values in JSX

JSX can display many JavaScript values, but not every value is rendered as visible text.

| JavaScript value | Rendering behavior |
| --- | --- |
| String | Displays its text |
| Number | Displays its numeric value |
| `true` | No visible output |
| `false` | No visible output |
| `null` | No visible output |
| `undefined` | No visible output |
| Array of renderable values | Renders its contents |
| Plain object | Cannot be rendered directly as a child |

Example:

```jsx
function App() {
  const name = "John";
  const age = 25;
  const isActive = true;

  return (
    <div>
      <p>{name}</p>
      <p>{age}</p>
      <p>{isActive}</p>
    </div>
  );
}
```

The name and age are displayed. The boolean value does not produce visible text.

To display an object, access one of its properties:

```jsx
function App() {
  const user = {
    name: "John",
    role: "Developer",
  };

  return (
    <div>
      <p>{user.name}</p>
      <p>{user.role}</p>
    </div>
  );
}
```

For debugging, an object can be converted into a string:

```jsx
function App() {
  const user = {
    name: "John",
    role: "Developer",
  };

  return (
    <pre>{JSON.stringify(user, null, 2)}</pre>
  );
}
```

# 🗁 JSX Escaping and Security

React escapes text values inserted through JSX, helping prevent HTML injection.

```jsx
function App() {
  const userInput = "<script>alert('Hello')</script>";

  return <p>{userInput}</p>;
}
```

React renders the value as text rather than interpreting it as an HTML script element.

Avoid inserting untrusted HTML through `dangerouslySetInnerHTML`.

```jsx
function App() {
  const htmlContent = "<strong>Hello</strong>";

  return (
    <div
      dangerouslySetInnerHTML={{
        __html: htmlContent,
      }}
    />
  );
}
```

This API bypasses React's normal text rendering behavior. Only use it when the HTML is trusted or has been properly sanitized.

# 🗁 How JSX Works Internally

Browsers do not execute JSX syntax directly.

A build tool processes JSX and transforms it into JavaScript that the browser can execute.

For example:

```jsx
function App() {
  return <h1>Hello React</h1>;
}
```

Modern React tooling generally transforms JSX using the automatic JSX runtime into calls such as:

```javascript
import { jsx as _jsx } from "react/jsx-runtime";

function App() {
  return _jsx("h1", {
    children: "Hello React",
  });
}
```

The exact generated code depends on the compiler and its configuration.

The transformation process can be understood as:

* Developer writes JSX.
* A compiler such as Babel or the toolchain's JSX transformer processes it.
* JSX is transformed into JavaScript calls.
* The browser executes the resulting JavaScript.
* React uses the resulting element descriptions to render the interface.

You generally do not need to write the transformed code manually.

# 🗁 Common JSX Mistakes

**Using `class` instead of `className`**

Incorrect:

```jsx
<div class="container">Hello</div>
```

Correct:

```jsx
<div className="container">Hello</div>
```

**Forgetting to close elements**

Incorrect:

```jsx
<img src="/logo.png">
```

Correct:

```jsx
<img src="/logo.png" />
```

**Returning multiple root elements**

Incorrect:

```jsx
function App() {
  return (
    <h1>Hello</h1>
    <p>Welcome</p>
  );
}
```

Correct:

```jsx
function App() {
  return (
    <>
      <h1>Hello</h1>
      <p>Welcome</p>
    </>
  );
}
```

**Using CSS strings for inline styles**

Incorrect:

```jsx
<div style="color: red">Hello</div>
```

Correct:

```jsx
<div style={{ color: "red" }}>Hello</div>
```

**Using statements inside JSX expressions**

Incorrect:

```jsx
<div>
  {if (isLoggedIn) {
    return "Welcome";
  }}
</div>
```

Correct:

```jsx
<div>
  {isLoggedIn ? "Welcome" : "Please log in"}
</div>
```

**Rendering objects directly**

Incorrect:

```jsx
const user = { name: "John" };

function App() {
  return <p>{user}</p>;
}
```

Correct:

```jsx
const user = { name: "John" };

function App() {
  return <p>{user.name}</p>;
}
```

**Forgetting keys in lists**

Incorrect:

```jsx
{users.map((user) => (
  <li>{user.name}</li>
))}
```

Correct:

```jsx
{users.map((user) => (
  <li key={user.id}>{user.name}</li>
))}
```

# 🗁 JSX Best Practices

* Keep JSX readable and consistently formatted.
* Use meaningful variable and component names.
* Use fragments instead of unnecessary wrapper elements.
* Use `className` for CSS classes.
* Use JavaScript expressions only where they improve clarity.
* Move complex calculations outside JSX.
* Use stable keys when rendering lists.
* Avoid deeply nested conditional expressions.
* Prefer reusable style definitions over large inline style objects.
* Keep rendering logic straightforward.
* Never render untrusted HTML without proper sanitization.
* Use a formatter such as Prettier to maintain consistent formatting.

# 🗁 Practical Example

The following example combines several JSX concepts into one small interface.

```jsx
function App() {
  const user = {
    name: "Muhammad",
    role: "Software Engineer",
    isLoggedIn: true,
  };

  const skills = [
    { id: 1, name: "JavaScript" },
    { id: 2, name: "React" },
    { id: 3, name: "TypeScript" },
  ];

  const headingStyle = {
    color: "darkblue",
    fontSize: "28px",
  };

  return (
    <main className="profile">
      <h1 style={headingStyle}>
        Developer Profile
      </h1>

      {user.isLoggedIn ? (
        <>
          <h2>Welcome, {user.name}!</h2>
          <p>Role: {user.role}</p>

          <h3>Technical Skills</h3>

          <ul>
            {skills.map((skill) => (
              <li key={skill.id}>
                {skill.name}
              </li>
            ))}
          </ul>
        </>
      ) : (
        <p>Please log in to view your profile.</p>
      )}
    </main>
  );
}

export default App;
```

This example demonstrates:

* JSX elements and nesting.
* JavaScript expressions.
* Dynamic text values.
* Conditional rendering.
* Fragments.
* List rendering with stable keys.
* JSX attributes.
* Inline styles.

# 🗁 Practice Exercises

**Beginner**

* Create a heading displaying your name.
* Display your profession using a JavaScript variable.
* Create a paragraph showing the result of an arithmetic expression.
* Create an image with `src` and `alt` attributes.
* Create a form label associated with an input using `htmlFor`.

**Intermediate**

* Create a profile card using JSX.
* Apply inline styles through a JavaScript object.
* Display different messages using a ternary operator.
* Render a list of programming languages using `map()`.
* Display a notification only when a condition is true.
* Use a fragment to return multiple elements without an additional wrapper.

**Advanced**

* Build a developer profile interface using an array of objects.
* Display different dashboard content depending on the user's role.
* Render a list of projects with stable keys.
* Create a reusable style object and apply it to multiple elements.
* Combine conditional rendering and list rendering in a single interface.

# 🗁 Further Reading

* [React: Writing Markup with JSX](https://react.dev/learn/writing-markup-with-jsx)
* [React: JavaScript in JSX with Curly Braces](https://react.dev/learn/javascript-in-jsx-with-curly-braces)
* [React: Conditional Rendering](https://react.dev/learn/conditional-rendering)
* [React: Rendering Lists](https://react.dev/learn/rendering-lists)
* [React: Passing Props to a Component](https://react.dev/learn/passing-props-to-a-component)

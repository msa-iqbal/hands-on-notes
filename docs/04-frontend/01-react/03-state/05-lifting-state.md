# Lifting State Up in React

Lifting state up is a React pattern in which state is moved from a child component to its closest common parent component.

This pattern allows multiple components to share and coordinate the same state without maintaining separate copies of the same information.

When two or more components need access to the same changing data, placing that state in their common parent creates a single source of truth.

The parent manages the state and passes the necessary values and update functions to its children through props.

# 🗁 What Is Lifting State Up?

Lifting state up means moving state from a component to a higher-level component that needs to coordinate multiple descendants.

Consider two components:

* `TemperatureInput` allows users to enter a temperature.
* `TemperatureDisplay` displays a converted temperature.

If both components need the same temperature value, keeping independent state in each component can create synchronization problems.

Instead, move the temperature state into their common parent.

```text
             App
              |
       Temperature State
              |
       +------+------+
       |             |
 TemperatureInput  TemperatureDisplay
```

The parent owns the state, while both children receive the information they need.

# 🗁 Why Lift State Up?

Consider two independent components that maintain their own state.

```jsx
import { useState } from "react";

function FirstCounter() {
  const [count, setCount] = useState(0);

  return (
    <button onClick={() => setCount(count + 1)}>
      First: {count}
    </button>
  );
}

function SecondCounter() {
  const [count, setCount] = useState(0);

  return (
    <button onClick={() => setCount(count + 1)}>
      Second: {count}
    </button>
  );
}

function App() {
  return (
    <div>
      <FirstCounter />
      <SecondCounter />
    </div>
  );
}
```

Each component maintains its own counter.

Updating one counter does not update the other.

This is appropriate when the counters represent independent information.

However, suppose both components should display and modify the same counter. Independent state would be the wrong architecture.

The state should be lifted into their common parent.

# 🗁 Finding the Closest Common Parent

The closest common parent is the nearest component in the component tree that contains all components requiring access to the same state.

Consider this structure:

```text
App
 |
 +-- Dashboard
 |    |
 |    +-- UserProfile
 |    |
 |    +-- UserStatistics
 |
 +-- Sidebar
```

If `UserProfile` and `UserStatistics` need the same user information, their closest common parent is `Dashboard`.

The state can be moved into `Dashboard` rather than placing it unnecessarily in `App`.

**General principle:**

* Identify every component that needs the state.
* Find their closest common parent.
* Move the state into that parent.
* Pass the state and required update functions through props.

Avoid lifting state higher than necessary.

# 🗁 Basic Lifting State Up Example

Suppose two counter components should share one counter value.

**Parent component:**

```jsx
import { useState } from "react";

function App() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <h1>Shared Counter</h1>

      <CounterDisplay count={count} />

      <CounterControls
        count={count}
        setCount={setCount}
      />
    </div>
  );
}

export default App;
```

**Display component:**

```jsx
function CounterDisplay({ count }) {
  return <h2>Count: {count}</h2>;
}
```

**Controls component:**

```jsx
function CounterControls({ count, setCount }) {
  return (
    <div>
      <button onClick={() => setCount(count + 1)}>
        Increment
      </button>

      <button onClick={() => setCount(count - 1)}>
        Decrement
      </button>
    </div>
  );
}
```

Now both components work with the same state.

The parent owns the state, and the children receive the required values and update function through props.

# 🗁 Parent as the Single Source of Truth

When multiple components share information, the parent should generally own one authoritative state value.

This is called a single source of truth.

```text
              App
               |
          Shared State
               |
       +-------+-------+
       |               |
   Component A     Component B
       |               |
       +-------+-------+
               |
        Shared Data
```

Instead of maintaining separate copies, both components receive the same source value.

**Benefits:**

* Prevents conflicting state values.
* Keeps components synchronized.
* Makes data flow easier to understand.
* Centralizes ownership of shared information.
* Simplifies coordination between components.

# 🗁 Passing State Through Props

After lifting state, the parent passes data to children using props.

```jsx
function Parent() {
  const [message, setMessage] = useState("Hello");

  return (
    <Child message={message} />
  );
}

function Child({ message }) {
  return <p>{message}</p>;
}
```

The child receives the current value but does not own it.

When the parent updates the state, React renders the relevant component tree using the new value.

Props are the primary mechanism for passing data from parent components to their children.

# 🗁 Passing Update Functions Through Props

A child component can request a parent-owned state update by calling a function passed through props.

```jsx
function Parent() {
  const [name, setName] = useState("Guest");

  function updateName(newName) {
    setName(newName);
  }

  return (
    <div>
      <h2>{name}</h2>

      <NameEditor
        name={name}
        onNameChange={updateName}
      />
    </div>
  );
}

function NameEditor({ name, onNameChange }) {
  return (
    <input
      value={name}
      onChange={(event) =>
        onNameChange(event.target.value)
      }
    />
  );
}
```

The responsibilities are separated:

* The parent owns and updates the state.
* The child displays and edits the value.
* The callback communicates the requested change to the parent.

This pattern is useful for forms, filters, tabs, counters, and interactive dashboards.

# 🗁 Controlled Components

A controlled component receives its current value from its parent and reports changes through a callback.

```jsx
function TextInput({ value, onChange }) {
  return (
    <input
      value={value}
      onChange={(event) => onChange(event.target.value)}
    />
  );
}
```

The parent controls the value:

```jsx
function App() {
  const [username, setUsername] = useState("");

  return (
    <div>
      <TextInput
        value={username}
        onChange={setUsername}
      />

      <p>Username: {username}</p>
    </div>
  );
}
```

The input does not maintain an independent copy of the username.

Its displayed value comes from the parent.

This makes the parent the authoritative owner of the input value.

# 🗁 Sharing State Between Sibling Components

Sibling components cannot directly share local state with each other.

They can communicate through their common parent.

Consider a temperature converter.

One component accepts Celsius input, while another displays the Fahrenheit conversion.

**Parent component:**

```jsx
import { useState } from "react";

function App() {
  const [celsius, setCelsius] = useState(0);

  const fahrenheit = (celsius * 9) / 5 + 32;

  return (
    <div>
      <h1>Temperature Converter</h1>

      <CelsiusInput
        value={celsius}
        onChange={setCelsius}
      />

      <FahrenheitDisplay value={fahrenheit} />
    </div>
  );
}

export default App;
```

**Celsius input:**

```jsx
function CelsiusInput({ value, onChange }) {
  return (
    <div>
      <label>Celsius:</label>

      <input
        type="number"
        value={value}
        onChange={(event) =>
          onChange(Number(event.target.value))
        }
      />
    </div>
  );
}
```

**Fahrenheit display:**

```jsx
function FahrenheitDisplay({ value }) {
  return (
    <p>Fahrenheit: {value.toFixed(2)}°F</p>
  );
}
```

The data flow is:

```text
User Changes Celsius
         |
         v
CelsiusInput
         |
         v
Parent State Updates
         |
         v
Parent Re-renders
         |
         v
Fahrenheit Recalculated
         |
         v
FahrenheitDisplay Updates
```

The sibling components do not need direct communication because the parent coordinates their shared data.

# 🗁 Lifting State Up in Forms

Lifting state up is especially useful when multiple form components need to work with the same form data.

```jsx
import { useState } from "react";

function RegistrationForm() {
  const [formData, setFormData] = useState({
    name: "",
    email: "",
    password: "",
  });

  function handleChange(event) {
    const { name, value } = event.target;

    setFormData((previousData) => ({
      ...previousData,
      [name]: value,
    }));
  }

  return (
    <div>
      <NameField
        value={formData.name}
        onChange={handleChange}
      />

      <EmailField
        value={formData.email}
        onChange={handleChange}
      />

      <PasswordField
        value={formData.password}
        onChange={handleChange}
      />

      <FormPreview formData={formData} />
    </div>
  );
}

function NameField({ value, onChange }) {
  return (
    <input
      name="name"
      value={value}
      onChange={onChange}
      placeholder="Name"
    />
  );
}

function EmailField({ value, onChange }) {
  return (
    <input
      name="email"
      type="email"
      value={value}
      onChange={onChange}
      placeholder="Email"
    />
  );
}

function PasswordField({ value, onChange }) {
  return (
    <input
      name="password"
      type="password"
      value={value}
      onChange={onChange}
      placeholder="Password"
    />
  );
}

function FormPreview({ formData }) {
  return (
    <div>
      <h3>Form Preview</h3>
      <p>Name: {formData.name}</p>
      <p>Email: {formData.email}</p>
    </div>
  );
}
```

The parent owns the complete form state.

Each input receives its current value and a shared change handler.

The preview component receives the same form data and displays the current values.

# 🗁 Lifting State Up with Conditional Rendering

Shared state can control what multiple components display.

```jsx
function App() {
  const [activeTab, setActiveTab] = useState("profile");

  return (
    <div>
      <TabNavigation
        activeTab={activeTab}
        onTabChange={setActiveTab}
      />

      <TabContent activeTab={activeTab} />
    </div>
  );
}

function TabNavigation({ activeTab, onTabChange }) {
  return (
    <div>
      <button
        onClick={() => onTabChange("profile")}
        disabled={activeTab === "profile"}
      >
        Profile
      </button>

      <button
        onClick={() => onTabChange("settings")}
        disabled={activeTab === "settings"}
      >
        Settings
      </button>
    </div>
  );
}

function TabContent({ activeTab }) {
  if (activeTab === "profile") {
    return <h2>Profile Page</h2>;
  }

  if (activeTab === "settings") {
    return <h2>Settings Page</h2>;
  }

  return null;
}
```

The navigation and content components use the same parent-owned state.

Changing the active tab updates both components consistently.

# 🗁 Lifting State Up vs Prop Drilling

Lifting state up and prop drilling are related concepts, but they describe different aspects of component data flow.

**Lifting state up**

Moves state to a common ancestor so multiple components can share one source of truth.

**Prop drilling**

Passing props through intermediate components to reach a deeply nested descendant.

Consider:

```text
App
 |
 +-- Dashboard
      |
      +-- Layout
           |
           +-- UserProfile
```

If `App` owns user state and passes it through `Dashboard` and `Layout` to `UserProfile`, this is prop drilling.

Prop drilling is not automatically bad. For a small component tree, it is often the simplest solution.

For deeply nested or widely shared state, Context or a dedicated state-management solution may be more appropriate.

# 🗁 When Should You Lift State Up?

Lift state when multiple components need to coordinate the same information.

Common situations include:

* Multiple inputs editing one form.
* Sibling components displaying the same data.
* A parent coordinating child component behavior.
* Search filters affecting multiple components.
* Shared counters or selections.
* Tabs controlling different content panels.
* A shopping cart shared by multiple interface components.

Do not lift every state variable into the root component.

State should remain as close as practical to the components that use it.

# 🗁 When Should You Avoid Lifting State Up?

Lifting state too high can create unnecessary complexity.

Consider a component that manages a temporary dropdown:

```jsx
function Dropdown() {
  const [isOpen, setIsOpen] = useState(false);

  return (
    <div>
      <button onClick={() => setIsOpen((value) => !value)}>
        Toggle
      </button>

      {isOpen && <p>Dropdown content</p>}
    </div>
  );
}
```

If no other component needs to know whether the dropdown is open, its state should remain local.

Avoid lifting state when:

* Only one component needs the information.
* The value is temporary and local.
* Moving the state higher creates unnecessary props.
* Unrelated components would re-render without a meaningful reason.
* The state does not need to be shared or coordinated.

The objective is not to centralize all state. It is to place each state value at the appropriate ownership level.

# 🗁 Common Mistakes

**Keeping duplicate state in siblings**

If two components need the same changing value, separate state variables can become inconsistent.

Use one shared state value in their common parent.

**Lifting state too high**

Moving all state into the root component creates unnecessary complexity.

Choose the closest common parent.

**Passing unnecessary props**

Only pass the data and callbacks that a child actually needs.

**Mutating parent-owned state in children**

Children should request updates through callbacks rather than directly modifying objects or arrays received through props.

**Duplicating props into local state**

Copying a prop into state can create synchronization problems unless intentionally managing an independent editable snapshot.

**Creating excessive callback chains**

For deeply nested component trees, consider Context or another appropriate state-management approach instead of passing callbacks through many unrelated components.

# 🗁 Best Practices

* Identify which components need access to shared data.
* Find their closest common parent.
* Keep one authoritative source of truth.
* Pass state values through props.
* Pass update callbacks when children need to request changes.
* Use controlled components for parent-managed form values.
* Keep independent state local.
* Avoid lifting state unnecessarily high.
* Keep child components focused on their responsibilities.
* Use Context when prop drilling becomes difficult to maintain.
* Use reducers when shared state transitions become complex.

# 🗁 Practical Exercises

**Exercise: Shared Counter**

Create two sibling components:

* One displays the counter.
* Another provides increment and decrement buttons.

Lift the counter state into their common parent.

**Exercise: Temperature Converter**

Create a Celsius input and Fahrenheit display.

Store only the Celsius value and derive Fahrenheit.

**Exercise: Searchable Product List**

Create:

* A search input.
* A product list.
* A result count.

Lift the search state into their common parent and derive the filtered products and count.

**Exercise: Multi-Component Form**

Create a registration form with separate components for:

* Name.
* Email.
* Password.
* Form preview.

Manage the complete form data in the parent.

**Exercise: Tabs Interface**

Create navigation buttons and separate content components.

Lift the active tab state into their common parent.

**Exercise: Shopping Cart**

Create:

* Product listing.
* Add-to-cart buttons.
* Cart summary.
* Cart item list.

Manage the shared cart state in an appropriate common parent and pass the required values and callbacks to children.

# 🗁 Key Takeaways

* Lifting state up means moving state to a common parent.
* It allows multiple components to share the same information.
* The closest common parent is usually the appropriate state owner.
* The parent becomes the single source of truth.
* State values and update callbacks are passed through props.
* Children can request updates without owning the shared state.
* Controlled components are a common application of this pattern.
* Lifting state up helps coordinate sibling components.
* Prop drilling can become a maintenance concern in deeply nested trees.
* Keep local state local when sharing is unnecessary.
* The goal is appropriate state ownership, not centralized state everywhere.

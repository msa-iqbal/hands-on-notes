# Introduction to React

React is a JavaScript library used to build interactive user interfaces. It allows developers to create applications using small, reusable pieces called components.

Instead of manually updating individual DOM elements whenever data changes, React lets developers describe what the interface should look like for a particular state. React then manages the rendering process and updates the interface when necessary.

React is widely used for building single-page applications, dashboards, e-commerce platforms, administrative systems, and complex web interfaces.

# 🗁 What Is React?

React is an open-source JavaScript library originally developed by Facebook (now Meta).

Its primary purpose is to build the user interface layer of an application.

React provides several core capabilities:

* **Component-based architecture:** Build interfaces using independent, reusable components.
* **Declarative UI:** Describe the desired interface instead of manually manipulating DOM elements.
* **State management:** Maintain data that changes over time and update the UI accordingly.
* **One-way data flow:** Pass data from parent components to child components through props.
* **Composition:** Combine smaller components to create complex interfaces.
* **React Hooks:** Use state and other React features inside functional components.

React focuses on user interfaces rather than providing every feature required by a complete application. Developers commonly combine it with routing, data-fetching, testing, and build tools.

# 🗁 Why Use React?

Building complex interfaces with traditional DOM manipulation can become difficult as application requirements grow.

React addresses this complexity through reusable components and declarative rendering.

Key advantages include:

* **Reusability:** Components can be reused across different parts of an application.
* **Maintainability:** Interfaces can be divided into smaller, independently understandable units.
* **Predictable UI updates:** The interface is derived from component props and state.
* **Large ecosystem:** Many libraries and development tools integrate with React.
* **Flexible architecture:** React can be introduced into an existing application or used to build an entire frontend.
* **Developer experience:** JSX, hooks, and component composition provide expressive development patterns.
* **Cross-platform ecosystem:** React concepts are also used by React Native for building native mobile applications.

# 🗁 Declarative vs Imperative Programming

One of React's most important ideas is declarative UI development.

**Imperative programming** describes the individual steps required to perform an operation.

```javascript
const button = document.querySelector("#counter");
const output = document.querySelector("#output");

let count = 0;

button.addEventListener("click", () => {
  count++;

  output.textContent = count;
});
```

In this approach, the developer manually selects DOM elements, registers event handlers, changes variables, and updates the DOM.

**Declarative programming** describes what the UI should display for a given state.

```jsx
import { useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <p>Count: {count}</p>

      <button onClick={() => setCount(count + 1)}>
        Increment
      </button>
    </div>
  );
}

export default Counter;
```

In this approach, React manages the rendering process. When the state changes, React renders the component again and updates the necessary DOM elements.

| Imperative Approach | Declarative Approach |
| --- | --- |
| Describes how to update the UI | Describes what the UI should display |
| Often involves direct DOM manipulation | Uses component rendering |
| Developer manages DOM updates | React manages DOM updates |
| UI logic can become difficult to organize | UI logic can be divided into components |

# 🗁 Component-Based Architecture

A React application is built from components.

A component is a reusable piece of UI that can contain markup, logic, and styling.

For example, an e-commerce application might contain:

```text
App
├── Header
│   ├── Logo
│   ├── SearchBar
│   └── Navigation
├── Main
│   ├── Sidebar
│   └── ProductList
│       ├── ProductCard
│       ├── ProductCard
│       └── ProductCard
└── Footer
```

Each component has a specific responsibility.

For example:

* `Header` displays the application header.
* `Navigation` displays navigation links.
* `ProductList` displays a collection of products.
* `ProductCard` displays an individual product.
* `Footer` displays footer information.

A component can be reused multiple times with different data.

# 🗁 How React Works

React follows a rendering process that connects component data with the displayed interface.

The simplified workflow is:

```text
User Interaction
       |
       v
State or Props Change
       |
       v
React Schedules an Update
       |
       v
Component Rendering
       |
       v
Reconciliation
       |
       v
DOM Commit
       |
       v
Updated Interface
```

The important stages are:

* **Trigger:** An update is scheduled, commonly because state or props changed.
* **Render:** React calls the relevant component functions to calculate the next UI.
* **Reconciliation:** React determines what changed between the previous and next UI descriptions.
* **Commit:** React applies the required changes to the DOM.

Rendering a component does not necessarily mean that React will update the DOM. If the resulting output does not require a DOM change, React can avoid unnecessary mutations.

# 🗁 React and the Virtual DOM

The Virtual DOM is an in-memory representation of the UI that React uses to coordinate rendering updates.

When a component renders, React produces a new description of its output. React compares this result with the previous one to determine which changes need to be committed.

For example, consider a counter displaying:

```text
Count: 0
```

After the user clicks the increment button:

```text
Count: 1
```

React calculates the updated component output and commits the necessary DOM change.

The Virtual DOM is an implementation concept, not a separate browser DOM. React also supports rendering to environments other than the browser DOM.

# 🗁 React vs JavaScript

JavaScript is a programming language, while React is a library built using JavaScript.

| JavaScript | React |
| --- | --- |
| General-purpose programming language | UI development library |
| Can manipulate the DOM directly | Manages UI rendering |
| Does not require a component architecture | Encourages component-based architecture |
| Provides language features and APIs | Provides UI-specific abstractions |
| Can build browser applications without a framework | Commonly used to build complex frontend applications |

React does not replace JavaScript. Developers still use JavaScript fundamentals such as variables, functions, objects, arrays, modules, promises, and event handling when building React applications.

# 🗁 React vs Other Frontend Frameworks

React is one of several popular technologies for building frontend applications.

| Technology | Category | Main Characteristics |
| --- | --- | --- |
| React | UI library | Component-based, declarative UI |
| Angular | Frontend framework | Integrated framework with TypeScript and dependency injection |
| Vue | Frontend framework | Reactive, component-based development |
| Svelte | UI framework/compiler | Compiler-based component development |

The choice depends on application requirements, team experience, ecosystem, and architectural preferences.

# 🗁 Where React Is Used

React is suitable for many types of applications:

* Single-page applications (SPAs).
* E-commerce platforms.
* Admin dashboards.
* Content management interfaces.
* Social networking applications.
* Analytics and reporting dashboards.
* SaaS applications.
* Interactive forms and data-entry systems.
* Real-time user interfaces.

React can also be used with frameworks such as Next.js to support server rendering, static generation, routing, and other application capabilities.

# 🗁 React Development Requirements

Before learning React, you should understand the following technologies:

| Prerequisite | Required Knowledge |
| --- | --- |
| HTML | Elements, attributes, forms, and semantic markup |
| CSS | Selectors, box model, Flexbox, Grid, and responsive design |
| JavaScript | Variables, functions, arrays, objects, and modules |
| ES6+ | Arrow functions, destructuring, spread syntax, and template literals |
| Array methods | `map()`, `filter()`, `find()`, and `reduce()` |
| DOM | Basic understanding of browser DOM manipulation |
| Asynchronous JavaScript | Promises, `async`, and `await` |
| npm | Installing and managing JavaScript packages |

Strong JavaScript fundamentals make React considerably easier to understand.

# 🗁 Important React Terminology

| Term | Meaning |
| --- | --- |
| Component | Reusable unit of UI |
| JSX | JavaScript syntax extension for describing UI |
| Props | Inputs passed to a component |
| State | Component-managed data that can trigger rendering |
| Hook | Function that provides access to React features |
| Context | Mechanism for sharing values through a component tree |
| Ref | Object used to retain a value or reference a DOM element |
| Virtual DOM | In-memory UI representation used in React's rendering process |
| Reconciliation | Process of determining changes between UI descriptions |
| Fragment | Groups elements without adding an extra DOM element |
| Key | Stable identity used when rendering collections of elements |
| React DOM | Package that integrates React with the browser DOM |

# 🗁 Key Takeaways

* React is a JavaScript library for building user interfaces.
* It uses a declarative and component-based programming model.
* Components are the fundamental building blocks of React applications.
* JSX allows developers to describe UI using JavaScript syntax extensions.
* Props pass data between components.
* State represents changing data and can trigger rendering updates.
* React manages the rendering and DOM update process.
* React is commonly combined with other tools to build complete applications.

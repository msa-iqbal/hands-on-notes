# useReducer Hook

The `useReducer` Hook is a React state management Hook that allows components to manage state through a reducer function.

It is particularly useful when state contains multiple related values, when updates involve complex transitions, or when several actions modify the same state.

Instead of directly updating state with setter functions, `useReducer` uses **actions** to describe what should happen and a **reducer** to determine the resulting state.

# 🗁 What Is useReducer?

`useReducer` is a built-in React Hook that manages component state using a reducer function.

A reducer receives the current state and an action, then returns the next state.

The basic syntax is:

```jsx
const [state, dispatch] = useReducer(reducer, initialArg);
```

The three important concepts are:

* **State:** The current data managed by the reducer.
* **Reducer:** A function that determines how state changes.
* **Dispatch:** A function used to send actions to the reducer.

The general data flow looks like this:

```text
User Interaction
       |
       v
   dispatch(action)
       |
       v
   Reducer Function
       |
       v
   Next State
       |
       v
 Component Re-render
```

# 🗁 useReducer Syntax

The complete `useReducer` signature is:

```jsx
const [state, dispatch] = useReducer(
  reducer,
  initialArg,
  init
);
```

Parameters:

| Parameter | Description |
| --- | --- |
| `reducer` | Function that calculates the next state. |
| `initialArg` | Initial value passed to the reducer or initializer. |
| `init` | Optional function that calculates the initial state lazily. |

Return values:

| Return value | Description |
| --- | --- |
| `state` | Current state value. |
| `dispatch` | Function that sends an action to the reducer. |

The reducer has the following structure:

```jsx
function reducer(state, action) {
  // Determine the next state.
  return nextState;
}
```

A reducer must return the next state. It should not directly modify the existing state.

# 🗁 Your First useReducer Example

A counter is a simple way to understand how `useReducer` works.

```jsx
import { useReducer } from "react";

function counterReducer(state, action) {
  switch (action.type) {
    case "increment":
      return state + 1;

    case "decrement":
      return state - 1;

    case "reset":
      return 0;

    default:
      return state;
  }
}

function Counter() {
  const [count, dispatch] = useReducer(
    counterReducer,
    0
  );

  return (
    <div>
      <h2>Count: {count}</h2>

      <button
        onClick={() => dispatch({ type: "increment" })}
      >
        Increment
      </button>

      <button
        onClick={() => dispatch({ type: "decrement" })}
      >
        Decrement
      </button>

      <button
        onClick={() => dispatch({ type: "reset" })}
      >
        Reset
      </button>
    </div>
  );
}

export default Counter;
```

How it works:

* `useReducer` initializes the counter with `0`.
* Clicking Increment dispatches an `increment` action.
* The reducer receives the current count and the action.
* The reducer returns the updated count.
* React renders the component with the new state.

Notice that the component does not directly calculate the next count. The reducer owns that transition logic.

# 🗁 Understanding Actions

An action describes an event or operation that should change the state.

Actions are commonly represented as JavaScript objects.

```jsx
{ type: "increment" }
```

An action usually contains a `type` property that identifies the operation.

It can also contain additional data, commonly stored in a `payload` property.

```jsx
{
  type: "incrementBy",
  payload: 5
}
```

A reducer can use that payload:

```jsx
function counterReducer(state, action) {
  switch (action.type) {
    case "increment":
      return state + 1;

    case "decrement":
      return state - 1;

    case "incrementBy":
      return state + action.payload;

    default:
      return state;
  }
}
```

Dispatching actions:

```jsx
dispatch({ type: "increment" });

dispatch({ type: "decrement" });

dispatch({
  type: "incrementBy",
  payload: 5
});
```

**Action naming conventions:**

Use descriptive names that communicate what happened.

```jsx
{ type: "userLoggedIn", payload: user }
{ type: "userLoggedOut" }
{ type: "profileUpdated", payload: profile }
{ type: "itemAdded", payload: item }
{ type: "itemRemoved", payload: itemId }
```

For larger applications, consistent action naming makes reducer logic easier to understand and maintain.

# 🗁 Understanding dispatch

The `dispatch` function sends an action to the reducer.

```jsx
dispatch({
  type: "increment",
});
```

React processes the dispatched action, calls the reducer with the current state and action, and schedules a render using the returned state.

You should not call the reducer manually to update component state.

Incorrect:

```jsx
counterReducer(count, {
  type: "increment"
});
```

Correct:

```jsx
dispatch({
  type: "increment"
});
```

Important characteristics:

* Dispatch does not directly mutate the current state.
* React processes dispatched actions and schedules the necessary update.
* The current render's state remains a snapshot.
* The `dispatch` function has a stable identity across renders.

For example:

```jsx
function Counter() {
  const [count, dispatch] = useReducer(
    counterReducer,
    0
  );

  function handleIncrement() {
    dispatch({ type: "increment" });

    console.log(count);
  }

  return (
    <button onClick={handleIncrement}>
      Increment: {count}
    </button>
  );
}
```

The `console.log(count)` statement reads the state snapshot belonging to the current render. It does not immediately read the next state.

# 🗁 Reducer Purity

A reducer must be a pure function.

A pure reducer:

* Receives state and an action.
* Calculates the next state.
* Returns the result.
* Does not modify external data.
* Does not produce side effects.

Example of a pure reducer:

```jsx
function counterReducer(state, action) {
  switch (action.type) {
    case "increment":
      return state + 1;

    case "decrement":
      return state - 1;

    default:
      return state;
  }
}
```

Avoid performing side effects inside reducers.

Incorrect:

```jsx
function reducer(state, action) {
  fetch("/api/users");

  return {
    ...state,
    updatedAt: Date.now()
  };
}
```

Why is this incorrect?

* Network requests are side effects.
* `Date.now()` introduces non-deterministic behavior.
* A reducer may be called more than once in development to help identify impure logic.
* Side effects make reducers difficult to test and reason about.

Instead, perform asynchronous operations in event handlers, Effects, or dedicated data-fetching logic. Dispatch the result when it becomes available.

```jsx
async function handleLoadUsers() {
  dispatch({ type: "loading" });

  try {
    const response = await fetch("/api/users");

    if (!response.ok) {
      throw new Error("Failed to fetch users");
    }

    const users = await response.json();

    dispatch({
      type: "success",
      payload: users
    });
  } catch (error) {
    dispatch({
      type: "error",
      payload: error.message
    });
  }
}
```

The reducer remains responsible only for state transitions.

# 🗁 Immutable State Updates

Reducers must never mutate existing state.

React expects reducers to return the next state without modifying the previous state object.

Incorrect:

```jsx
function reducer(state, action) {
  state.count += 1;

  return state;
}
```

This mutates the existing object and returns the same reference.

Correct:

```jsx
function reducer(state, action) {
  switch (action.type) {
    case "increment":
      return {
        ...state,
        count: state.count + 1
      };

    default:
      return state;
  }
}
```

For arrays, create new arrays instead of modifying existing ones.

```jsx
function reducer(state, action) {
  switch (action.type) {
    case "add":
      return [...state, action.payload];

    case "remove":
      return state.filter(
        item => item.id !== action.payload
      );

    default:
      return state;
  }
}
```

Common immutable operations:

| Operation | Recommended approach |
| --- | --- |
| Add an object | Spread syntax or `concat()` |
| Remove an item | `filter()` |
| Update an item | `map()` |
| Update an object | Object spread |
| Update nested state | Copy each modified level |

# 🗁 Managing Object State

`useReducer` becomes especially useful when state contains multiple related properties.

Consider a user profile:

```jsx
const initialState = {
  name: "",
  email: "",
  age: 0,
  isActive: false
};
```

The reducer can manage all profile updates:

```jsx
function profileReducer(state, action) {
  switch (action.type) {
    case "updateName":
      return {
        ...state,
        name: action.payload
      };

    case "updateEmail":
      return {
        ...state,
        email: action.payload
      };

    case "updateAge":
      return {
        ...state,
        age: action.payload
      };

    case "toggleStatus":
      return {
        ...state,
        isActive: !state.isActive
      };

    case "reset":
      return initialState;

    default:
      return state;
  }
}
```

Using the reducer:

```jsx
function Profile() {
  const [profile, dispatch] = useReducer(
    profileReducer,
    initialState
  );

  return (
    <div>
      <h2>{profile.name || "Unknown User"}</h2>

      <p>Email: {profile.email}</p>

      <p>Age: {profile.age}</p>

      <p>
        Status: {profile.isActive ? "Active" : "Inactive"}
      </p>

      <button
        onClick={() =>
          dispatch({
            type: "updateName",
            payload: "Muhammad"
          })
        }
      >
        Update Name
      </button>

      <button
        onClick={() =>
          dispatch({
            type: "toggleStatus"
          })
        }
      >
        Toggle Status
      </button>
    </div>
  );
}
```

All related profile transitions are centralized in one reducer.

# 🗁 Lazy Initialization

Sometimes calculating the initial state is expensive.

By default, the second argument is used as the initial state:

```jsx
const [state, dispatch] = useReducer(
  reducer,
  initialState
);
```

When the initial state requires an expensive calculation, use the optional third argument.

```jsx
const [state, dispatch] = useReducer(
  reducer,
  initialArg,
  init
);
```

React calls `init(initialArg)` to calculate the initial state.

Example:

```jsx
function createInitialState(initialCount) {
  return {
    count: initialCount,
    history: [],
    isActive: true
  };
}

function reducer(state, action) {
  switch (action.type) {
    case "increment":
      return {
        ...state,
        count: state.count + 1
      };

    default:
      return state;
  }
}

function Counter({ initialCount }) {
  const [state, dispatch] = useReducer(
    reducer,
    initialCount,
    createInitialState
  );

  return (
    <div>
      <h2>{state.count}</h2>

      <button
        onClick={() => dispatch({ type: "increment" })}
      >
        Increment
      </button>
    </div>
  );
}
```

The initializer runs to create the initial state rather than recalculating it on every render.

This is useful when:

* Initial state requires expensive computation.
* Initial data must be transformed.
* State must be derived from an initial argument.
* You want to keep initialization logic separate from the component.

Do not confuse lazy initialization with updating state when props change. The initializer is used for initial state creation, not automatically whenever `initialCount` changes.

# 🗁 Form State with useReducer

Forms often contain multiple related state values:

* Input values.
* Validation errors.
* Submission status.
* Success messages.
* Server errors.

A reducer can manage these transitions together.

```jsx
const initialState = {
  values: {
    username: "",
    email: ""
  },
  errors: {},
  isSubmitting: false,
  isSubmitted: false
};

function formReducer(state, action) {
  switch (action.type) {
    case "fieldChanged":
      return {
        ...state,
        values: {
          ...state.values,
          [action.field]: action.value
        },
        errors: {
          ...state.errors,
          [action.field]: ""
        }
      };

    case "validationFailed":
      return {
        ...state,
        errors: action.payload
      };

    case "submissionStarted":
      return {
        ...state,
        isSubmitting: true,
        errors: {}
      };

    case "submissionSucceeded":
      return {
        ...state,
        isSubmitting: false,
        isSubmitted: true
      };

    case "submissionFailed":
      return {
        ...state,
        isSubmitting: false,
        errors: {
          ...state.errors,
          server: action.payload
        }
      };

    default:
      return state;
  }
}
```

A component can dispatch actions as the user interacts with the form:

```jsx
import { useReducer } from "react";

function RegistrationForm() {
  const [state, dispatch] = useReducer(
    formReducer,
    initialState
  );

  function handleChange(event) {
    const { name, value } = event.target;

    dispatch({
      type: "fieldChanged",
      field: name,
      value
    });
  }

  function handleSubmit(event) {
    event.preventDefault();

    dispatch({
      type: "submissionStarted"
    });

    // Perform validation and submission here.
  }

  return (
    <form onSubmit={handleSubmit}>
      <input
        name="username"
        value={state.values.username}
        onChange={handleChange}
        placeholder="Username"
      />

      <input
        name="email"
        type="email"
        value={state.values.email}
        onChange={handleChange}
        placeholder="Email"
      />

      {state.errors.server && (
        <p>{state.errors.server}</p>
      )}

      <button
        type="submit"
        disabled={state.isSubmitting}
      >
        {state.isSubmitting ? "Submitting..." : "Submit"}
      </button>

      {state.isSubmitted && (
        <p>Registration successful!</p>
      )}
    </form>
  );
}
```

This example demonstrates reducer-based form state. A production form should also implement field validation, submission handling, and appropriate error feedback.

# 🗁 Todo Application with useReducer

A Todo application demonstrates how reducers manage array state and multiple operations.

Initial state:

```jsx
const initialTodos = [
  {
    id: 1,
    title: "Learn React",
    completed: false
  },
  {
    id: 2,
    title: "Learn useReducer",
    completed: false
  }
];
```

Reducer:

```jsx
function todoReducer(state, action) {
  switch (action.type) {
    case "add":
      return [
        ...state,
        {
          id: action.payload.id,
          title: action.payload.title,
          completed: false
        }
      ];

    case "toggle":
      return state.map(todo =>
        todo.id === action.payload
          ? {
              ...todo,
              completed: !todo.completed
            }
          : todo
      );

    case "remove":
      return state.filter(
        todo => todo.id !== action.payload
      );

    case "clearCompleted":
      return state.filter(
        todo => !todo.completed
      );

    default:
      return state;
  }
}
```

Component:

```jsx
import { useReducer, useState } from "react";

function TodoApp() {
  const [todos, dispatch] = useReducer(
    todoReducer,
    initialTodos
  );

  const [title, setTitle] = useState("");

  function handleAdd() {
    const trimmedTitle = title.trim();

    if (!trimmedTitle) return;

    dispatch({
      type: "add",
      payload: {
        id: crypto.randomUUID(),
        title: trimmedTitle
      }
    });

    setTitle("");
  }

  return (
    <div>
      <h2>Todo List</h2>

      <input
        value={title}
        onChange={event => setTitle(event.target.value)}
        placeholder="Enter a task"
      />

      <button onClick={handleAdd}>
        Add Todo
      </button>

      <ul>
        {todos.map(todo => (
          <li key={todo.id}>
            <label>
              <input
                type="checkbox"
                checked={todo.completed}
                onChange={() =>
                  dispatch({
                    type: "toggle",
                    payload: todo.id
                  })
                }
              />

              {todo.title}
            </label>

            <button
              onClick={() =>
                dispatch({
                  type: "remove",
                  payload: todo.id
                })
              }
            >
              Remove
            </button>
          </li>
        ))}
      </ul>

      <button
        onClick={() =>
          dispatch({ type: "clearCompleted" })
        }
      >
        Clear Completed
      </button>
    </div>
  );
}
```

Notice that the input text uses `useState`, while the collection of todos uses `useReducer`.

This is a good example of combining Hooks based on the complexity and responsibilities of different pieces of state.

The ID is generated in the event handler rather than inside the reducer, keeping the reducer pure.

# 🗁 Handling Unknown Actions

A reducer should have a deliberate strategy for handling unknown action types.

A common default is to return the existing state:

```jsx
function reducer(state, action) {
  switch (action.type) {
    case "increment":
      return state + 1;

    default:
      return state;
  }
}
```

This is useful when the reducer is designed to be extensible or may receive actions from multiple sources.

For stricter internal reducers, you may choose to throw an error during development:

```jsx
function reducer(state, action) {
  switch (action.type) {
    case "increment":
      return state + 1;

    case "decrement":
      return state - 1;

    default:
      throw new Error(
        `Unknown action: ${action.type}`
      );
  }
}
```

Choose the strategy that matches the reducer's contract. Do not silently ignore invalid actions when doing so would conceal a programming error.

In TypeScript, discriminated unions can make action handling more reliable by allowing the compiler to check action types and payloads.

# 🗁 Organizing Reducer Logic

As an application grows, a reducer can become difficult to maintain if every transition is placed inside one large switch statement.

You can extract related operations into helper functions.

```jsx
function addTodo(state, todo) {
  return [...state, todo];
}

function removeTodo(state, id) {
  return state.filter(todo => todo.id !== id);
}

function toggleTodo(state, id) {
  return state.map(todo =>
    todo.id === id
      ? { ...todo, completed: !todo.completed }
      : todo
  );
}

function todoReducer(state, action) {
  switch (action.type) {
    case "add":
      return addTodo(state, action.payload);

    case "remove":
      return removeTodo(state, action.payload);

    case "toggle":
      return toggleTodo(state, action.payload);

    default:
      return state;
  }
}
```

Helper functions can improve readability and make individual transitions easier to test.

For more complex applications, separate reducers can manage independent state domains. Avoid splitting reducers unnecessarily when their transitions are tightly related.

# 🗁 useReducer with Context

`useReducer` can be combined with Context when multiple components need access to the same state and dispatch function.

A common architecture is:

```text
App
 |
 +-- StateProvider
      |
      +-- useReducer
      |
      +-- Context.Provider
           |
           +-- Header
           +-- Sidebar
           +-- Dashboard
           +-- Settings
```

Example:

```jsx
import {
  createContext,
  useContext,
  useReducer
} from "react";

const AppStateContext = createContext(null);

const AppDispatchContext = createContext(null);

function appReducer(state, action) {
  switch (action.type) {
    case "setTheme":
      return {
        ...state,
        theme: action.payload
      };

    default:
      return state;
  }
}

function AppProvider({ children }) {
  const [state, dispatch] = useReducer(
    appReducer,
    { theme: "light" }
  );

  return (
    <AppStateContext.Provider value={state}>
      <AppDispatchContext.Provider value={dispatch}>
        {children}
      </AppDispatchContext.Provider>
    </AppStateContext.Provider>
  );
}

function useAppState() {
  const context = useContext(AppStateContext);

  if (context === null) {
    throw new Error(
      "useAppState must be used inside AppProvider"
    );
  }

  return context;
}

function useAppDispatch() {
  const context = useContext(AppDispatchContext);

  if (context === null) {
    throw new Error(
      "useAppDispatch must be used inside AppProvider"
    );
  }

  return context;
}
```

A component can consume the state and dispatch actions:

```jsx
function ThemeButton() {
  const { theme } = useAppState();
  const dispatch = useAppDispatch();

  return (
    <button
      onClick={() =>
        dispatch({
          type: "setTheme",
          payload: theme === "light" ? "dark" : "light"
        })
      }
    >
      Current theme: {theme}
    </button>
  );
}
```

Separating state and dispatch contexts can prevent components that only consume dispatch from re-rendering due to changes in the state context value.

However, components consuming the state context still re-render when its value changes. For more advanced state distribution requirements, consider selectors or a dedicated state management library.

# 🗁 useReducer vs useState

Both Hooks manage local component state, but they serve different needs.

| Feature | useState | useReducer |
| --- | --- | --- |
| State updates | Setter function | Dispatch actions |
| Update logic | Usually inside event handlers | Centralized in reducer |
| Simple values | Excellent | Often unnecessary |
| Complex transitions | Can become difficult to manage | Well suited |
| Multiple related values | Separate setters or objects | Centralized transitions |
| Testing logic | Usually test component behavior | Reducer can be tested independently |
| State structure | Any value | Any value |
| Update model | Direct next value or updater | Action-driven transition |

Use `useState` when:

* State is simple.
* Updates are straightforward.
* A component has a few independent values.
* Centralized transition logic is unnecessary.

Use `useReducer` when:

* State has multiple related properties.
* Several actions update the same state.
* Transitions have conditional or complex logic.
* You want to separate state transition logic from rendering.
* You want to test state transitions independently.

Neither Hook is universally better. Choose based on the complexity of the state and its update logic.

# 🗁 Testing Reducers

One major advantage of reducers is that they are pure functions.

You can test them independently without rendering a React component.

Example reducer:

```jsx
export function counterReducer(state, action) {
  switch (action.type) {
    case "increment":
      return state + 1;

    case "decrement":
      return state - 1;

    case "reset":
      return 0;

    default:
      return state;
  }
}
```

Example tests using Vitest:

```jsx
import { describe, it, expect } from "vitest";
import { counterReducer } from "./counterReducer";

describe("counterReducer", () => {
  it("increments the count", () => {
    expect(
      counterReducer(0, { type: "increment" })
    ).toBe(1);
  });

  it("decrements the count", () => {
    expect(
      counterReducer(5, { type: "decrement" })
    ).toBe(4);
  });

  it("resets the count", () => {
    expect(
      counterReducer(10, { type: "reset" })
    ).toBe(0);
  });

  it("preserves state for unknown actions", () => {
    expect(
      counterReducer(5, { type: "unknown" })
    ).toBe(5);
  });
});
```

Reducer tests help verify:

* Correct action handling.
* Correct state transitions.
* Immutable updates.
* Edge cases.
* Expected behavior for unknown actions.

# 🗁 Common useReducer Mistakes

**Mutating state**

Incorrect:

```jsx
state.items.push(action.payload);

return state;
```

Correct:

```jsx
return [...state.items, action.payload];
```

**Forgetting to return the next state**

Incorrect:

```jsx
case "increment":
  state.count + 1;
```

Correct:

```jsx
case "increment":
  return {
    ...state,
    count: state.count + 1
  };
```

**Performing side effects inside reducers**

Incorrect:

```jsx
case "load":
  fetch("/api/data");
  return state;
```

Keep asynchronous work outside the reducer.

**Using inconsistent action structures**

Avoid mixing unrelated conventions:

```jsx
dispatch({ type: "add", item });
dispatch({ type: "remove", id });
dispatch({ action: "update", data });
```

Prefer a consistent structure:

```jsx
dispatch({
  type: "add",
  payload: item
});
```

**Using useReducer for unnecessarily simple state**

A single Boolean does not normally require a reducer.

```jsx
const [isOpen, setIsOpen] = useState(false);
```

This is clearer than introducing a reducer for one straightforward transition.

**Expecting dispatch to update state immediately**

The current render retains its existing state snapshot. Use the next render to access the updated state.

**Putting generated values inside reducers**

Do not generate random IDs, timestamps, or other non-deterministic values inside a reducer. Generate them before dispatching the action.

# 🗁 Best Practices

* Keep reducers pure and predictable.
* Never mutate existing state.
* Use descriptive action types.
* Keep action payload structures consistent.
* Keep reducer logic focused on state transitions.
* Extract complicated transitions into helper functions.
* Use lazy initialization for expensive initial state calculations.
* Keep simple independent state in `useState` when appropriate.
* Test reducers independently.
* Avoid putting network requests and other side effects inside reducers.
* Choose an explicit strategy for unknown actions.
* Use Context when shared access is required, not merely because a reducer exists.

# 🗁 Practical Exercises

**Counter with configurable steps**

Build a counter that supports:

* Increment.
* Decrement.
* Reset.
* Increment by a custom amount.
* Decrement by a custom amount.

Use action payloads to pass the step value.

**Shopping Cart**

Create a shopping cart reducer with:

* Add product.
* Remove product.
* Increase quantity.
* Decrease quantity.
* Clear cart.
* Calculate total price.

Keep the reducer immutable.

**Todo Management**

Extend the Todo example with:

* Edit todo.
* Toggle all todos.
* Clear completed todos.
* Mark all todos as incomplete.
* Filter todos by completion status.

**Form Management**

Create a registration form reducer that handles:

* Field changes.
* Field validation.
* Validation errors.
* Submission start.
* Submission success.
* Submission failure.
* Form reset.

**User Authentication State**

Create a reducer that manages:

* Login success.
* Logout.
* User profile updates.
* Authentication loading state.
* Authentication errors.

Keep actual authentication requests outside the reducer.

# 🗁 Key Takeaways

* `useReducer` manages component state through a reducer function.
* A reducer receives the current state and an action.
* The reducer returns the next state.
* `dispatch` sends actions to the reducer.
* Reducers must be pure functions.
* State updates must be immutable.
* The optional third argument supports lazy initialization.
* `useReducer` is useful for complex and related state transitions.
* Reducers can be combined with Context for shared state.
* Pure reducers can be tested independently.
* `useState` remains preferable for simple state.

**Core principle:** `useReducer` separates the description of an action from the logic that determines how state changes.

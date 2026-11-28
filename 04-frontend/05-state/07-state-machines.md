# State Machines

State machines are a way to model application behavior using a finite set of states and explicitly defined transitions between them.

They help developers manage complex UI behavior by making it clear:

* Which states an application can enter.
* Which events cause state changes.
* Which transitions are allowed.
* Which actions should execute during transitions.
* Which conditions must be satisfied before moving to another state.

State machines are especially useful when an application has multiple related states, asynchronous operations, conditional workflows, or complex user interactions.

# 🗁 What Is a State Machine?

A state machine is a mathematical model that describes how a system moves between states in response to events.

Consider a login form.

It might have these states:

* Idle
* Submitting
* Success
* Error

The application transitions between these states based on events.

```text
             +----------------+
             |      IDLE      |
             +----------------+
                |          |
        SUBMIT  |          | SUBMIT_INVALID
                |          |
                v          v
        +-------------+  +-------------+
        |  SUBMITTING |  |    ERROR    |
        +-------------+  +-------------+
           |       |
     SUCCESS       FAILURE
           |       |
           v       v
      +---------+ +---------+
      | SUCCESS | |  ERROR  |
      +---------+ +---------+
           |           |
         RESET       RETRY
           |           |
           +-----+-----+
                 |
                 v
                IDLE
```

The machine describes the allowed behavior instead of relying on unrelated Boolean variables.

# 🗁 Core Concepts

A state machine consists of several important concepts.

| Concept | Description |
| --- | --- |
| State | A condition or mode the system is currently in |
| Event | An occurrence that can trigger a transition |
| Transition | Movement from one state to another |
| Initial state | The state where the machine begins |
| Final state | A state where a workflow is complete |
| Guard | A condition that must be satisfied for a transition |
| Action | A side effect or operation associated with a transition |
| Context | Data maintained by the state machine |

Example:

```text
State: idle
Event: SUBMIT
Transition: idle -> submitting
Action: Send login request
```

The event causes the transition, and the action performs the associated operation.

# 🗁 Finite State Machines

A finite state machine (FSM) is a state machine with a finite number of possible states.

For example, a traffic light has three primary states:

```text
       +-------+
       |  RED  |
       +-------+
           |
           v
       +--------+
       | GREEN  |
       +--------+
           |
           v
       +--------+
       | YELLOW |
       +--------+
           |
           v
          RED
```

The system cycles through a predefined set of states.

Finite state machines are useful for:

* Authentication workflows.
* Modal interactions.
* Navigation menus.
* Multi-step forms.
* Payment processing.
* Media players.
* Loading and error handling.

# 🗁 State vs Event

State represents what the system currently is.

Event represents something that happens.

Example:

```text
Current state: closed
Event: OPEN
Next state: open
```

Another example:

```text
Current state: playing
Event: PAUSE
Next state: paused
```

A common mistake is treating events as states.

For example, `SUBMIT` is an event, not usually a persistent application state.

`SUBMITTING` is a state because the application can remain in that condition while processing a request.

# 🗁 State Transitions

A transition defines how the system moves from one state to another.

Example:

```text
idle --SUBMIT--> submitting
submitting --SUCCESS--> success
submitting --FAILURE--> error
error --RETRY--> submitting
success --RESET--> idle
```

A transition can be described using:

* Current state.
* Triggering event.
* Optional guard condition.
* Next state.
* Optional action.

Not every event needs to produce a transition.

An event that is not valid in the current state can be ignored or handled explicitly.

For example, submitting a form while it is already submitting should not start another request.

# 🗁 State Machines vs Boolean State

Consider a login component implemented with Boolean variables.

```tsx
import { useState } from "react";

function LoginForm() {
  const [isLoading, setIsLoading] = useState(false);
  const [isSuccess, setIsSuccess] = useState(false);
  const [hasError, setHasError] = useState(false);

  // ...
}
```

This approach permits contradictory combinations.

For example:

```tsx
const state = {
  isLoading: true,
  isSuccess: true,
  hasError: true,
};
```

All three properties can accidentally become true simultaneously.

A single status variable makes the possible states mutually exclusive.

```tsx
type Status =
  | "idle"
  | "submitting"
  | "success"
  | "error";

const [status, setStatus] = useState<Status>("idle");
```

Now the application can only have one status at a time.

This is a simple form of state-machine modeling.

# 🗁 Implementing a State Machine with useReducer

React's `useReducer` is useful for implementing state machines.

It centralizes state transitions in a reducer function.

Example:

```tsx
import { useReducer } from "react";

type State =
  | { status: "idle" }
  | { status: "submitting" }
  | { status: "success" }
  | { status: "error"; message: string };

type Event =
  | { type: "SUBMIT" }
  | { type: "SUCCESS" }
  | { type: "FAILURE"; message: string }
  | { type: "RESET" };

const initialState: State = {
  status: "idle",
};

function reducer(
  state: State,
  event: Event
): State {
  switch (state.status) {
    case "idle":
      if (event.type === "SUBMIT") {
        return { status: "submitting" };
      }

      return state;

    case "submitting":
      if (event.type === "SUCCESS") {
        return { status: "success" };
      }

      if (event.type === "FAILURE") {
        return {
          status: "error",
          message: event.message,
        };
      }

      return state;

    case "success":
    case "error":
      if (event.type === "RESET") {
        return initialState;
      }

      if (
        state.status === "error" &&
        event.type === "SUBMIT"
      ) {
        return { status: "submitting" };
      }

      return state;

    default:
      return state;
  }
}
```

The reducer defines which events are valid for each state.

Example component:

```tsx
function LoginForm() {
  const [state, dispatch] = useReducer(
    reducer,
    initialState
  );

  async function handleSubmit() {
    dispatch({ type: "SUBMIT" });

    try {
      const response = await fetch("/api/login", {
        method: "POST",
      });

      if (!response.ok) {
        throw new Error("Login failed");
      }

      dispatch({ type: "SUCCESS" });
    } catch (error) {
      dispatch({
        type: "FAILURE",
        message:
          error instanceof Error
            ? error.message
            : "Unexpected error",
      });
    }
  }

  return (
    <div>
      {state.status === "idle" && (
        <button onClick={handleSubmit}>
          Login
        </button>
      )}

      {state.status === "submitting" && (
        <p>Signing in...</p>
      )}

      {state.status === "success" && (
        <p>Login successful.</p>
      )}

      {state.status === "error" && (
        <>
          <p role="alert">{state.message}</p>

          <button
            onClick={handleSubmit}
          >
            Retry
          </button>
        </>
      )}
    </div>
  );
}
```

This example demonstrates the core idea. In production, request cancellation, credentials, response parsing, and retry behavior should also be handled appropriately.

# 🗁 Discriminated Union State

TypeScript discriminated unions are particularly useful for state machines.

Instead of defining every state property as optional, define a separate shape for each state.

Example:

```tsx
type RequestState<T> =
  | {
      status: "idle";
    }
  | {
      status: "loading";
    }
  | {
      status: "success";
      data: T;
    }
  | {
      status: "error";
      error: string;
    };
```

Usage:

```tsx
const state: RequestState<string[]> = {
  status: "success",
  data: ["React", "TypeScript"],
};
```

TypeScript understands which properties are available for each state.

```tsx
if (state.status === "success") {
  console.log(state.data);
}

if (state.status === "error") {
  console.log(state.error);
}
```

This prevents invalid combinations such as a successful state without data.

# 🗁 Guards and Conditional Transitions

A guard is a Boolean condition that determines whether a transition is allowed.

Consider a checkout process.

A user should only proceed to payment if the cart contains items.

```tsx
type Cart = {
  items: string[];
};

function canProceedToPayment(cart: Cart): boolean {
  return cart.items.length > 0;
}
```

The transition can be modeled as:

```text
Current state: cart
Event: CONTINUE

Guard:
  cart.items.length > 0

If true:
  cart -> payment

If false:
  remain in cart
```

A guard prevents invalid transitions.

Other examples include:

* User must be authenticated before accessing a protected route.
* Form must be valid before submission.
* Payment details must be complete before payment.
* A file must meet size requirements before upload.
* A user must have permission before performing an operation.

# 🗁 Context and Extended State

A basic finite state machine tracks states and transitions.

Real applications also need to store data.

This additional information is commonly called context or extended state.

Example:

```tsx
type CheckoutContext = {
  cartTotal: number;
  paymentMethod: string | null;
  error: string | null;
};

type CheckoutState = {
  status:
    | "cart"
    | "payment"
    | "processing"
    | "success"
    | "error";

  context: CheckoutContext;
};
```

The state describes the current workflow stage.

The context stores the information associated with that workflow.

This distinction is important:

* State: What is happening?
* Context: What information does the workflow need?

# 🗁 Hierarchical State Machines

A hierarchical state machine allows states to contain nested substates.

For example, an authentication workflow may have an authenticated state with multiple nested states.

```text
Authentication
      |
      +-- Unauthenticated
      |
      +-- Authenticated
              |
              +-- Active
              |
              +-- Session Expired
              |
              +-- Locked
```

This avoids repeating common transitions across related states.

Hierarchical state machines are useful when workflows become too complex for a flat collection of states.

# 🗁 Parallel States

Parallel states allow multiple independent state regions to operate simultaneously.

For example, a video player may track:

```text
Video Player
      |
      +-- Playback
      |      |
      |      +-- Playing
      |      +-- Paused
      |
      +-- Network
      |      |
      |      +-- Connected
      |      +-- Disconnected
      |
      +-- Captions
             |
             +-- Enabled
             +-- Disabled
```

The playback state and network state can change independently.

A player might be paused while the network is disconnected.

Parallel states help represent independent concerns without creating every possible combined state manually.

# 🗁 Statecharts

Statecharts extend traditional finite state machines with additional modeling capabilities.

Common features include:

* Hierarchical states.
* Parallel states.
* Guard conditions.
* Entry and exit actions.
* Delayed transitions.
* History states.
* Event-driven transitions.

Statecharts are useful for complex interactive applications.

They provide a structured way to model behavior that would otherwise require many unrelated conditions and Boolean variables.

# 🗁 Entry and Exit Actions

State machines can execute actions when entering or leaving a state.

**Entry action:** Runs when a state becomes active.

**Exit action:** Runs when a state is left.

Example:

```text
State: submitting

Entry action:
  Start API request

Exit action:
  Stop loading indicator
```

Other examples:

| State | Entry action |
| --- | --- |
| Modal open | Move focus into modal |
| Uploading | Start upload progress tracking |
| Authenticated | Load user information |
| Playing | Start playback |
| Disconnected | Display connection notification |

Entry and exit actions help organize behavior around state transitions.

# 🗁 Delayed Transitions

Some state machines transition automatically after a period of time.

Example:

```text
Notification visible
        |
        | After 5 seconds
        v
Notification hidden
```

Delayed transitions are useful for:

* Toast notifications.
* Temporary success messages.
* Timed workflows.
* Automatic logout.
* Retry delays.

The timing mechanism should be managed carefully so that leaving a state cancels any pending delayed transition.

# 🗁 State Machines with Asynchronous Operations

Many frontend workflows depend on asynchronous operations.

Examples include:

* Fetching API data.
* Authenticating users.
* Uploading files.
* Processing payments.
* Saving documents.

A request state machine commonly follows this structure:

```text
       IDLE
         |
         | FETCH
         v
      LOADING
         |
      +--+--+
      |     |
   SUCCESS ERROR
      |     |
      v     v
   COMPLETE FAILED
```

A simpler implementation can use `idle`, `loading`, `success`, and `error` as mutually exclusive states.

When implementing asynchronous transitions, consider:

* Request cancellation.
* Duplicate events.
* Stale responses.
* Network failures.
* Retry behavior.
* Component unmounting.
* State changes after a request completes.

A state machine describes the workflow, but it does not automatically solve these asynchronous concerns.

# 🗁 State Machines with XState

XState is a library for creating and running state machines and statecharts.

It supports:

* Finite state machines.
* Hierarchical states.
* Parallel states.
* Guards.
* Actions.
* Actors.
* Asynchronous workflows.
* State visualization and inspection.

Install:

```bash
npm install xstate @xstate/react
```

Create a machine:

```tsx
import { createMachine } from "xstate";

const loginMachine = createMachine({
  id: "login",

  initial: "idle",

  states: {
    idle: {
      on: {
        SUBMIT: "submitting",
      },
    },

    submitting: {
      on: {
        SUCCESS: "success",
        FAILURE: "error",
      },
    },

    success: {
      type: "final",
    },

    error: {
      on: {
        RETRY: "submitting",
      },
    },
  },
});
```

The machine defines the available states and transitions.

Use it in a React component:

```tsx
import { useMachine } from "@xstate/react";

function LoginStatus() {
  const [snapshot, send] = useMachine(loginMachine);

  return (
    <div>
      {snapshot.matches("idle") && (
        <button onClick={() => send({ type: "SUBMIT" })}>
          Login
        </button>
      )}

      {snapshot.matches("submitting") && (
        <p>Submitting...</p>
      )}

      {snapshot.matches("success") && (
        <p>Login successful.</p>
      )}

      {snapshot.matches("error") && (
        <button onClick={() => send({ type: "RETRY" })}>
          Retry
        </button>
      )}
    </div>
  );
}
```

This example demonstrates state transitions. A real login machine would also define the asynchronous authentication operation and handle its result.

# 🗁 Guards in XState

XState supports guarded transitions.

Example:

```tsx
import { createMachine } from "xstate";

const checkoutMachine = createMachine({
  id: "checkout",

  initial: "cart",

  context: {
    itemCount: 0,
  },

  states: {
    cart: {
      on: {
        CONTINUE: {
          guard: ({ context }) =>
            context.itemCount > 0,

          target: "payment",
        },
      },
    },

    payment: {},

  },
});
```

The transition to payment is allowed only when the cart contains at least one item.

Guards should remain predictable and free from side effects.

# 🗁 State Machines vs useReducer vs XState

These tools solve related but different problems.

| Feature | useState | useReducer | XState |
| --- | --- | --- | --- |
| Basic state management | Yes | Yes | Yes |
| Centralized transitions | No | Yes | Yes |
| Explicit event model | Optional | Common | Built-in |
| Guard conditions | Manual | Manual | Built-in |
| Hierarchical states | Manual | Manual | Supported |
| Parallel states | Manual | Manual | Supported |
| Complex workflows | Limited | Possible | Strong support |
| Learning complexity | Low | Moderate | Higher |

Choose based on the complexity of the workflow.

**Use `useState` when:**

* State is simple.
* There are few transitions.
* Independent values are easy to manage.

**Use `useReducer` when:**

* State properties change together.
* Transitions should be centralized.
* Several related events update the same state.

**Use XState when:**

* The workflow has many states.
* Transitions have complex conditions.
* Nested or parallel states are needed.
* The workflow benefits from visualization.
* The state model should be reusable outside React.

A state machine does not automatically make every component better. For a simple toggle or input, ordinary React state is usually sufficient.

# 🗁 State Machine Design Best Practices

* Define all meaningful states explicitly.
* Identify the events that cause transitions.
* Make invalid transitions impossible or explicitly handled.
* Keep state names descriptive.
* Separate workflow state from contextual data.
* Use guards for conditional transitions.
* Keep transition logic predictable.
* Keep side effects separate from pure transition logic where practical.
* Handle asynchronous operations deliberately.
* Avoid duplicating information that can be derived.
* Use hierarchical states when flat models become difficult to understand.
* Document important transitions.
* Test both valid and invalid transitions.
* Choose the simplest tool that handles the workflow cleanly.

# 🗁 Common Mistakes

| Mistake | Problem | Better approach |
| --- | --- | --- |
| Using many unrelated Boolean variables | Contradictory states become possible | Use a single status or explicit state model |
| Treating events as states | Confusing workflow behavior | Separate events from persistent states |
| Allowing every event in every state | Invalid transitions | Define allowed transitions |
| Mixing context and status | Difficult state management | Separate workflow state and data |
| Putting side effects inside reducer logic | Unpredictable behavior | Keep reducers pure |
| Ignoring asynchronous failures | Incomplete workflows | Model success and error transitions |
| Creating too many states | Unnecessary complexity | Model meaningful states only |
| Using a state machine for trivial state | Unnecessary abstraction | Prefer `useState` for simple behavior |
| Forgetting cleanup | Stale asynchronous work | Cancel or clean up pending operations |

# 🗁 Testing State Machines

State machines are easier to test because their transitions can be tested independently of the UI.

For a login workflow, test cases might include:

| Initial state | Event | Expected state |
| --- | --- | --- |
| idle | SUBMIT | submitting |
| submitting | SUCCESS | success |
| submitting | FAILURE | error |
| error | RETRY | submitting |
| success | RESET | idle |
| idle | SUCCESS | idle |

Example reducer test:

```tsx
import { describe, expect, it } from "vitest";

describe("login reducer", () => {
  it("moves from idle to submitting", () => {
    const nextState = reducer(
      initialState,
      { type: "SUBMIT" }
    );

    expect(nextState).toEqual({
      status: "submitting",
    });
  });

  it("moves from submitting to success", () => {
    const nextState = reducer(
      { status: "submitting" },
      { type: "SUCCESS" }
    );

    expect(nextState).toEqual({
      status: "success",
    });
  });

  it("moves from submitting to error", () => {
    const nextState = reducer(
      { status: "submitting" },
      {
        type: "FAILURE",
        message: "Login failed",
      }
    );

    expect(nextState).toEqual({
      status: "error",
      message: "Login failed",
    });
  });
});
```

Testing transitions independently makes it easier to identify missing or incorrect behavior.

Also test the integration between the machine, asynchronous operations, and rendered UI.

# 🗁 Practical Exercise: Login State Machine

Build a login interface using `useReducer`.

Requirements:

* Define idle, submitting, success, and error states.
* Define submit, success, failure, and reset events.
* Prevent invalid transitions.
* Display loading feedback.
* Display error messages.
* Support retry.
* Test every valid transition.

# 🗁 Practical Exercise: File Upload State Machine

Create a file-upload workflow.

Possible states:

```text
idle
  |
  v
selected
  |
  v
uploading
  |
  +------+
  |      |
  v      v
success  error
           |
           v
         retry
```

Requirements:

* Select a file.
* Validate file type and size.
* Track upload progress.
* Support cancellation.
* Display success and failure feedback.
* Allow retry after failure.
* Prevent invalid transitions.

# 🗁 Practical Exercise: E-Commerce Checkout

Design a checkout state machine.

Requirements:

* Cart.
* Shipping information.
* Payment information.
* Order review.
* Processing.
* Success.
* Failure.

Add guards for:

* Empty carts.
* Missing shipping information.
* Invalid payment information.
* Incomplete order details.

Draw the state diagram before implementing it.

# 🗁 Key Takeaways

* A state machine models an application as states and transitions.
* Events trigger transitions between states.
* Guards determine whether transitions are allowed.
* Actions perform operations associated with transitions.
* Context stores data used by the workflow.
* Finite state machines have a finite set of states.
* Statecharts support hierarchical and parallel states.
* Discriminated unions provide strong TypeScript state modeling.
* React `useReducer` can implement simple state machines.
* XState provides advanced state-machine and statechart capabilities.
* Explicit transitions reduce contradictory and invalid states.
* State-machine tests can verify workflow behavior independently of UI rendering.
* Use state machines when workflow complexity justifies the additional abstraction.

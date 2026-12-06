# React Native State Management

State management is the process of managing, updating, and sharing application data across components and screens.

React Native applications use state to maintain information such as:

* User authentication status.
* Form input values.
* Shopping cart items.
* User preferences.
* Selected themes.
* API response data.
* Notifications.
* Application settings.
* Navigation-related UI state.

As an application grows, managing state becomes more complex. Data may need to be shared between unrelated components, synchronized with remote APIs, persisted between application sessions, or updated in response to user interactions.

A well-designed state management architecture improves maintainability, performance, testability, and data consistency.

# 🗁 Understanding State

State represents information that can change over time and influence the user interface or application behavior.

For example, a counter application maintains a numeric state.

```tsx
import React, {
  useState
} from 'react';

import {
  View,
  Text,
  Pressable
} from 'react-native';

function Counter() {
  const [count, setCount] = useState(0);

  return (
    <View>
      <Text>
        Count: {count}
      </Text>

      <Pressable
        onPress={() => setCount(count + 1)}
      >
        <Text>
          Increase
        </Text>
      </Pressable>
    </View>
  );
}

export default Counter;
```

When `setCount()` updates the state, React schedules a re-render so the interface reflects the updated value.

# 🗁 Types of Application State

Application state can be categorized according to its ownership, lifetime, and purpose.

**Local component state**

State used by a single component.

Examples:

* Input field values.
* Modal visibility.
* Selected tab within a component.
* Expanded or collapsed sections.

**Shared application state**

State accessed by multiple components or screens.

Examples:

* Authenticated user information.
* Shopping cart.
* Application theme.
* Language preferences.

**Server state**

Data retrieved from or synchronized with a remote server.

Examples:

* Product catalogs.
* User profiles.
* Order history.
* Notifications.
* Search results.

**Form state**

Data associated with user input and validation.

Examples:

* Login credentials.
* Registration information.
* Checkout forms.
* Search filters.

**Persistent state**

Data that must survive application restarts.

Examples:

* User preferences.
* Authentication session information.
* Shopping cart contents.
* Previously selected settings.

**URL and navigation state**

State represented by navigation routes and parameters.

Examples:

* Selected product ID.
* Search query.
* Pagination parameters.
* Current application route.

# 🗁 State Management Architecture

A typical application may use several state management approaches simultaneously.

```mermaid
flowchart TD
    A["React Native Application"] --> B["Local Component State"]
    A --> C["Shared Application State"]
    A --> D["Server State"]
    A --> E["Persistent State"]
    A --> F["Navigation State"]
    B --> G["useState / useReducer"]
    C --> H["Context / Zustand / Redux"]
    D --> I["TanStack Query"]
    E --> J["AsyncStorage / Secure Storage"]
    F --> K["React Navigation / Expo Router"]
```

Different state categories have different requirements. Using one state management library for every type of data is not always necessary.

# 🗁 useState

`useState` is a React Hook for managing local component state.

**Basic syntax:**

```tsx
const [state, setState] = useState(initialValue);
```

Where:

* `state` represents the current value.
* `setState` updates the value.
* `initialValue` provides the initial state.

**Example:**

```tsx
import React, {
  useState
} from 'react';

import {
  View,
  Text,
  Pressable
} from 'react-native';

function Counter() {
  const [count, setCount] = useState(0);

  return (
    <View>
      <Text>
        Count: {count}
      </Text>

      <Pressable
        onPress={() => {
          setCount(previous => previous + 1);
        }}
      >
        <Text>
          Increase
        </Text>
      </Pressable>

      <Pressable
        onPress={() => {
          setCount(previous => previous - 1);
        }}
      >
        <Text>
          Decrease
        </Text>
      </Pressable>

      <Pressable
        onPress={() => setCount(0)}
      >
        <Text>
          Reset
        </Text>
      </Pressable>
    </View>
  );
}

export default Counter;
```

**Functional state updates**

When the next state depends on the previous state, use a functional updater.

```tsx
setCount(previous => previous + 1);
```

This avoids relying on a potentially outdated value captured by a callback.

# 🗁 Managing Object State

React state updates should be treated as immutable operations.

Do not directly modify an existing state object.

Incorrect:

```tsx
user.name = 'Muhammad';

setUser(user);
```

Correct:

```tsx
setUser(previous => ({
  ...previous,
  name: 'Muhammad'
}));
```

**Complete example:**

```tsx
import React, {
  useState
} from 'react';

import {
  View,
  Text,
  Pressable
} from 'react-native';

type User = {
  name: string;
  email: string;
  age: number;
};

function UserProfile() {
  const [user, setUser] = useState<User>({
    name: 'Alex',
    email: 'alex@example.com',
    age: 25
  });

  const updateName = () => {
    setUser(previous => ({
      ...previous,
      name: 'John'
    }));
  };

  return (
    <View>
      <Text>
        Name: {user.name}
      </Text>

      <Text>
        Email: {user.email}
      </Text>

      <Text>
        Age: {user.age}
      </Text>

      <Pressable onPress={updateName}>
        <Text>
          Update Name
        </Text>
      </Pressable>
    </View>
  );
}

export default UserProfile;
```

# 🗁 Managing Array State

Arrays should also be updated immutably.

**Adding an item:**

```tsx
setItems(previous => [
  ...previous,
  newItem
]);
```

**Removing an item:**

```tsx
setItems(previous =>
  previous.filter(item => item.id !== id)
);
```

**Updating an item:**

```tsx
setItems(previous =>
  previous.map(item =>
    item.id === id
      ? { ...item, completed: true }
      : item
  )
);
```

**Example:**

```tsx
import React, {
  useState
} from 'react';

import {
  View,
  Text,
  Pressable
} from 'react-native';

type Task = {
  id: number;
  title: string;
  completed: boolean;
};

function TaskList() {
  const [tasks, setTasks] = useState<Task[]>([
    {
      id: 1,
      title: 'Learn React Native',
      completed: false
    },
    {
      id: 2,
      title: 'Build an application',
      completed: false
    }
  ]);

  const completeTask = (id: number) => {
    setTasks(previous =>
      previous.map(task =>
        task.id === id
          ? { ...task, completed: true }
          : task
      )
    );
  };

  return (
    <View>
      {tasks.map(task => (
        <View key={task.id}>
          <Text>
            {task.title}
          </Text>

          <Text>
            {task.completed ? 'Completed' : 'Pending'}
          </Text>

          <Pressable
            onPress={() => completeTask(task.id)}
          >
            <Text>
              Complete
            </Text>
          </Pressable>
        </View>
      ))}
    </View>
  );
}

export default TaskList;
```

# 🗁 useReducer

`useReducer` is a React Hook for managing state through a reducer function.

It is particularly useful when:

* State contains multiple related properties.
* Updates involve complex conditions.
* Multiple actions modify the same state.
* State transitions need to be centralized.
* Reducer logic should be independently testable.

**Basic syntax:**

```tsx
const [state, dispatch] = useReducer(
  reducer,
  initialState
);
```

A reducer receives the current state and an action, then returns the next state.

**Example:**

```tsx
import React, {
  useReducer
} from 'react';

import {
  View,
  Text,
  Pressable
} from 'react-native';

type State = {
  count: number;
};

type Action =
  | { type: 'increment' }
  | { type: 'decrement' }
  | { type: 'reset' };

const initialState: State = {
  count: 0
};

function reducer(
  state: State,
  action: Action
): State {
  switch (action.type) {
    case 'increment':
      return {
        count: state.count + 1
      };

    case 'decrement':
      return {
        count: state.count - 1
      };

    case 'reset':
      return initialState;

    default:
      return state;
  }
}

function Counter() {
  const [state, dispatch] = useReducer(
    reducer,
    initialState
  );

  return (
    <View>
      <Text>
        Count: {state.count}
      </Text>

      <Pressable
        onPress={() => dispatch({
          type: 'increment'
        })}
      >
        <Text>
          Increase
        </Text>
      </Pressable>

      <Pressable
        onPress={() => dispatch({
          type: 'decrement'
        })}
      >
        <Text>
          Decrease
        </Text>
      </Pressable>

      <Pressable
        onPress={() => dispatch({
          type: 'reset'
        })}
      >
        <Text>
          Reset
        </Text>
      </Pressable>
    </View>
  );
}

export default Counter;
```

**Reducer execution flow:**

```mermaid
flowchart TD
    A["User Interaction"] --> B["dispatch(action)"]
    B --> C["Reducer Function"]
    C --> D["Current State + Action"]
    D --> E["Calculate Next State"]
    E --> F["React Updates Component"]
    F --> G["Updated Interface"]
```

# 🗁 useState vs useReducer

| Feature | useState | useReducer |
|---|---|---|
| Complexity | Simple state | Complex state |
| Update mechanism | Setter function | Dispatch action |
| Logic organization | Inside component or helpers | Centralized reducer |
| Multiple transitions | Can become difficult to organize | Explicit action handling |
| Testing | Test component behavior | Reducer can be tested independently |
| Typical use | Input, toggles, counters | Forms, workflows, complex state |

Use `useState` for simple state and `useReducer` when state transitions benefit from a centralized action-based design.

# 🗁 Prop Drilling

Prop drilling occurs when data is passed through multiple intermediate components to reach a deeply nested component.

**Example architecture:**

```mermaid
flowchart TD
    A["App"] -->|"user"| B["Dashboard"]
    B -->|"user"| C["Profile"]
    C -->|"user"| D["UserDetails"]
```

Example:

```tsx
function App() {
  const user = {
    name: 'Alex'
  };

  return <Dashboard user={user} />;
}

function Dashboard({ user }: any) {
  return <Profile user={user} />;
}

function Profile({ user }: any) {
  return <UserDetails user={user} />;
}

function UserDetails({ user }: any) {
  return <Text>{user.name}</Text>;
}
```

Prop drilling is not inherently wrong. Passing props explicitly can make dependencies easy to understand.

However, excessive prop drilling can make applications difficult to maintain.

Possible solutions include:

* Component composition.
* React Context.
* Zustand.
* Redux Toolkit.
* Other shared state management approaches.

# 🗁 React Context API

React Context provides a mechanism for sharing values across a component tree without manually passing props through every intermediate component.

It is useful for relatively stable application-wide information.

Common use cases:

* Authentication information.
* Theme configuration.
* Language preferences.
* Application settings.
* User preferences.

**Creating a context:**

```tsx
import React, {
  createContext,
  useContext
} from 'react';

type ThemeContextType = {
  theme: 'light' | 'dark';
};

const ThemeContext = createContext<
  ThemeContextType | undefined
>(undefined);

export function useTheme() {
  const context = useContext(ThemeContext);

  if (!context) {
    throw new Error(
      'useTheme must be used within ThemeProvider'
    );
  }

  return context;
}
```

**Creating a provider:**

```tsx
import React, {
  ReactNode
} from 'react';

type ThemeProviderProps = {
  children: ReactNode;
};

export function ThemeProvider({
  children
}: ThemeProviderProps) {
  const value = {
    theme: 'dark' as const
  };

  return (
    <ThemeContext.Provider value={value}>
      {children}
    </ThemeContext.Provider>
  );
}
```

**Consuming context:**

```tsx
import React from 'react';

import {
  View,
  Text
} from 'react-native';

import {
  useTheme
} from './ThemeContext';

function HomeScreen() {
  const {
    theme
  } = useTheme();

  return (
    <View>
      <Text>
        Current theme: {theme}
      </Text>
    </View>
  );
}

export default HomeScreen;
```

**Registering the provider:**

```tsx
import React from 'react';

import {
  ThemeProvider
} from './ThemeContext';

import HomeScreen from './HomeScreen';

function App() {
  return (
    <ThemeProvider>
      <HomeScreen />
    </ThemeProvider>
  );
}

export default App;
```

# 🗁 Context with Dynamic State

A Context provider can manage state and expose actions to its consumers.

**Example:**

```tsx
import React, {
  createContext,
  useContext,
  useState,
  ReactNode
} from 'react';

type AuthContextType = {
  user: string | null;
  login: (username: string) => void;
  logout: () => void;
};

const AuthContext = createContext<
  AuthContextType | undefined
>(undefined);

export function AuthProvider({
  children
}: {
  children: ReactNode;
}) {
  const [user, setUser] = useState<string | null>(null);

  const login = (username: string) => {
    setUser(username);
  };

  const logout = () => {
    setUser(null);
  };

  return (
    <AuthContext.Provider
      value={{
        user,
        login,
        logout
      }}
    >
      {children}
    </AuthContext.Provider>
  );
}

export function useAuth() {
  const context = useContext(AuthContext);

  if (!context) {
    throw new Error(
      'useAuth must be used within AuthProvider'
    );
  }

  return context;
}
```

**Using the authentication context:**

```tsx
import React from 'react';

import {
  View,
  Text,
  Pressable
} from 'react-native';

import {
  useAuth
} from './AuthContext';

function ProfileScreen() {
  const {
    user,
    login,
    logout
  } = useAuth();

  return (
    <View>
      <Text>
        {user ?? 'Guest'}
      </Text>

      {!user ? (
        <Pressable
          onPress={() => login('Alex')}
        >
          <Text>
            Login
          </Text>
        </Pressable>
      ) : (
        <Pressable onPress={logout}>
          <Text>
            Logout
          </Text>
        </Pressable>
      )}
    </View>
  );
}

export default ProfileScreen;
```

# 🗁 Context Performance Considerations

Context is convenient, but updating a context value can cause consuming components to re-render.

Consider the following practices:

* Keep unrelated state in separate contexts.
* Avoid placing frequently changing state into a large global context.
* Memoize provider values when appropriate.
* Use stable callbacks when provider functions are passed to consumers.
* Split large providers into smaller domain-specific providers.
* Use a dedicated state management library when application requirements become more complex.

Context is a dependency-sharing mechanism, not automatically a complete replacement for every state management solution.

# 🗁 Zustand

Zustand is a lightweight state management library for React applications.

It provides a simple store-based API and does not require a provider component for ordinary usage.

Official documentation:

<https://zustand.docs.pmnd.rs/>

**Install Zustand:**

```bash
npm install zustand
```

**Create a store:**

```tsx
import {
  create
} from 'zustand';

type CounterStore = {
  count: number;
  increment: () => void;
  decrement: () => void;
  reset: () => void;
};

export const useCounterStore = create<CounterStore>(
  set => ({
    count: 0,

    increment: () => {
      set(state => ({
        count: state.count + 1
      }));
    },

    decrement: () => {
      set(state => ({
        count: state.count - 1
      }));
    },

    reset: () => {
      set({
        count: 0
      });
    }
  })
);
```

**Use the store:**

```tsx
import React from 'react';

import {
  View,
  Text,
  Pressable
} from 'react-native';

import {
  useCounterStore
} from './counterStore';

function CounterScreen() {
  const count = useCounterStore(
    state => state.count
  );

  const increment = useCounterStore(
    state => state.increment
  );

  const decrement = useCounterStore(
    state => state.decrement
  );

  return (
    <View>
      <Text>
        Count: {count}
      </Text>

      <Pressable onPress={increment}>
        <Text>
          Increase
        </Text>
      </Pressable>

      <Pressable onPress={decrement}>
        <Text>
          Decrease
        </Text>
      </Pressable>
    </View>
  );
}

export default CounterScreen;
```

Zustand selectors allow components to subscribe to specific parts of the store.

This helps reduce unnecessary component updates when unrelated store properties change.

# 🗁 Zustand Store Architecture

For larger applications, organize stores by business domain.

Example:

```text
src/
├── stores/
│   ├── authStore.ts
│   ├── cartStore.ts
│   ├── themeStore.ts
│   └── settingsStore.ts
│
├── components/
├── screens/
└── navigation/
```

This organization separates state responsibilities and makes stores easier to maintain.

# 🗁 Zustand with Async Actions

Zustand supports asynchronous actions.

**Example:**

```tsx
import {
  create
} from 'zustand';

type User = {
  id: number;
  name: string;
};

type UserStore = {
  user: User | null;
  loading: boolean;
  error: string | null;
  fetchUser: () => Promise<void>;
};

export const useUserStore = create<UserStore>(
  set => ({
    user: null,
    loading: false,
    error: null,

    fetchUser: async () => {
      set({
        loading: true,
        error: null
      });

      try {
        const response = await fetch(
          'https://api.example.com/user'
        );

        if (!response.ok) {
          throw new Error('Failed to load user');
        }

        const user: User = await response.json();

        set({
          user,
          loading: false
        });
      } catch (error) {
        set({
          loading: false,
          error: error instanceof Error
            ? error.message
            : 'Unknown error'
        });
      }
    }
  })
);
```

This approach is useful for simple asynchronous workflows.

For applications with extensive server data, caching, background synchronization, and request lifecycle management, a dedicated server-state library may be more appropriate.

# 🗁 Redux Toolkit

Redux Toolkit is the recommended standard approach for writing Redux logic.

It simplifies Redux development through:

* `configureStore()`.
* `createSlice()`.
* `createAsyncThunk()`.
* Built-in Redux DevTools integration.
* Immutable update handling through Immer.
* Predictable state transitions.

Official documentation:

<https://redux-toolkit.js.org/>

**Install Redux Toolkit and React Redux:**

```bash
npm install @reduxjs/toolkit react-redux
```

**Create a counter slice:**

```tsx
import {
  createSlice,
  PayloadAction
} from '@reduxjs/toolkit';

type CounterState = {
  count: number;
};

const initialState: CounterState = {
  count: 0
};

const counterSlice = createSlice({
  name: 'counter',

  initialState,

  reducers: {
    increment(state) {
      state.count += 1;
    },

    decrement(state) {
      state.count -= 1;
    },

    incrementByAmount(
      state,
      action: PayloadAction<number>
    ) {
      state.count += action.payload;
    },

    reset(state) {
      state.count = 0;
    }
  }
});

export const {
  increment,
  decrement,
  incrementByAmount,
  reset
} = counterSlice.actions;

export default counterSlice.reducer;
```

The mutation-like syntax inside Redux Toolkit reducers is handled by Immer, which produces immutable state updates.

**Configure the Redux store:**

```tsx
import {
  configureStore
} from '@reduxjs/toolkit';

import counterReducer from './counterSlice';

export const store = configureStore({
  reducer: {
    counter: counterReducer
  }
});

export type RootState = ReturnType<
  typeof store.getState
>;

export type AppDispatch = typeof store.dispatch;
```

**Create typed Redux hooks:**

```tsx
import {
  useDispatch,
  useSelector
} from 'react-redux';

import type {
  RootState,
  AppDispatch
} from './store';

export const useAppDispatch =
  useDispatch.withTypes<AppDispatch>();

export const useAppSelector =
  useSelector.withTypes<RootState>();
```

**Register the Provider:**

```tsx
import React from 'react';

import {
  Provider
} from 'react-redux';

import {
  store
} from './store';

import CounterScreen from './CounterScreen';

function App() {
  return (
    <Provider store={store}>
      <CounterScreen />
    </Provider>
  );
}

export default App;
```

**Use Redux state:**

```tsx
import React from 'react';

import {
  View,
  Text,
  Pressable
} from 'react-native';

import {
  useAppDispatch,
  useAppSelector
} from './hooks';

import {
  increment,
  decrement,
  reset
} from './counterSlice';

function CounterScreen() {
  const count = useAppSelector(
    state => state.counter.count
  );

  const dispatch = useAppDispatch();

  return (
    <View>
      <Text>
        Count: {count}
      </Text>

      <Pressable
        onPress={() => dispatch(increment())}
      >
        <Text>
          Increase
        </Text>
      </Pressable>

      <Pressable
        onPress={() => dispatch(decrement())}
      >
        <Text>
          Decrease
        </Text>
      </Pressable>

      <Pressable
        onPress={() => dispatch(reset())}
      >
        <Text>
          Reset
        </Text>
      </Pressable>
    </View>
  );
}

export default CounterScreen;
```

# 🗁 Redux Data Flow

Redux follows a predictable unidirectional data flow.

```mermaid
flowchart TD
    A["User Interaction"] --> B["Dispatch Action"]
    B --> C["Redux Reducer"]
    C --> D["Calculate New State"]
    D --> E["Redux Store"]
    E --> F["React Components Subscribe"]
    F --> G["Updated User Interface"]
```

Main Redux concepts:

| Concept | Responsibility |
|---|---|
| Store | Holds application state |
| Action | Describes an event or requested state change |
| Reducer | Calculates the next state |
| Dispatch | Sends an action to the store |
| Selector | Reads specific state values |
| Slice | Groups related reducers and actions |
| Middleware | Handles additional behavior around dispatch |

# 🗁 Redux Async Operations

Redux Toolkit provides `createAsyncThunk()` for handling asynchronous operations.

**Example:**

```tsx
import {
  createAsyncThunk,
  createSlice
} from '@reduxjs/toolkit';

type User = {
  id: number;
  name: string;
};

type UserState = {
  user: User | null;
  loading: boolean;
  error: string | null;
};

export const fetchUser = createAsyncThunk(
  'user/fetchUser',
  async () => {
    const response = await fetch(
      'https://api.example.com/user'
    );

    if (!response.ok) {
      throw new Error('Unable to fetch user');
    }

    return await response.json() as User;
  }
);

const initialState: UserState = {
  user: null,
  loading: false,
  error: null
};

const userSlice = createSlice({
  name: 'user',

  initialState,

  reducers: {},

  extraReducers: builder => {
    builder
      .addCase(fetchUser.pending, state => {
        state.loading = true;
        state.error = null;
      })

      .addCase(fetchUser.fulfilled, (state, action) => {
        state.loading = false;
        state.user = action.payload;
      })

      .addCase(fetchUser.rejected, (state, action) => {
        state.loading = false;
        state.error =
          action.error.message ?? 'Request failed';
      });
  }
});

export default userSlice.reducer;
```

Dispatch the asynchronous operation:

```tsx
dispatch(fetchUser());
```

`createAsyncThunk()` generates lifecycle actions:

* `pending`
* `fulfilled`
* `rejected`

Redux Toolkit also supports Redux Toolkit Query for server-state fetching and caching.

# 🗁 Redux Toolkit vs Zustand

| Feature | Redux Toolkit | Zustand |
|---|---|---|
| Architecture | Structured store and slices | Lightweight stores |
| Boilerplate | More structured setup | Minimal setup |
| Middleware | Extensive ecosystem | Middleware available |
| DevTools | Integrated Redux DevTools support | DevTools middleware |
| Async operations | Thunks and RTK Query | Async store actions |
| Provider | React Redux Provider | Not required for ordinary stores |
| Large applications | Strong structured architecture | Flexible modular architecture |
| Learning curve | Higher | Lower |
| Best fit | Complex shared application state | Lightweight and flexible shared state |

The appropriate choice depends on team conventions, application complexity, debugging requirements, and architectural preferences.

# 🗁 MobX

MobX is a reactive state management library that uses observable state and automatic dependency tracking.

Official documentation:

<https://mobx.js.org/>

Common concepts:

* Observable state.
* Actions.
* Computed values.
* Reactions.
* Reactive components.

**Install MobX:**

```bash
npm install mobx mobx-react-lite
```

**Create a store:**

```tsx
import {
  makeAutoObservable
} from 'mobx';

class CounterStore {
  count = 0;

  constructor() {
    makeAutoObservable(this);
  }

  increment() {
    this.count += 1;
  }

  decrement() {
    this.count -= 1;
  }

  reset() {
    this.count = 0;
  }
}

export const counterStore = new CounterStore();
```

**Use the store:**

```tsx
import React from 'react';

import {
  View,
  Text,
  Pressable
} from 'react-native';

import {
  observer
} from 'mobx-react-lite';

import {
  counterStore
} from './counterStore';

const CounterScreen = observer(() => {
  return (
    <View>
      <Text>
        Count: {counterStore.count}
      </Text>

      <Pressable
        onPress={() => counterStore.increment()}
      >
        <Text>
          Increase
        </Text>
      </Pressable>
    </View>
  );
});

export default CounterScreen;
```

MobX can be useful when applications benefit from observable state and reactive data relationships.

# 🗁 Server State Management

Server state represents data owned by a remote backend.

Examples:

* User information.
* Products.
* Orders.
* Comments.
* Notifications.
* Reports.

Server state differs from local application state because it requires additional management.

Common challenges include:

* Network latency.
* Loading states.
* Failed requests.
* Cache invalidation.
* Data synchronization.
* Refetching.
* Pagination.
* Background updates.
* Request cancellation.

A dedicated server-state library helps manage these concerns.

# 🗁 TanStack Query

TanStack Query is a server-state management library that provides caching, background refetching, query synchronization, and mutation handling.

Official documentation:

<https://tanstack.com/query/latest>

**Install TanStack Query:**

```bash
npm install @tanstack/react-query
```

**Create a query client:**

```tsx
import React from 'react';

import {
  QueryClient,
  QueryClientProvider
} from '@tanstack/react-query';

const queryClient = new QueryClient();

function App() {
  return (
    <QueryClientProvider client={queryClient}>
      <MainApplication />
    </QueryClientProvider>
  );
}

export default App;
```

**Fetch data using useQuery:**

```tsx
import React from 'react';

import {
  View,
  Text
} from 'react-native';

import {
  useQuery
} from '@tanstack/react-query';

type User = {
  id: number;
  name: string;
};

async function fetchUser(): Promise<User> {
  const response = await fetch(
    'https://api.example.com/user'
  );

  if (!response.ok) {
    throw new Error('Failed to fetch user');
  }

  return response.json();
}

function UserScreen() {
  const {
    data,
    isPending,
    isError,
    error
  } = useQuery({
    queryKey: ['user'],
    queryFn: fetchUser
  });

  if (isPending) {
    return <Text>Loading...</Text>;
  }

  if (isError) {
    return (
      <Text>
        {error.message}
      </Text>
    );
  }

  return (
    <View>
      <Text>
        {data.name}
      </Text>
    </View>
  );
}

export default UserScreen;
```

**Important query concepts:**

| Concept | Description |
|---|---|
| `queryKey` | Identifies cached query data |
| `queryFn` | Fetches remote data |
| `data` | Contains the successful result |
| `isPending` | Indicates that no successful result is available yet |
| `isError` | Indicates a failed query |
| `isFetching` | Indicates an active fetch |
| `staleTime` | Determines how long data remains fresh |
| `gcTime` | Controls how long inactive cache data is retained |

# 🗁 Query Caching

Caching reduces unnecessary network requests and improves perceived application performance.

**Example:**

```tsx
const {
  data
} = useQuery({
  queryKey: ['products'],

  queryFn: fetchProducts,

  staleTime: 1000 * 60 * 5,

  gcTime: 1000 * 60 * 30
});
```

Here:

* `staleTime` is five minutes.
* `gcTime` is thirty minutes.

Freshness and cache retention are separate concepts. Cached data may remain available even after it becomes stale.

# 🗁 Mutations

Mutations represent operations that create, update, or delete server-side data.

Examples:

* Creating an account.
* Updating a profile.
* Adding a product to a cart.
* Submitting an order.
* Deleting a record.

**Example:**

```tsx
import {
  useMutation,
  useQueryClient
} from '@tanstack/react-query';

type NewUser = {
  name: string;
  email: string;
};

async function createUser(user: NewUser) {
  const response = await fetch(
    'https://api.example.com/users',
    {
      method: 'POST',

      headers: {
        'Content-Type': 'application/json'
      },

      body: JSON.stringify(user)
    }
  );

  if (!response.ok) {
    throw new Error('Failed to create user');
  }

  return response.json();
}

function useCreateUser() {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: createUser,

    onSuccess: () => {
      queryClient.invalidateQueries({
        queryKey: ['users']
      });
    }
  });
}
```

After a successful mutation, invalidating related queries allows the application to refresh potentially outdated server data.

# 🗁 Client State vs Server State

| Feature | Client State | Server State |
|---|---|---|
| Ownership | Application | Remote backend |
| Examples | Modal visibility, theme | Products, orders |
| Network dependency | Usually no | Usually yes |
| Caching | Application-defined | Often required |
| Synchronization | Local updates | Remote synchronization |
| Common tools | Zustand, Redux, Context | TanStack Query, RTK Query |
| Persistence | Optional | Cache or refetch |

Keeping client state and server state conceptually separate prevents unnecessary complexity.

# 🗁 Form State Management

Forms contain state associated with user input and validation.

Common form requirements:

* Input value management.
* Validation.
* Error messages.
* Submission state.
* Reset behavior.
* Conditional fields.
* Dynamic form sections.

For simple forms, React state may be sufficient.

For larger forms, dedicated libraries can reduce repetitive code.

# 🗁 React Hook Form

React Hook Form provides form state management and validation utilities.

Official documentation:

<https://react-hook-form.com/>

**Install:**

```bash
npm install react-hook-form
```

**Basic example:**

```tsx
import React from 'react';

import {
  View,
  Text,
  TextInput,
  Button
} from 'react-native';

import {
  Controller,
  useForm
} from 'react-hook-form';

type FormData = {
  email: string;
  password: string;
};

function LoginForm() {
  const {
    control,
    handleSubmit,
    formState: {
      errors,
      isSubmitting
    }
  } = useForm<FormData>({
    defaultValues: {
      email: '',
      password: ''
    }
  });

  const onSubmit = async (data: FormData) => {
    console.log(data);
  };

  return (
    <View>
      <Controller
        control={control}
        name="email"
        rules={{
          required: 'Email is required'
        }}
        render={({ field: { onChange, value } }) => (
          <TextInput
            placeholder="Email"
            value={value}
            onChangeText={onChange}
            keyboardType="email-address"
            autoCapitalize="none"
          />
        )}
      />

      {errors.email && (
        <Text>
          {errors.email.message}
        </Text>
      )}

      <Controller
        control={control}
        name="password"
        rules={{
          required: 'Password is required',
          minLength: {
            value: 8,
            message: 'Minimum 8 characters required'
          }
        }}
        render={({ field: { onChange, value } }) => (
          <TextInput
            placeholder="Password"
            value={value}
            onChangeText={onChange}
            secureTextEntry
          />
        )}
      />

      {errors.password && (
        <Text>
          {errors.password.message}
        </Text>
      )}

      <Button
        title="Login"
        disabled={isSubmitting}
        onPress={handleSubmit(onSubmit)}
      />
    </View>
  );
}

export default LoginForm;
```

React Hook Form is particularly useful for applications with complex forms and validation requirements.

# 🗁 State Persistence

State persistence allows selected application data to survive application restarts.

Examples:

* Theme preferences.
* Language selection.
* User settings.
* Shopping cart data.
* Onboarding completion status.

Different storage solutions serve different purposes.

| Storage | Typical Use |
|---|---|
| AsyncStorage | Non-sensitive key-value data |
| Expo SecureStore | Small sensitive values |
| react-native-keychain | Credentials and secure keychain storage |
| SQLite | Structured local database |
| MMKV | High-performance key-value storage |

# 🗁 AsyncStorage

AsyncStorage is an asynchronous persistent key-value storage solution for React Native.

It is suitable for non-sensitive application data.

Official documentation:

<https://react-native-async-storage.github.io/async-storage/>

**Install:**

```bash
npm install @react-native-async-storage/async-storage
```

For Expo:

```bash
npx expo install @react-native-async-storage/async-storage
```

**Save data:**

```tsx
import AsyncStorage from '@react-native-async-storage/async-storage';

async function saveUser() {
  const user = {
    name: 'Alex',
    email: 'alex@example.com'
  };

  await AsyncStorage.setItem(
    'user',
    JSON.stringify(user)
  );
}
```

**Read data:**

```tsx
async function getUser() {
  const value = await AsyncStorage.getItem('user');

  if (!value) {
    return null;
  }

  return JSON.parse(value);
}
```

**Remove data:**

```tsx
async function removeUser() {
  await AsyncStorage.removeItem('user');
}
```

**Clear application storage:**

```tsx
await AsyncStorage.clear();
```

Use `clear()` carefully because it removes all AsyncStorage entries belonging to the application, including entries used by other application features or libraries.

# 🗁 Secure Storage

Sensitive information requires storage designed for secure credentials and secrets.

Examples include:

* Authentication refresh tokens.
* API credentials that must be stored on-device.
* User authentication credentials.
* Encryption-related secrets.

For Expo applications, Expo SecureStore provides access to platform secure storage facilities.

Documentation:

<https://docs.expo.dev/versions/latest/sdk/securestore/>

**Install:**

```bash
npx expo install expo-secure-store
```

**Save a value:**

```tsx
import * as SecureStore from 'expo-secure-store';

async function saveToken(token: string) {
  await SecureStore.setItemAsync(
    'authToken',
    token
  );
}
```

**Read a value:**

```tsx
async function getToken() {
  return await SecureStore.getItemAsync(
    'authToken'
  );
}
```

**Delete a value:**

```tsx
async function deleteToken() {
  await SecureStore.deleteItemAsync(
    'authToken'
  );
}
```

Secure storage should be selected according to the platform, threat model, and data requirements.

# 🗁 Persisting Zustand State

Zustand provides persistence middleware for storing selected state.

**Example:**

```tsx
import {
  create
} from 'zustand';

import {
  persist,
  createJSONStorage
} from 'zustand/middleware';

import AsyncStorage from '@react-native-async-storage/async-storage';

type SettingsStore = {
  theme: 'light' | 'dark';
  setTheme: (theme: 'light' | 'dark') => void;
};

export const useSettingsStore = create<SettingsStore>()(
  persist(
    set => ({
      theme: 'light',

      setTheme: theme => {
        set({
          theme
        });
      }
    }),
    {
      name: 'settings-storage',

      storage: createJSONStorage(
        () => AsyncStorage
      )
    }
  )
);
```

Zustand persistence automatically stores and restores the configured state through the provided storage adapter.

For sensitive information, use a suitable secure storage integration instead of ordinary AsyncStorage.

# 🗁 Persisting Redux State

Redux applications can persist selected store data using Redux Persist.

Official documentation:

<https://github.com/rt2zz/redux-persist>

Install:

```bash
npm install redux-persist
```

Redux persistence commonly involves:

* Selecting which reducers to persist.
* Configuring a storage adapter.
* Creating a persisted reducer.
* Restoring state during application startup.
* Handling migrations and version changes.

Do not persist every part of the Redux store automatically. Choose only the state that should survive application restarts.

# 🗁 State Normalization

State normalization is the practice of storing related entities in a structured form that avoids unnecessary duplication and deeply nested data.

For example, consider an unnormalized state:

```tsx
const state = {
  orders: [
    {
      id: 1,
      customer: {
        id: 10,
        name: 'Alex'
      },
      products: [
        {
          id: 100,
          name: 'Laptop'
        }
      ]
    }
  ]
};
```

The same customer and product information may be duplicated across multiple orders.

A normalized structure separates entities:

```tsx
const state = {
  customers: {
    10: {
      id: 10,
      name: 'Alex'
    }
  },

  products: {
    100: {
      id: 100,
      name: 'Laptop'
    }
  },

  orders: {
    1: {
      id: 1,
      customerId: 10,
      productIds: [100]
    }
  }
};
```

Benefits include:

* Reduced duplication.
* Easier updates.
* Predictable relationships.
* Simpler entity lookup.
* Improved consistency.

Normalization is especially useful in complex Redux applications and data-heavy interfaces.

# 🗁 Derived State

Derived state is a value calculated from existing state rather than stored independently.

For example, a shopping cart total can be calculated from its items.

```tsx
const cartTotal = cartItems.reduce(
  (total, item) => total + item.price * item.quantity,
  0
);
```

Avoid maintaining redundant state when the value can be calculated reliably.

For expensive calculations, `useMemo()` can help avoid unnecessary recomputation.

```tsx
const cartTotal = useMemo(() => {
  return cartItems.reduce(
    (total, item) => total + item.price * item.quantity,
    0
  );
}, [cartItems]);
```

Memoization should be used when it provides a meaningful performance benefit, not automatically for every calculation.

# 🗁 State Updates and Batching

React can batch multiple state updates to reduce unnecessary rendering work.

Example:

```tsx
function updateProfile() {
  setName('Alex');
  setEmail('alex@example.com');
  setAge(30);
}
```

React may process these updates together within the same event or update cycle.

For multiple updates that depend on previous state, functional updates remain the safer approach.

```tsx
setCount(previous => previous + 1);
setCount(previous => previous + 1);
setCount(previous => previous + 1);
```

This ensures each update is calculated using the preceding update's state.

# 🗁 State Management Performance

Poor state management can cause unnecessary component rendering and reduce application responsiveness.

Important optimization techniques:

**Use selectors**

Subscribe to only the required state values in Zustand and Redux.

**Split state by responsibility**

Avoid placing unrelated data into one large shared store.

**Keep local state local**

Do not move every component value into global application state.

**Memoize expensive computations**

Use `useMemo()` when a calculation is expensive and its dependencies are stable.

**Memoize reusable components**

Use `React.memo()` when preventing unnecessary component rendering is beneficial.

**Avoid unnecessary context updates**

Separate frequently changing state from relatively stable configuration.

**Use normalized data**

Avoid deeply nested and duplicated entity structures.

**Avoid excessive persistence**

Persist only data that needs to survive application restarts.

**Profile before optimizing**

Use React Native development tools and performance profiling to identify actual bottlenecks.

# 🗁 Choosing a State Management Solution

| Requirement | Suitable Approach |
|---|---|
| Simple component state | `useState` |
| Complex local transitions | `useReducer` |
| Shared theme or language | Context API |
| Lightweight global state | Zustand |
| Structured application-wide state | Redux Toolkit |
| Observable reactive state | MobX |
| Remote API data and caching | TanStack Query |
| Redux-based server data | RTK Query |
| Complex forms | React Hook Form |
| Simple persistent preferences | AsyncStorage |
| Sensitive local credentials | SecureStore or Keychain integration |

A practical architecture can combine several solutions.

For example:

```mermaid
flowchart TD
    A["React Native Application"] --> B["Local UI State"]
    A --> C["Global Client State"]
    A --> D["Server Data"]
    A --> E["Persistent Preferences"]
    B --> F["useState / useReducer"]
    C --> G["Zustand / Redux Toolkit"]
    D --> H["TanStack Query / RTK Query"]
    E --> I["AsyncStorage / Secure Storage"]
```

# 🗁 Recommended Project Structure

A modular state management structure can organize stores, API services, and shared hooks.

```text
src/
├── app/
│   └── App.tsx
│
├── components/
│   ├── Button.tsx
│   └── Input.tsx
│
├── features/
│   ├── auth/
│   │   ├── authStore.ts
│   │   ├── authService.ts
│   │   └── authTypes.ts
│   │
│   ├── cart/
│   │   ├── cartStore.ts
│   │   ├── cartService.ts
│   │   └── cartTypes.ts
│   │
│   └── products/
│       ├── productQueries.ts
│       ├── productService.ts
│       └── productTypes.ts
│
├── hooks/
│   ├── useAuth.ts
│   └── useTheme.ts
│
├── providers/
│   └── AppProviders.tsx
│
├── services/
│   └── apiClient.ts
│
└── types/
    └── index.ts
```

This structure separates:

* UI components.
* Feature-specific state.
* Server communication.
* Shared application hooks.
* Application providers.
* Type definitions.

The exact structure should reflect the size and complexity of the project.

# 🗁 Common State Management Mistakes

**Managing everything globally**

Global state should be reserved for data that genuinely needs to be shared.

**Duplicating derived values**

Storing totals, counts, or computed values separately can create inconsistent state.

**Mutating state directly**

Direct mutation can prevent React or a state library from detecting meaningful changes.

**Using Context for every state update**

Large, frequently changing contexts can cause unnecessary component updates.

**Mixing server and client state**

Remote data has caching and synchronization requirements that ordinary UI state does not.

**Persisting sensitive information insecurely**

Credentials and sensitive tokens should not be stored in ordinary unencrypted key-value storage.

**Creating overly large stores**

Large stores with unrelated responsibilities become difficult to understand and maintain.

**Ignoring loading and error states**

Asynchronous state should account for pending, successful, and failed operations.

**Persisting unnecessary data**

Persisting transient UI state can cause confusing application behavior after a restart.

**Using multiple state libraries without a clear purpose**

Introducing several state management libraries can increase complexity and maintenance overhead.

# 🗁 State Management Best Practices

* Identify the type of state before selecting a management solution.
* Keep component-specific state local.
* Use Context for appropriate shared dependencies.
* Use Zustand or Redux Toolkit for shared client state when needed.
* Use TanStack Query or RTK Query for remote server data.
* Use React Hook Form for complex form workflows.
* Keep state updates immutable.
* Prefer functional updates when relying on previous state.
* Use TypeScript for state and action definitions.
* Organize state by application feature.
* Avoid unnecessary duplicated state.
* Normalize complex relational data.
* Persist only necessary information.
* Use secure storage for sensitive credentials.
* Handle loading, error, and empty states.
* Profile performance before applying optimizations.
* Test reducers, stores, hooks, and user workflows independently.

# 🗁 Practical Exercises

**Exercise 1: Counter Application**

Requirements:

* Create a counter using `useState`.
* Implement increment and decrement.
* Add a reset button.
* Prevent negative values.

**Exercise 2: Task Management Application**

Requirements:

* Create a task list.
* Add new tasks.
* Mark tasks as completed.
* Delete tasks.
* Update task titles.
* Implement filtering.

**Exercise 3: User Profile with Context**

Requirements:

* Create a user context.
* Implement login and logout.
* Share user information across screens.
* Display authenticated user details.

**Exercise 4: Shopping Cart with Zustand**

Requirements:

* Create a Zustand cart store.
* Add products.
* Remove products.
* Update quantities.
* Calculate the cart total.
* Display the cart count.

**Exercise 5: Redux Toolkit Application**

Requirements:

* Configure a Redux store.
* Create authentication and cart slices.
* Implement actions and reducers.
* Connect components using typed hooks.
* Test state transitions.

**Exercise 6: API Data Management**

Requirements:

* Configure TanStack Query.
* Fetch products from an API.
* Display loading and error states.
* Implement caching.
* Add a product mutation.
* Invalidate related queries.

**Exercise 7: Persistent Settings**

Requirements:

* Create a theme preference store.
* Save the selected theme using AsyncStorage.
* Restore the theme after application restart.
* Add a language preference.

**Exercise 8: Registration Form**

Requirements:

* Create a registration form.
* Use React Hook Form.
* Validate email and password.
* Display field-specific errors.
* Handle submission state.

**Exercise 9: Complete State Management Architecture**

Build a small e-commerce application with:

* Authentication state.
* Product API queries.
* Shopping cart state.
* Persistent user preferences.
* Registration and login forms.
* Loading and error handling.
* TypeScript throughout the application.

# 🗁 Official Documentation and Resources

* [React Documentation](https://react.dev/)
* [React State](https://react.dev/learn/managing-state)
* [React useState](https://react.dev/reference/react/useState)
* [React useReducer](https://react.dev/reference/react/useReducer)
* [React Context](https://react.dev/learn/passing-data-deeply-with-context)
* [React useContext](https://react.dev/reference/react/useContext)
* [Zustand Documentation](https://zustand.docs.pmnd.rs/)
* [Redux Toolkit](https://redux-toolkit.js.org/)
* [Redux Essentials](https://redux.js.org/tutorials/essentials/part-1-overview-concepts)
* [MobX Documentation](https://mobx.js.org/)
* [TanStack Query](https://tanstack.com/query/latest)
* [React Hook Form](https://react-hook-form.com/)
* [AsyncStorage](https://react-native-async-storage.github.io/async-storage/)
* [Expo SecureStore](https://docs.expo.dev/versions/latest/sdk/securestore/)
* [Redux Persist](https://github.com/rt2zz/redux-persist)

# 🗁 Key Takeaways

* State management controls how application data changes and is shared.
* React provides `useState`, `useReducer`, and Context for managing component and shared state.
* Prop drilling can be reduced through component composition and shared state solutions.
* Zustand provides lightweight global state management.
* Redux Toolkit provides a structured and predictable state architecture.
* MobX uses observable state and reactive updates.
* TanStack Query manages remote server data, caching, and synchronization.
* RTK Query provides server-state management within the Redux Toolkit ecosystem.
* React Hook Form simplifies complex form management.
* AsyncStorage is suitable for ordinary persistent key-value data.
* Secure storage solutions should be used for sensitive credentials.
* Immutable updates help maintain predictable state behavior.
* Derived state should be calculated rather than unnecessarily duplicated.
* State should be organized according to application responsibilities.
* A scalable application commonly combines local state, global client state, server state, and persistent storage.

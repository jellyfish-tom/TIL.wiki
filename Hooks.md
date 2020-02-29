[SOURCES]
- https://reactjs.org/docs/hooks-intro.html

## What are Hooks

Hooks are functions that let you **“hook into”** React state and lifecycle features from **function components.** 
Hooks don’t work inside classes — they let you use React without classes. 
## Highlights
- With Hooks, you can extract stateful logic from a component so it can be tested independently and reused.
- Hooks allow you to reuse stateful logic without changing your component hierarchy.
- Hooks let you split one component into smaller functions based on what pieces are related (such as setting up a subscription or fetching data)

This makes it easy to share Hooks among many components or with the community.
##
### React Built In Hooks
#### 1. useState Hook
- https://reactjs.org/docs/hooks-overview.html#state-hook

useState returns a pair: 
- the current state value and 
- a function that lets you update it. 
You can call this function from an event handler or somewhere else. 
It’s similar to this.setState in a class, except it doesn’t merge the old and new state together.

```
import React, { useState } from 'react';

function Example() {
  // Declare a new state variable, which we'll call "count"
  const [count, setCount] = useState(0);

  return (
    <div>
      <p>You clicked {count} times</p>
      <button onClick={() => setCount(count + 1)}>
        Click me
      </button>
    </div>
  );
}
```
many times, diffrent shapes
```
function ExampleWithManyStates() {
  // Declare multiple state variables!
  const [age, setAge] = useState(42);
  const [fruit, setFruit] = useState('banana');
  const [todos, setTodos] = useState([{ text: 'Learn Hooks' }]);
  // ...
}
```

#### 2. useEffect Hook
- https://reactjs.org/docs/hooks-overview.html#effect-hook
- https://reactjs.org/docs/hooks-effect.html

You’ve likely performed data fetching, subscriptions, or manually changing the DOM from React components before. We call these operations “side effects” (or “effects” for short) because they can affect other components and can’t be done during rendering.

The Effect Hook, useEffect, adds the ability to perform side effects from a function component. It serves the same purpose as componentDidMount, componentDidUpdate, and componentWillUnmount in React classes, but unified into a single API. (We’ll show examples comparing useEffect to these methods in Using the Effect Hook.)

If you’re familiar with React class lifecycle methods, you can think of useEffect Hook as componentDidMount, componentDidUpdate, and componentWillUnmount combined.

Unlike componentDidMount or componentDidUpdate, effects scheduled with useEffect don’t block the browser from updating the screen. This makes your app feel more responsive. The majority of effects don’t need to happen synchronously. In the uncommon cases where they do (such as measuring the layout), there is a separate useLayoutEffect Hook with an API identical to useEffect.

For example, this component sets the document title after React updates the DOM:
```
import React, { useState, useEffect } from 'react';

function Example() {
  const [count, setCount] = useState(0);

  // Similar to componentDidMount and componentDidUpdate:
  useEffect(() => {
    // Update the document title using the browser API
    document.title = `You clicked ${count} times`;
  });

  return (
    <div>
      <p>You clicked {count} times</p>
      <button onClick={() => setCount(count + 1)}>
        Click me
      </button>
    </div>
  );
}
```
When you call useEffect, you’re telling React to run your “effect” function after flushing changes to the DOM. Effects are declared inside the component so they have access to its props and state. By default, React runs the effects after every render — including the first render
```
function FriendStatus(props) {
  const [isOnline, setIsOnline] = useState(null);

  useEffect(() => {
    function handleStatusChange(status) {
      setIsOnline(status.isOnline);
    }

    ChatAPI.subscribeToFriendStatus(props.friend.id, handleStatusChange);
    // Specify how to clean up after this effect:
    return function cleanup() {
      ChatAPI.unsubscribeFromFriendStatus(props.friend.id, handleStatusChange);
    };
  });
  ...
  ...

```
Why did we return a function from our effect? This is the optional cleanup mechanism for effects. Every effect may return a function that cleans up after it. This lets us keep the logic for adding and removing subscriptions close to each other. They’re part of the same effect!

#### 3. useContext Hook
useContext lets you subscribe to React context without introducing nesting:
```
function Example() {
  const locale = useContext(LocaleContext);
  const theme = useContext(ThemeContext);
  // ...
}
```

#### 4. useReducer Hook
useReducer lets you manage local state of complex components with a reducer:
```
function Todos() {
  const [todos, dispatch] = useReducer(todosReducer);
  // ...

```

#### 5. Custom Hooks 
- https://reactjs.org/docs/hooks-overview.html#building-your-own-hooks
- https://reactjs.org/docs/hooks-custom.html

Building your own Hooks lets you extract component logic into reusable functions.

Custom Hooks are more of a convention than a feature. 
If a function’s name starts with ”use” and it calls other Hooks, we say it is a custom Hook. 
The useSomething naming convention is how our linter plugin is able to find bugs in the code using Hooks.

**How does a custom Hook get isolated state?**
Each call to a Hook gets isolated state. Because we call useFriendStatus directly, from React’s point of view our component just calls useState and useEffect. And as we learned earlier, we can call useState and useEffect many times in one component, and they will be completely independent.

## Hooks Rules 
- https://reactjs.org/docs/hooks-overview.html#rules-of-hooks

Hooks are JavaScript functions, but they impose two additional rules:

- Only Call Hooks from React Functions + only call Hooks at the top level. Don’t call Hooks inside loops, conditions, or nested functions.
- Don’t call Hooks from regular JavaScript functions. Instead, you can:

	✅ Call Hooks from React function components.
	✅ Call Hooks from custom Hooks (we’ll learn about them on the next page).

By following this rule, you ensure that all stateful logic in a component is clearly visible from its source code.


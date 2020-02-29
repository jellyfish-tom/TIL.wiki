[SOURCES]
- https://reactjs.org/docs/higher-order-components.html
- https://medium.com/@franleplant/react-higher-order-components-in-depth-cf9032ee6c3e

**At a high level HOC enables you to:**
- Code reuse, logic and bootstrap abstraction
- Render Highjacking
- State abstraction and manipulation
- Props manipulation

**Some definitions to begin with**

- presentational component - only takes care of UI rendering
- smart component - containing mostly logic. It typically handles data manipulations, API calls, and event handlers.

The combination of both in a single component should be minimized.

- pure function - function without side effects. Given same params always return same output
- higher order function - it either takes function as param or return a function (or both)

Just as the higher-order function creates a new function, the HoC creates a new component.
```javascript
const withFilterProps = BaseComponent => ({ list, side }) => {
   const transformedProps = list.filter(char => char.side === side)
   return <BaseComponent list={transformedProps} />
}

const renderDisplayList = ({ list }) =>
   <div>
      {list.map(char =>
         <div key={char.name}>
            <div>Character: {char.name}</div>
            <div>Side: {char.side}</div>
         </div>
      )}
   </div>

const FilteredList = withFilterProps(renderDisplayList)

ReactDOM.render (
   <FilteredList side='dark' list={starWarsChars} />,
   document.getElementById('app')
)
```
**HoC is a function that accepts a component and returns a new component that renders the passed one.
This new component is enhanced with an additional functionality.**
```javascript
const HoC = BaseComponent => EnhancedComponent
```

### Making HOC *reusable*
```javascript
const withTransformProps = mapperFunc =>
   BaseComponent => baseProps => {
      const transformedProps = mapperFunc(baseProps)
      return <BaseComponent {...transformedProps} />
   }

const renderDisplayList = ({ list }) =>
   <div>
      {list.map(char =>
         <div key={char.name}>
            <div>Character: {char.name}</div>
            <div>Side: {char.side}</div>
         </div>
      )}
   </div>

const FilteredList = withTransformProps(
   ({ list, side }) => ({
      list: list.filter(FilteredListchar =>
         char.side === side)
   })
)(renderDisplayList)

ReactDOM.render (
   <FilteredList
      side='dark'
      list={starWarsChars}
   />,
   document.getElementById('app')
)
```
The idea behind this approach is to have a reusable HoC that can be configured for any scenario in which we want to do something with the props before they get passed to the base component.

Above we passed a custom filtering function that could be different for every use case. And if we later decide that we want to change some of the HoC’s behavior, we just need to change it in a single reusable component and not in many different places of our application.

```javascript
const HoC => config => BaseComponent => EnhancedComponent
```

# Second Take

## HIGHER ORDER COMPONENTS (HOC)
(https://reactjs.org/docs/higher-order-components.html)

**Higher-order component is a function that takes a component and returns a new component.**

Higher Order Component is an advanced way of reusing the component logic. Basically, it’s a pattern that is derived from React’s compositional nature. HOC are custom components which wrap another component within it. They can accept any dynamically provided child component but they won’t modify or copy any behavior from their input components. You can say that HOC are ‘pure’ components.

## What can you do with HOCs

HOC can be used for many tasks like:

- Code reuse, logic and bootstrap abstraction
- Render High jacking
- State abstraction and manipulation
- Props manipulation
```
const EnhancedComponent = higherOrderComponent(WrappedComponent);
```
**Examples:**
- "connect" in Redux
- React.memo is a higher order component and it is similar to
- React.PureComponent which also is HOC

The most common signature for HOC looks like this:
```
// React Redux's `connect`
const ConnectedComment = connect(commentSelector, commentActions)(CommentList);
```
If you break it apart, it’s easier to see what’s going on.
```
// connect is a function that returns another function
const enhance = connect(commentListSelector, commentListActions);
// The returned function is a HOC, which returns a component that is connected
// to the Redux store
const ConnectedComment = enhance(CommentList);
```

In other words, connect is a higher-order function that returns a higher-order component!

This form may seem confusing or unnecessary, but it has a useful property. 
Single-argument HOCs like the one returned by the connect function have the signature Component => Component. 
Functions whose output type is the same as its input type are really easy to compose together.

## Caveats of HOCs

**1. Don’t Use HOCs Inside the render Method**
Doing it will unmount and rerender whole subtree causing its state to be lost.

Instead, apply HOCs outside the component definition so that the resulting component is created only once. Then, its identity will be consistent across renders. This is usually what you want, anyway.
In those rare cases where you need to apply a HOC dynamically, you can also do it inside a component’s lifecycle methods or its constructor.

**2. Static Methods Must Be Copied Over** 
When you wrap component A with component B, component B will not expose static methods of A by default. 

a) You can copy those methods by hand - it kinda sucks though. 
```
function enhance(WrappedComponent) {
  class Enhance extends React.Component {/*...*/}
  // Must know exactly which method(s) to copy :(
  Enhance.staticMethod = WrappedComponent.staticMethod;
  return Enhance;
}
```
b) You can use hoist-non-react-statics:
```
import hoistNonReactStatic from 'hoist-non-react-statics';
function enhance(WrappedComponent) {
  class Enhance extends React.Component {/*...*/}
  hoistNonReactStatic(Enhance, WrappedComponent);
  return Enhance;
}
```
c) Another possible solution is to export the static method separately from the component itself.
```
// Instead of...
MyComponent.someFunction = someFunction;
export default MyComponent;

// ...export the method separately...
export { someFunction };

// ...and in the consuming module, import both
import MyComponent, { someFunction } from './MyComponent.js';
```
**3. Refs Aren’t Passed Through**
While the convention for higher-order components is to pass through all props to the wrapped component, this does not work for refs. That’s because ref is not really a prop — like key, it’s handled specially by React. If you add a ref to an element whose component is the result of a HOC, the ref refers to an instance of the outermost container component, not the wrapped component.

The solution for this problem is to use the React.forwardRef API (introduced with React 16.3).

## ReactMemo HOC

React.memo is a higher order component. It’s similar to React.PureComponent but for function components instead of classes.

If your function component renders the same result given the same props, you can wrap it in a call to React.memo for a performance boost in some cases by memoizing the result. This means that React will skip rendering the component, and reuse the last rendered result.

React.memo only affects props changes. If your function component wrapped in React.memo has a useState or useContext Hook in its implementation, it will still rerender when state or context change.

By default it will only shallowly compare complex objects in the props object. If you want control over the comparison, you can also provide a custom comparison function as the second argument.

function MyComponent(props) {
  /* render using props */
}
function areEqual(prevProps, nextProps) {
  /*
  return true if passing nextProps to render would return
  the same result as passing prevProps to render,
  otherwise return false
  */
}
export default React.memo(MyComponent, areEqual);
This method only exists as a performance optimization. Do not rely on it to “prevent” a render, as this can lead to bugs.

Note

Unlike the shouldComponentUpdate() method on class components, the areEqual function returns true if the props are equal and false if the props are not equal. This is the inverse from shouldComponentUpdate.

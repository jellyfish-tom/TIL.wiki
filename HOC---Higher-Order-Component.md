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


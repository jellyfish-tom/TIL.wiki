[SOURCES]
- https://medium.com/merrickchristensen/function-as-child-components-5f3920a9ace9

```javascript
class MyComponent extends React.Component { 
  render() {
    return (
      <div>
        {this.props.children('Scuba Steve')}
      </div>
    );
  }
}
```

By using a Function as Child Component we decouple our parent component and our child component letting the composer decide what & how to apply parameters to the child component

```javascript
<MyComponent>
  {(name) => (
    <div>{name}</div>
  )}
</MyComponent>
```
And somebody else, using the same component could decide to apply the name differently, perhaps to an attribute:
```javascript
<MyComponent>
  {(name) => (
    <img src=’/scuba-steves-picture.jpg’ alt={name} />
  )}
</MyComponent>
```
MyComponent (Function as Child Component) can manage state on behalf of components it is composed with, without making demands on how that state is leveraged by its children.

**Strengths of FaCC**
- The developer composing the components owns how these properties are passed around and used.
- The author of the Function as Child Component doesn’t enforce how its values are leveraged allowing for very flexible use.
- Consumers don’t need to create another component to decide how to apply properties passed in from a “Higher Order Component”. Higher Order Components typically enforce property names on the components they are composed with. To work around this many providers of “Higher Order Components” provide a selector function which allows consumers to choose your property names (think redux-connects select function). This isn’t a problem with Function as Child Components.
- Doesn’t pollute “props” namespace, this allows you to use a “Ratio” component and a “Pinch to Zoom” component together regardless that they are both calculating width. Higher Order Components carry an implicit contract they impose on the components they are composed with, unfortunately this can mean colliding prop names being unable to compose Higher Order Components with other ones.
- Higher Order Components create a layer of indirection in your development tools and components themselves, for example setting constants on a Higher Order Component will be unaccessible once wrapped in a Higher Order Component.
